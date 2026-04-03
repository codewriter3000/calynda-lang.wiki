# Welcome to Calynda

Calynda is a **compiled functional systems programming language** designed to bring modern functional programming paradigms to systems-level development.

## Quick Links

- **[Getting Started](Getting-Started.md)** - Install Calynda and write your first program
- **[Language Guide](Language-Guide.md)** - Learn the Calynda language
- **[Compiler Architecture](Compiler-Architecture.md)** - Understand the compilation pipeline
- **[CLI Reference](CLI-Reference.md)** - Command-line tool documentation
- **[Runtime System](Runtime-System.md)** - How Calynda's runtime works

## What is Calynda?

Calynda is a compiled language that combines:

- **Functional-first design** — all functions are first-class lambdas
- **Native compilation** — compiles to x86_64 assembly for Linux
- **Portable bytecode** — also emits platform-independent bytecode
- **Garbage collection** — automatic memory management
- **Zero interpreter overhead** — everything is compiled, never interpreted

## Current Status

**Version 0.2.0** (April 2026) is the first public release featuring:

- ✅ End-to-end native compilation for Linux x86_64
- ✅ Portable bytecode emission (portable-v1)
- ✅ Full semantic analysis and type checking
- ✅ Multi-stage IR lowering (AST → HIR → MIR → LIR → Machine code)
- ✅ Runtime support for closures, dynamic dispatch, and templates
- ✅ VS Code syntax highlighting extension
- ⏳ Bytecode executor (planned for future release)
- ⏳ Language server protocol support (planned)

## Philosophy

Calynda follows three core principles:

1. **Java-first, C-second syntax** — Familiar to developers from mainstream languages
2. **Compiled execution only** — No interpreter path; performance through compilation
3. **Minimize language surface** — Features that can be implemented as external C/assembly adapters don't belong in the core language

## Repository Structure

```
calynda-lang/
├── compiler/          # C compiler, runtime, and CLI
├── mcp-server/        # MCP server for AI assistant integration
└── vscode-calynda/    # VS Code syntax extension
```

## Community & Support

- **GitHub**: [calynda-lang repository](#)
- **Issues**: Report bugs or request features
- **Discussions**: Ask questions and share ideas

---

*Last updated: April 2026 (v0.1.0)*