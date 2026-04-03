# Calynda Compiler Architecture

This document describes the internal architecture of the Calynda compiler, including the compilation pipeline, intermediate representations, and backend strategies.

## Overview

The Calynda compiler is written in C and implements a multi-stage lowering pipeline that transforms source code into executable machine code or portable bytecode.

## Compilation Pipeline

```
Source Code (.cal)
    ↓
[Tokenizer] → Tokens
    ↓
[Parser] → AST (Abstract Syntax Tree)
    ↓
[Symbol Table] → Symbol Resolution
    ↓
[Type Resolution] → Type Metadata
    ↓
[Type Checker] → Typed AST
    ↓
[HIR Lowering] → HIR (High-level IR)
    ↓
[MIR Lowering] → MIR (Mid-level IR)
    ↓
├─→ [LIR Lowering] → LIR (Low-level IR)
│       ↓
│   [Codegen Planning] → CodegenPlan
│       ↓
│   [Machine Emission] → MachineProgram
│       ↓
│   [Assembly Emission] → x86_64 Assembly
│       ↓
│   [GCC Linker] → Native Executable
│
└─→ [Bytecode Emission] → Portable Bytecode (portable-v1)
```

---

## Frontend: Lexical Analysis and Parsing

### Tokenizer

**Location**: [src/tokenizer.c](../compiler/src/tokenizer.c), [src/tokenizer.h](../compiler/src/tokenizer.h)

The tokenizer performs lexical analysis:

- Converts source text into a stream of tokens
- Tracks source locations (line, column) for error reporting
- Handles all Calynda literals: integers (decimal, hex, binary, octal), floats, strings, chars, booleans, null
- **Special feature**: Nested brace tracking for template interpolations
  - Allows lambdas with block bodies inside template `${...}` expressions
  - Example: `` `Result: ${(() -> { return 42; })()}` ``

### Parser

**Location**: [src/parser.c](../compiler/src/parser.c), [src/parser.h](../compiler/src/parser.h)

Recursive-descent parser implementing the full EBNF grammar:

- Preloads tokens for efficient lookahead
- Builds an Abstract Syntax Tree (AST)
- Attaches source spans to all AST nodes for diagnostics
- Supports both full-program parsing and standalone expression parsing
- Handles operator precedence correctly (17 levels)

**Grammar**: See [calynda.ebnf](../compiler/calynda.ebnf) for the complete EBNF specification.

### Abstract Syntax Tree (AST)

**Location**: [src/ast.c](../compiler/src/ast.c), [src/ast.h](../compiler/src/ast.h)

The AST represents the syntactic structure of the program:

- **Program**: Package, imports, top-level declarations
- **Declarations**: `start`, bindings (with modifiers: public/private/final)
- **Types**: Primitives, arrays (with optional size), void
- **Statements**: Local bindings, return, exit, throw, expression statements
- **Expressions**: Lambdas, assignments, ternary, binary ops, unary ops, calls, indexing, member access, literals, casts, array literals, templates

**AST Dumping**: [src/ast_dump.c](../compiler/src/ast_dump.c) provides human-readable AST output.

---

## Frontend: Semantic Analysis

### Symbol Table

**Location**: [src/symbol_table.c](../compiler/src/symbol_table.c), [src/symbol_table.h](../compiler/src/symbol_table.h)

Multi-scope symbol resolution:

- **Program scope**: Package name and imports
- **Top-level scope**: Global bindings and `start`
- **Nested scopes**: `start` body, lambda bodies, block statements

**Capabilities**:
- Tracks all symbol declarations (package, imports, globals, parameters, locals)
- Resolves identifier references to declarations
- Detects unresolved identifiers
- Reports duplicate symbols and import alias conflicts
- Records shadowing relationships for diagnostics

### Type Resolution

**Location**: [src/type_resolution.c](../compiler/src/type_resolution.c), [src/type_resolution.h](../compiler/src/type_resolution.h)

Resolves declared types before type checking:

- Resolves type annotations on bindings, parameters, locals, and casts
- Validates array dimensions
- Rejects invalid `void` usage (e.g., `void` in array types)
- Runs before type checking to prepare metadata

