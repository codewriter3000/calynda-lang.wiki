# Getting Started with Calynda

This guide will help you install Calynda and write your first program.

## Prerequisites

Before installing Calynda, ensure you have:

- **Operating System**: Linux (x86_64)
- **Compiler**: GCC (for linking)
- **Build Tools**: `make` and standard Unix utilities

## Installation

### Standard Installation

The easiest way to install Calynda:

```bash
cd calynda-lang
sh ./compiler/install.sh
```

This installs:
- `calynda` CLI tool in your user bin directory
- Runtime libraries (`runtime.o`) in `~/.local/lib/calynda/`
- The main compiler binary alongside the runtime

### Custom Installation Path

To install to a custom location:

```bash
sh ./compiler/install.sh --prefix /usr/local
```

### Verify Installation

Check that Calynda is installed correctly:

```bash
calynda --version
```

If the command isn't found, add the bin directory to your `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Add this line to your `~/.bashrc` or `~/.zshrc` to make it permanent.

## Your First Calynda Program

### Hello World

Create a file named `hello.cal`:

```cal
import io.stdlib;

start(string[] args) -> {
    stdlib.print("Hello, Calynda!");
    return 0;
};
```

### Understanding the Code

- **`import io.stdlib;`** — Imports the standard library for I/O operations
- **`start(string[] args)`** — The entry point function (like `main` in C)
- **`-> { ... }`** — Lambda body syntax
- **`return 0;`** — Returns an exit code (0 = success)

### Build and Run

Compile your program:

```bash
calynda build hello.cal
```

This creates an executable `hello`. Run it:

```bash
./hello
```

Output:
```
Hello, Calynda!
```

## Quick Build and Run

Combine building and running in one command:

```bash
calynda run hello.cal
```

## Your Second Program: Using Arguments

Create `greet.cal`:

```cal
import io.stdlib;

start(string[] args) -> {
    var name = args[0];
    var message = `Hello, ${name}!`;
    stdlib.print(message);
    return 0;
};
```

Run it:

```bash
calynda run greet.cal World
```

Output:
```
Hello, World!
```

### New Concepts

- **`var name = args[0];`** — Type-inferred variable binding
- **Template literals** — `` `Hello, ${name}!` `` for string interpolation

## Working with Lambdas

Calynda is lambda-based. Here's a simple calculator:

```cal
import io.stdlib;

start(string[] args) -> {
    var add = (int32 a, int32 b) -> a + b;
    var multiply = (int32 a, int32 b) -> a * b;
    
    var result = add(5, 3);
    stdlib.print(`5 + 3 = ${result}`);
    
    result = multiply(4, 7);
    stdlib.print(`4 * 7 = ${result}`);
    
    return 0;
};
```

## Inspecting Compiler Output

Calynda provides several inspection commands:

### View Assembly

```bash
calynda asm hello.cal
```

Shows the generated x86_64 assembly code.

### View Bytecode

```bash
calynda bytecode hello.cal
```

Shows the portable bytecode representation.

## Next Steps

- **[Language Guide](Language-Guide.md)** — Learn Calynda's syntax and features
- **[CLI Reference](CLI-Reference.md)** — Explore all CLI commands
- **Examples** — More code examples
- **[VS Code Extension](VSCode-Extension.md)** — Set up syntax highlighting

---

*Last updated: April 2026 (v0.1.0)*