# Calynda Runtime System

This document explains the runtime system that supports dynamic language features in Calynda.

## Overview

The Calynda runtime provides the infrastructure for:

- **Closures**: Capturing and accessing outer scope variables
- **Dynamic dispatch**: Calling first-class functions
- **Arrays**: Indexed collections
- **Templates**: String interpolation
- **Member access**: Module/package member lookups
- **Type casts**: Runtime type conversions
- **Error handling**: Exception throwing

**Location**: [src/runtime.c](../compiler/src/runtime.c), [src/runtime.h](../compiler/src/runtime.h)

---

## Value Representation

All runtime values are represented as:

```c
typedef uint64_t CalyndaValue;
```

A `CalyndaValue` is either:
- A **raw machine word** (for primitives)
- A **heap-object handle** (for strings, arrays, closures, etc.)

This unified representation allows first-class functions and dynamic dispatch.

---

## Object Model

The runtime manages heap objects:

### Object Types

```c
typedef enum {
    CALYNDA_OBJ_STRING,
    CALYNDA_OBJ_ARRAY,
    CALYNDA_OBJ_CLOSURE,
    CALYNDA_OBJ_PACKAGE,
    CALYNDA_OBJ_EXTERN_CALLABLE,
    CALYNDA_OBJ_TEMPLATE_PARTS
} CalyndaObjectType;
```

### String Objects

Immutable character sequences:

```c
typedef struct {
    CalyndaObjectType type;  // CALYNDA_OBJ_STRING
    size_t length;
    char* data;
} CalyndaString;
```

- Used for string literals and template results
- UTF-8 or simple character arrays
- Compiler-emitted static strings are registered at startup

### Array Objects

Indexed collections of values:

```c
typedef struct {
    CalyndaObjectType type;  // CALYNDA_OBJ_ARRAY
    size_t length;
    CalyndaValue* elements;
} CalyndaArray;
```

- Elements are `CalyndaValue` (can hold any type)
- Bounds checking performed at runtime (currently)

### Closure Objects

Lambdas with captured environments:

```c
typedef struct {
    CalyndaObjectType type;        // CALYNDA_OBJ_CLOSURE
    void* code_ptr;                // Pointer to generated code
    size_t capture_count;
    CalyndaValue* captures;        // Captured variables
} CalyndaClosure;
```

- `code_ptr`: Points to the lambda's compiled code
- `captures`: Array of captured outer scope values
- Environment passed in `r15` register (x86_64 SysV)

### Package Objects

Module namespaces:

```c
typedef struct {
    CalyndaObjectType type;  // CALYNDA_OBJ_PACKAGE
    char* name;
    // Member lookup table (future)
} CalyndaPackage;
```

- Represent imported modules (e.g., `io.stdlib`)
- Member access via `calynda_rt_member`

### Extern Callable Objects

External function references:

```c
typedef struct {
    CalyndaObjectType type;  // CALYNDA_OBJ_EXTERN_CALLABLE
    void* function_ptr;
    // Signature metadata (future)
} CalyndaExternCallable;
```

- Wraps external functions for callable dispatch

### Template Parts

Intermediate for template construction:

```c
typedef struct {
    CalyndaObjectType type;  // CALYNDA_OBJ_TEMPLATE_PARTS
    size_t count;
    CalyndaValue* parts;     // Array of string values
} CalyndaTemplateParts;
```

- Collects template literal fragments and interpolated values
- Assembled into final string by `calynda_rt_template`

---

## Runtime Helpers

These functions are called by generated code (native or bytecode).

**ABI Definition**: [src/runtime_abi.c](.runtime_abi.c), [src/runtime_abi.h](.runtime_abi.h)

### Closure Construction

```c
CalyndaValue calynda_rt_make_closure(
    void* code_ptr,
    size_t capture_count,
    CalyndaValue* captures
);
```

**Purpose**: Creates a closure object from a lambda and its captured variables.

**MIR Instruction**: `MIR_INSTR_CLOSURE`

**Example**:

```cal
var x = 10;
var f = (int32 y) -> x + y;  // Captures 'x'
```

Generated code:
1. Stores `x` in capture array
2. Calls `calynda_rt_make_closure` with lambda code pointer
3. Returns closure object

---

### Callable Dispatch

```c
CalyndaValue calynda_rt_call(
    CalyndaValue callee,
    size_t arg_count,
    CalyndaValue* args
);
```

**Purpose**: Dynamically dispatches a call to a closure or extern callable.

**How it works**:
1. Inspects `callee` object type
2. If closure: Loads `code_ptr`, sets `r15` to captures, calls code
3. If extern callable: Calls function pointer directly
4. Returns result

**Example**:

```cal
var add = (int32 a, int32 b) -> a + b;
var result = add(5, 3);  // Dynamic dispatch
```

---

### Member Access

```c
CalyndaValue calynda_rt_member(
    CalyndaValue object,
    const char* member_name
);
```

**Purpose**: Accesses a member of a package or object.