### Type Checker

**Location**: [src/type_checker.c](../compiler/src/type_checker.c), [src/type_checker.h](../compiler/src/type_checker.h)

Infers and validates types:

- **Inference**: Determines expression types from literals, operators, and declarations
- **Validation**: Ensures type compatibility for operations, assignments, calls, returns
- **Callable metadata**: Preserves parameter types and return types for lambdas
- **Control flow**: Enforces `start` signature, `exit;` restrictions, return/void rules
- **Assignment validation**: Prevents writes to temporaries, imports, packages, and `final` bindings

**Advanced checks**:
- Recursive l-value validation (e.g., `finalArray[0] = x` is forbidden)
- Compound assignment type compatibility
- Zero-argument callable auto-call in templates (must return non-void)

### Semantic Dump

**Location**: [src/semantic_dump.c](../compiler/src/semantic_dump.c), [src/semantic_dump.h](../compiler/src/semantic_dump.h)

Diagnostic output showing:
- Package and imports
- Hierarchical scope structure
- Declared and inferred types
- Identifier resolution edges
- Unresolved names
- Shadowing notes
- Type-check errors

---

## Middle End: IR Lowering

### HIR (High-Level Intermediate Representation)

**Location**: [src/hir.c](../compiler/src/hir.c), [src/hir.h](../compiler/src/hir.h)

First IR lowering from typed AST:

**Transformations**:
- Normalizes expression-bodied lambdas into block form
  - `(x) -> x + 1` becomes `(x) -> { return x + 1; }`
- Normalizes `start` expression bodies similarly
- Erases grouping expressions (parentheses)
- Converts `exit;` into `return;`
- Owns callable signatures (parameters + return type) for later stages

**Structure**: Closely mirrors AST but in normalized form.

### MIR (Mid-Level Intermediate Representation)

**Location**: [src/mir.c](../compiler/src/mir.c), [src/mir.h](../compiler/src/mir.h)

Machine-independent control-flow representation:

**Key Features**:
- **Units**: Separate callable units (`start`, `binding`, `init`, `lambda`)
- **Locals**: Explicit parameters, locals, and temporaries
- **Basic blocks**: Explicit labels, instructions, and terminators
- **Explicit control flow**: `branch`, `jump`, `return`, `throw` terminators
- **Short-circuit lowering**: `&&` and `||` become branch/join blocks
- **Ternary lowering**: `a ? b : c` becomes branch/join with synthetic merge locals
- **Closure construction**: `MIR_INSTR_CLOSURE` with explicit capture lists
- **Module init**: Top-level bindings lower to `__mir_module_init` unit

**Instructions**:
- Binary ops, unary ops, calls, casts
- Member access, index load/store
- Array literals, template construction
- Store operations (local, global, index, member)
- Closure construction

**Terminators**:
- `MIR_TERM_RETURN`
- `MIR_TERM_JUMP`
- `MIR_TERM_BRANCH` (conditional)
- `MIR_TERM_THROW`

**MIR is the split point** for native vs. bytecode backends.

### LIR (Low-Level Intermediate Representation)

**Location**: [src/lir.c](../compiler/src/lir.c), [src/lir.h](../compiler/src/lir.h)

Target-aware lowering for native compilation:

**Transformations**:
- Converts locals to **stack slots** and **virtual registers**
- Explicit incoming moves for captures and arguments
- Explicit outgoing call-argument setup
- Preserves block structure and terminators
- Target-specific register conventions (x86_64 SysV)

**Used by**: Native backend only (not bytecode).

---

## Backend: Code Generation

### Codegen Planning

**Location**: [src/codegen.c](../compiler/src/codegen.c), [src/codegen.h](../compiler/src/codegen.h)

Plans x86_64 SysV ELF code generation:

**Target definition** (x86_64 SysV):
- Integer returns in `rax`
- Closure environment in `r15`
- Argument registers: `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`
- Allocatable registers: `r10`, `r11`, `r12`, `r13`
- Spilling to stack when registers exhausted

