# Calynda Bytecode Format (portable-v1)

This document specifies the **portable-v1** bytecode format used by Calynda's bytecode backend.

## Overview

The `portable-v1` bytecode is a **compiled bytecode format**, not an interpreter surface. It is emitted directly from MIR and is designed for future VM execution.

**Key principle**: There is no AST/HIR/MIR interpreter. Execution must be compiled to either native code or bytecode.

**Design document**: [bytecode_isa.md](../blob/master/bytecode_isa.md)

---

## Program Structure

A `BytecodeProgram` consists of:

```
BytecodeProgram
├── target: "portable-v1"
├── constant_pool: ConstantPool
└── units: BytecodeUnit[]
```

### Constant Pool

The constant pool interns shared data:

```
ConstantPool
├── literals: Literal[]       (integers, floats, strings, etc.)
├── symbols: Symbol[]         (globals, member names)
└── templates: Template[]     (template text fragments)
```

**Purpose**: Deduplicates constants across units.

### Bytecode Units

Each MIR unit becomes a bytecode unit:

```
BytecodeUnit
├── kind: start | binding | init | lambda
├── name: string
├── return_type: Type
├── locals: Local[]
│   ├── kind: parameter | local | temp
│   └── type: Type
├── param_count: int
├── temp_count: int
└── blocks: BasicBlock[]
```

### Basic Blocks

Each block contains:

```
BasicBlock
├── label: string
├── instructions: Instruction[]
└── terminator: Terminator
```

**Structure**: Linear instruction sequence followed by exactly one terminator.

---

## Values

Bytecode operands are explicit references:

```
Value
├── temp: TempRef
├── local: LocalRef
├── global: GlobalSymbolRef
└── constant: ConstPoolRef
```

- **Temp**: Refers to a temporary value
- **Local**: Refers to a parameter or local variable
- **Global**: Symbol reference (resolved via constant pool)
- **Constant**: Literal from constant pool

---

## Instructions

The bytecode instruction set mirrors MIR operations:

### Arithmetic and Logic

```
BC_BINARY
├── op: + | - | * | / | % | & | | | ^ | ~& | ~^ | << | >> | == | != | < | > | <= | >= | && | ||
├── dest: Value (target)
├── left: Value
└── right: Value
```

```
BC_UNARY
├── op: - | + | ! | ~
├── dest: Value
└── operand: Value
```

### Closure Construction

```
BC_CLOSURE
├── dest: Value
├── lambda_unit: UnitRef
└── captures: Value[]
```

**Purpose**: Constructs a closure from a lambda unit and captured values.

### Function Calls

```
BC_CALL
├── dest: Value
├── callee: Value
└── args: Value[]
```

**Purpose**: Dynamic callable dispatch.

### Type Casting

```
BC_CAST
├── dest: Value
├── value: Value
└── target_type: Type
```

### Member Access

```
BC_MEMBER
├── dest: Value
├── object: Value
└── member: SymbolRef
```

**Example**: `stdlib.print` → `BC_MEMBER(dest, stdlib_object, "print")`

### Array Operations

```
BC_INDEX_LOAD
├── dest: Value
├── array: Value
└── index: Value
```

```
BC_ARRAY_LITERAL
├── dest: Value
└── elements: Value[]
```

### Template Construction

```
BC_TEMPLATE
├── dest: Value
└── parts: Value[]
```

### Store Operations

```
BC_STORE_LOCAL
├── local: LocalRef
└── value: Value
```

```
BC_STORE_GLOBAL
├── symbol: SymbolRef
└── value: Value
```

```
BC_STORE_INDEX
├── array: Value
├── index: Value
└── value: Value
```

```
BC_STORE_MEMBER
├── object: Value
├── member: SymbolRef
└── value: Value
```

---

## Terminators

Every basic block ends with exactly one terminator:

### Return

```
BC_RETURN
└── value: Value (optional)
```

**Purpose**: Returns from the current unit.

### Jump (Unconditional)

