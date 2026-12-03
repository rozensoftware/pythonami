# Architecture

Python68K compiles Language Level 0.1–0.8 source through the following pipeline:

```text
source → tokenizer → parser (AST) → symbol analysis → compiler → verifier → stack VM
```

## Execution model

Python68K is a **stack-based virtual machine** that executes bytecode compiled from Python-compatible source code. The runtime features:

- **Bytecode compilation**: Source is tokenized, parsed into an abstract syntax tree (AST), and compiled to stable bytecode with explicit operands.
- **Verification**: Bytecode is validated before execution to ensure correctness (stack depth, branch targets, opcode legality).
- **Stack VM**: Execution on an explicit value stack with frame management for function calls and exception handling.
- **Type system**: Scalars (int, float, bool, None), strings (UTF-8), and containers (list, tuple, dict, set) with reference-counted object management.
- **Functions and generators**: User functions with local/global scope; generators with lazy evaluation via `yield`.
- **Exception handling**: Try/except/finally blocks with catchable exception objects and traceback support.
- **Modules and imports**: Import system with module caching and `sys.path` lookup.

## Platform support

- **Host**: Portable ANSI C89, compiled with GCC for Linux/x86 (or other hosts).
- **Amiga**: Portable ANSI C89, cross-compiled with vbcc for AmigaOS 2.x+ on Motorola 68000 (no 68020 or FPU required).
- **I/O and system calls**: Abstracted through a platform layer supporting file operations, environment variables (host) / Amiga assigns, and process execution (host only).

## Implementation strategy

Python68K prioritizes correctness, predictability, and minimal dependencies over performance or feature completeness. All dynamic objects are explicitly reference-counted. Memory is tracked by an allocator that reports statistics on request. The runtime is designed to be portable, testable, and auditable on both small classic systems (68000 Amiga) and modern hosts.