**Instruction classification**:
- **Direct emission**: Scalar arithmetic, moves, direct calls, stores, returns, branches
- **Runtime helpers**: Closures, callable dispatch, member/index access, arrays, templates, throws

**Virtual register allocation**: Deterministic register assignment with spillover.

### Machine Emission

**Location**: [src/machine.c](../compiler/src/machine.c), [src/machine.h](../compiler/src/machine.h)

Emits x86_64 SysV instruction streams:

- Consumes LIR + CodegenPlan
- Generates prolog/epilogue code
- Helper-call setup (arguments in registers per SysV ABI)
- Conservative register preservation around calls
- Throw lowering to runtime helpers

**Runtime ABI**: [src/runtime_abi.c](../compiler/src/runtime_abi.c), [src/runtime_abi.h](../compiler/src/runtime_abi.h)

### Assembly Emission

**Location**: [src/asm_emit.c](../compiler/src/asm_emit.c), [src/asm_emit.h](../compiler/src/asm_emit.h)

Lowers `MachineProgram` to GNU assembler x86_64 syntax:

- Concrete stack addresses
- `.rodata` literals (strings, etc.)
- `.bss` global storage
- `.text` code sections
- **Executable entry glue**: `main`, `calynda_program_start` wrapper
- Per-lambda callable wrapper symbols
- `.note.GNU-stack` section for security
- Helper-slot packs in forward memory order

### Native Build Tool

**Location**: [src/build_native.c](../compiler/src/build_native.c)

Orchestrates native compilation:

1. Emits assembly (`.s` file)
2. Invokes `gcc` to assemble and link
3. Links with `runtime.o` (resolved relative to CLI binary)
4. Produces runnable executable

---

## Backend: Bytecode

### Bytecode ISA (portable-v1)

**Location**: [src/bytecode.c](../compiler/src/bytecode.c), [src/bytecode.h](../compiler/src/bytecode.h)

Portable bytecode format for future VM execution:

**Program structure**:
- Target tag: `portable-v1`
- Shared constant pool (literals, symbols, templates)
- Units corresponding to MIR units (`start`, `binding`, `init`, `lambda`)
- Basic blocks with labels, instructions, and terminators

**Instructions**:
- `BC_BINARY`, `BC_UNARY`, `BC_CLOSURE`, `BC_CALL`, `BC_CAST`
- `BC_MEMBER`, `BC_INDEX_LOAD`, `BC_ARRAY_LITERAL`, `BC_TEMPLATE`
- `BC_STORE_LOCAL`, `BC_STORE_GLOBAL`, `BC_STORE_INDEX`, `BC_STORE_MEMBER`

**Terminators**:
- `BC_RETURN`, `BC_JUMP`, `BC_BRANCH`, `BC_THROW`

**Values**: Explicit references (temp, local, global symbol, constant-pool entry)

### Bytecode Emission

**Location**: [src/emit_bytecode.c](../compiler/src/emit_bytecode.c)

Emits portable-v1 bytecode from MIR.

**Dumping**: [src/bytecode_dump.c](../compiler/src/bytecode_dump.c)

---

## Runtime System

**Location**: [src/runtime.c](../compiler/src/runtime.c), [src/runtime.h](../compiler/src/runtime.h)

The runtime provides:

### Object Model

All runtime values are **machine words** or **heap-object handles**:

- **Strings**: Immutable, UTF-8 or character sequence
- **Arrays**: Indexed collections
- **Closures**: Lambda + captured environment
- **Packages**: Module namespaces
- **Extern callables**: External function references
- **Template parts**: Parts for template construction

### Runtime Helpers

Entry points called by generated code:

- **`calynda_rt_make_closure`**: Construct closure objects
- **`calynda_rt_call`**: Dynamic callable dispatch
- **`calynda_rt_member`**: Member access (e.g., `stdlib.print`)
- **`calynda_rt_index_load/store`**: Array operations
- **`calynda_rt_array_literal`**: Construct arrays
- **`calynda_rt_template`**: Build template strings
- **`calynda_rt_throw`**: Throw values (currently terminates process)
- **`calynda_rt_cast`**: Dynamic type casting

### Startup