**Current implementation**: Hardcoded support for `io.stdlib` members (`print`, `readLine`, etc.)

**Example**:

```cal
import io.stdlib;
stdlib.print("Hello");  // Calls calynda_rt_member(stdlib_obj, "print")
```

---

### Array Literal Construction

```c
CalyndaValue calynda_rt_array_literal(
    size_t element_count,
    CalyndaValue* elements
);
```

**Purpose**: Constructs an array from a list of elements.

**Example**:

```cal
var numbers = [1, 2, 3, 4, 5];
```

Generated code:
1. Stores `1, 2, 3, 4, 5` in temporary array
2. Calls `calynda_rt_array_literal` with 5 elements
3. Returns array object

---

### Index Load

```c
CalyndaValue calynda_rt_index_load(
    CalyndaValue array,
    CalyndaValue index
);
```

**Purpose**: Loads an element from an array at a given index.

**Example**:

```cal
var first = numbers[0];
```

---

### Index Store

```c
void calynda_rt_index_store(
    CalyndaValue array,
    CalyndaValue index,
    CalyndaValue value
);
```

**Purpose**: Stores a value into an array at a given index.

**Example**:

```cal
numbers[0] = 42;
```

---

### Template Construction

```c
CalyndaValue calynda_rt_template(
    size_t part_count,
    CalyndaValue* parts
);
```

**Purpose**: Assembles a template literal from text fragments and interpolated values.

**Example**:

```cal
var name = "Alice";
var message = `Hello, ${name}!`;
```

Generated code:
1. Creates parts array: `["Hello, ", <name-value>, "!"]`
2. Calls `calynda_rt_template`
3. Returns assembled string

**Zero-arg callable auto-call**: Callables with zero arguments are automatically invoked during MIR lowering.

---

### Type Casting

```c
CalyndaValue calynda_rt_cast(
    CalyndaValue value,
    const char* target_type
);
```

**Purpose**: Performs runtime type conversion.

**Example**:

```cal
var x = 42;
var y = float64(x);
```

---

### Exception Throwing

```c
void calynda_rt_throw(CalyndaValue value);
```

**Purpose**: Throws an exception value.

**Current implementation**: Prints the value and terminates the process.

**Future**: Will unwind the stack and invoke `tryCatch` handlers.

**Example**:

```cal
throw "Something went wrong!";
```

---

## Startup and Initialization

### Program Startup

```c
CalyndaValue calynda_rt_start_process(
    int argc,
    char** argv,
    CalyndaValue (*start_wrapper)(CalyndaValue)
);
```

**Purpose**: Initializes the runtime and invokes the `start` function.

**Process**:
1. Boxes `argv[1..]` into Calynda `string[]`
2. Calls `start_wrapper` with boxed arguments
3. Returns exit code

**Note**: `argv[0]` is the program name; `args[0]` in Calynda is `argv[1]`.

### Static String Registration

Compiler-emitted string literals are registered before execution:

```c
void calynda_rt_register_static_string(CalyndaString* str);
```

This ensures that string objects returned from generated code are properly tracked.

---

## Calling Convention (x86_64 SysV)

### Closure Environment Register

- **`r15`**: Points to the closure's capture array
- Preserved across calls

### Helper Call Arguments

All helpers follow x86_64 SysV ABI:

- **Integer arguments**: `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`
- **Return value**: `rax`
- **Caller-saved**: `rax`, `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, `r10`, `r11`
- **Callee-saved**: `rbx`, `rbp`, `r12`, `r13`, `r14`, `r15`

### Example: Closure Call

```asm
; Load closure object into rdi
mov rdi, [rbp - 8]

; Load closure code pointer
mov rax, [rdi + OFFSET_CODE_PTR]

; Load captures into r15
mov r15, [rdi + OFFSET_CAPTURES]

; Call the lambda
call rax
```

---

## Memory Management

### Heap Allocation

Currently, the runtime uses `malloc` for heap objects.

### Garbage Collection

**Status**: Not yet implemented.

**Planned**: Copying or mark-sweep GC to reclaim unused objects.

**Current behavior**: No automatic reclamation (memory leaks possible for long-running programs).

---

## Bytecode Runtime

The `portable-v1` bytecode backend emits calls to the same runtime helpers.

**Bytecode executor** (future):
- Will interpret bytecode instructions
- Will call runtime helpers for dynamic features
- Will share the same object model and value representation

---

## Testing

Runtime tests are in [tests/test_runtime.c](.test_runtime.c).

---

## Future Enhancements

- **Garbage collection**: Automatic memory reclamation
- **Exception handling**: Stack unwinding and `tryCatch`
- **FFI**: Foreign function interface for C interop
- **Reflection**: Runtime type introspection
- **Concurrent GC**: Parallel garbage collection

---

## See Also

- **[Compiler Architecture](Compiler-Architecture.md)** — How the runtime integrates
- **[Bytecode Format](Bytecode-Format.md)** — Bytecode runtime integration
---

*Last updated: April 2026 (v0.1.0)*