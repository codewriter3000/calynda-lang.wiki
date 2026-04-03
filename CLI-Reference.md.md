# Calynda CLI Reference

Complete reference for the `calynda` command-line tool.

## Synopsis

```
calynda <command> [options] <file>
```

## Commands

### `build` — Compile to Native Executable

Compiles a Calynda program to a native Linux x86_64 executable.

**Usage:**

```bash
calynda build <source.cal>
```

**Example:**

```bash
calynda build hello.cal
```

**Output:**
- Executable file (same name as source, without `.cal` extension)

**Process:**
1. Parses and type-checks the source
2. Lowers through AST → HIR → MIR → LIR
3. Generates x86_64 assembly
4. Links with runtime using GCC
5. Produces executable

---

### `run` — Build and Execute

Builds the program and immediately runs it with the provided arguments.

**Usage:**

```bash
calynda run <source.cal> [program-args...]
```

**Example:**

```bash
calynda run greet.cal Alice Bob
```

Equivalent to:

```bash
calynda build greet.cal
./greet Alice Bob
```

---

### `asm` — Emit Assembly

Compiles to assembly and displays the generated x86_64 code.

**Usage:**

```bash
calynda asm <source.cal>
```

**Example:**

```bash
calynda asm hello.cal
```

**Output:**
- GNU assembler x86_64 syntax printed to stdout
- Includes `.text`, `.rodata`, `.bss` sections
- Shows runtime helper calls
- Displays entry point glue (`main`, `calynda_program_start`)

**Use cases:**
- Understanding code generation
- Debugging performance issues
- Learning x86_64 assembly

---

### `bytecode` — Emit Portable Bytecode

Compiles to portable-v1 bytecode and displays the program structure.

**Usage:**

```bash
calynda bytecode <source.cal>
```

**Example:**

```bash
calynda bytecode hello.cal
```

**Output:**
- Bytecode program structure
- Constant pool (literals, symbols, templates)
- Units (start, bindings, init, lambdas)
- Basic blocks with labels
- Instructions and terminators

**Use cases:**
- Understanding bytecode generation
- Inspecting portable program representation
- Preparing for future VM execution

---

## Options

### Global Options

Currently, the Calynda CLI does not have global options like `--verbose` or `--version`. These may be added in future releases.

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error (parse error, type error, etc.) |
| `>1` | Program exit code (from `start` return value) |

---

## Environment

### Runtime Resolution

The `calynda` CLI expects `runtime.o` to be located **relative to the CLI binary**:

```
lib/calynda/
├── calynda        (actual binary)
└── runtime.o      (runtime object file)
```

If you use a launcher script in `bin/calynda`, ensure it invokes the real binary located next to `runtime.o`.

### Installation Paths

Default install locations:

- **User install**: `~/.local/bin/calynda` → `~/.local/lib/calynda/calynda`
- **System install** (`--prefix /usr/local`): calynda → `/usr/local/lib/calynda/calynda`

---

## Examples

### Compile and Run

```bash
# Create source file
cat > factorial.cal << 'EOF'
import io.stdlib;

start(string[] args) -> {
    var fact = (int32 n) -> (n <= 1) ? 1 : n * fact(n - 1);
    var result = fact(5);
    stdlib.print(`5! = ${result}`);
    return 0;
};
EOF

# Build
calynda build factorial.cal

# Run
./factorial
```

### Quick Run

```bash
calynda run factorial.cal
```

### Inspect Assembly

```bash
calynda asm factorial.cal | less
```

### Inspect Bytecode

```bash
calynda bytecode factorial.cal | less
```

---

## Troubleshooting

### Command Not Found

If `calynda` is not found:

1. Ensure installation completed successfully
2. Check that the install directory is on your `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

3. Add to `~/.bashrc` or `~/.zshrc` to make permanent

### Compilation Errors

Calynda reports errors with line and column numbers:

```
Error at 5:10: undefined identifier 'stdl'
```

- **Line 5, column 10**: Check for typos (here, `stdl` should be `stdlib`)

### Linker Errors

If you see linker errors about `runtime.o`:

- Ensure `runtime.o` exists next to the `calynda` binary
- Reinstall using install.sh

### GCC Not Found

Calynda uses `gcc` for final linking. Install it:

```bash
# Debian/Ubuntu
sudo apt-get install gcc

# Fedora/RHEL
sudo dnf install gcc

# Arch
sudo pacman -S gcc
```

---

## Implementation Notes

### Source Files

- **`src/calynda.c`**: Main CLI entry point
- **`src/build_native.c`**: Native build orchestration
- **`src/emit_asm.c`**: Assembly emission tool
- **`src/emit_bytecode.c`**: Bytecode emission tool

### Build Process

The `calynda` binary is built with:

```bash
make -C compiler calynda
```

Output: calynda

---

## Future Enhancements

Planned for future releases:

- **`--version`**: Display compiler version
- **`--help`**: Display usage information
- **`--verbose`**: Detailed compilation output
- **`--output`**: Specify output file name
- **`--optimize`**: Optimization levels
- **`check`**: Type-check without compiling
- **`fmt`**: Format source code
- **`lsp`**: Language server mode

---

## See Also

- **[Getting Started](Getting-Started.md)** — Installation and first program
- **[Language Guide](Language-Guide.md)** — Calynda language reference
- **[Compiler Architecture](Compiler-Architecture.md)** — Internals

---

*Last updated: April 2026 (v0.1.0)*