**`calynda_rt_start_process`**: Boxes `argv` into Calynda `string[]` before calling `start`.

### Static String Registration

Compileremitted static strings are registered before program execution.

---

## CLI Tool

**Location**: [src/calynda.c](../compiler/src/calynda.c)

The `calynda` CLI provides:

- **`build`**: Compile to native executable
- **`run`**: Build and execute
- **`asm`**: Emit and display assembly
- **`bytecode`**: Emit and display bytecode

**Installation**: [install.sh](../compiler/install.sh) installs the CLI + runtime.

---

## Testing

Comprehensive test suite in [compiler/tests/](../compiler/tests/):

- `test_tokenizer.c` — Tokenizer regression tests
- `test_ast.c` — AST construction tests
- `test_parser.c` — Parser tests
- `test_symbol_table.c` — Symbol resolution tests
- `test_type_resolution.c` — Type resolution tests
- `test_type_checker.c` — Type checking tests
- `test_hir_dump.c` — HIR lowering tests
- `test_mir_dump.c` — MIR lowering tests
- `test_lir_dump.c` — LIR lowering tests
- `test_codegen_dump.c` — Codegen planning tests
- `test_machine_dump.c` — Machine emission tests
- `test_asm_emit.c` — Assembly emission tests (validates with `gcc -c`)
- `test_runtime.c` — Runtime tests
- `test_bytecode_dump.c` — Bytecode emission tests
- `test_build_native.c` — End-to-end native build tests

---

## Backend Strategy

Calynda is **compiled-only**, with no interpreter path.

### Two Backends

1. **Native**: Primary backend for Linux x86_64 (complete in 0.1.0)
2. **Bytecode**: Secondary portable backend (emitter complete, executor planned)

### Design Decisions

- **MIR is the split point**: Native goes through LIR/Codegen/Machine/Assembly; bytecode emits directly from MIR.
- **No AST/HIR/MIR interpreters**: All execution must be compiled.
- **Runtime is shared infrastructure**: Not an interpreter surface.

See [backend_strategy.md](../backend_strategy.md) and [bytecode_isa.md](../bytecode_isa.md)for details.

---

## File Organization

```
compiler/
├── src/
│   ├── tokenizer.[ch]        # Lexical analysis
│   ├── parser.[ch]           # Parsing
│   ├── ast.[ch]              # AST structures
│   ├── ast_dump.[ch]         # AST dumping
│   ├── symbol_table.[ch]     # Symbol resolution
│   ├── type_resolution.[ch]  # Type resolution
│   ├── type_checker.[ch]     # Type checking
│   ├── semantic_dump.[ch]    # Semantic dumping
│   ├── hir.[ch]              # HIR lowering
│   ├── hir_dump.[ch]         # HIR dumping
│   ├── mir.[ch]              # MIR lowering
│   ├── mir_dump.c            # MIR dumping
│   ├── lir.[ch]              # LIR lowering
│   ├── lir_dump.c            # LIR dumping
│   ├── codegen.[ch]          # Codegen planning
│   ├── codegen_dump.c        # Codegen dumping
│   ├── machine.[ch]          # Machine emission
│   ├── asm_emit.[ch]         # Assembly emission
│   ├── bytecode.[ch]         # Bytecode structures
│   ├── bytecode_dump.c       # Bytecode dumping
│   ├── runtime.[ch]          # Runtime system
│   ├── runtime_abi.[ch]      # Runtime ABI definitions
│   ├── calynda.c             # CLI tool
│   ├── build_native.c        # Native build tool
│   ├── emit_asm.c            # Assembly emission CLI
│   └── emit_bytecode.c       # Bytecode emission CLI
├── tests/                    # Comprehensive test suite
├── calynda.ebnf              # Grammar specification
├── Makefile                  # Build system
└── install.sh                # Installation script
```

---

## Next Steps

- **[Runtime System](Runtime-System.md)** — Deep dive into runtime internals
- **[Bytecode Format](Bytecode-Format.md)** — Detailed bytecode specification
- **[Contributing](Contributing.md)** — How to contribute to the compiler

---

*Last updated: April 2026 (v0.1.0)*