```
BC_JUMP
└── target: BlockLabel
```

**Purpose**: Jumps to another block within the same unit.

### Branch (Conditional)

```
BC_BRANCH
├── condition: Value
├── then_block: BlockLabel
└── else_block: BlockLabel
```

**Purpose**: Conditional branch based on boolean value.

### Throw

```
BC_THROW
└── value: Value
```

**Purpose**: Throws an exception.

---

## Control Flow Example

### Source Code

```cal
var max = (int32 a, int32 b) -> (a > b) ? a : b;
```

### MIR Lowering

MIR lowers the ternary into branch/join blocks:

```
Block 0:
    %t0 = binary > %a %b
    branch %t0 @then @else

Block @then:
    %t1 = %a
    jump @merge

Block @else:
    %t2 = %b
    jump @merge

Block @merge:
    %result = phi(%t1, %t2)
    return %result
```

### Bytecode Emission

```
unit: lambda "max"
return_type: int32
locals:
    0: parameter a (int32)
    1: parameter b (int32)
    2: temp t0 (bool)
    3: temp t1 (int32)
    4: temp t2 (int32)
    5: temp result (int32)

block 0:
    BC_BINARY > t0, a, b
    BC_BRANCH t0, @then, @else

block @then:
    BC_BINARY COPY t1, a
    BC_JUMP @merge

block @else:
    BC_BINARY COPY t2, b
    BC_JUMP @merge

block @merge:
    BC_PHI result, [t1, t2]  (hypothetical phi, or explicit select)
    BC_RETURN result
```

**Note**: Current implementation may use a synthetic merge local instead of phi.

---

## Module Initialization

Top-level bindings lower to a `__mir_module_init` unit:

### Source Code

```cal
int32 x = 10;
int32 y = 20;
```

### Bytecode

```
unit: init "__mir_module_init"
return_type: void

block 0:
    BC_STORE_GLOBAL "x", const(10)
    BC_STORE_GLOBAL "y", const(20)
    BC_RETURN
```

The `start` unit calls `__mir_module_init` before user code.

---

## Execution Model (Future VM)

A future bytecode executor will:

1. Load the `BytecodeProgram`
2. Allocate globals
3. Execute `__mir_module_init`
4. Call `start` unit with boxed arguments
5. Interpret bytecode instructions
6. Call runtime helpers for dynamic features

---

## Emission

**Source**: [blob/master/compiler/src/bytecode.c](blob/master/compiler/src/bytecode.c), [blob/master/compiler/src/emit_bytecode.c](blob/master/compiler/src/emit_bytecode.c)

**CLI Command**:

```bash
calynda bytecode program.cal
```

**Output**: Human-readable bytecode dump showing:
- Constant pool entries
- Units with locals and blocks
- Instructions and terminators

---

## Comparison to Native Backend

| Aspect | Native (x86_64) | Bytecode (portable-v1) |
|--------|-----------------|------------------------|
| **Source** | MIR → LIR → Codegen → Machine → Assembly | MIR → Bytecode |
| **Target** | x86_64 SysV ELF | Portable VM |
| **Execution** | Direct CPU execution | Future VM interpretation or JIT |
| **Portability** | Linux x86_64 only | Any platform with VM |
| **Performance** | Native speed | VM overhead (mitigated by JIT) |
| **Startup** | Slower (linking) | Faster (no linking) |

---

## Future Enhancements

- **Bytecode executor**: Interpret portable-v1 programs
- **JIT compilation**: Compile hot bytecode paths to native
- **Bytecode versioning**: `portable-v2`, `portable-v3` with optimizations
- **Stack-based VM**: Alternative to register-based design
- **Serialization**: Save/load bytecode to files

---

## See Also

- **[Compiler Architecture](Compiler-Architecture)** — Bytecode in the pipeline
- **[Runtime System](Runtime-System)** — Runtime helpers called by bytecode
- **[Backend Strategy](.backend_strategy)** — Design rationale

---

*Last updated: April 2026 (v0.1.0)*