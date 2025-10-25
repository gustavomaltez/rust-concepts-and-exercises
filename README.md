# Rust Concepts and Exercises

A comprehensive, hands-on learning repository for mastering Rust programming concepts from intermediate to advanced level. This repository is designed for developers with experience in other programming languages who want to deeply understand Rust's unique features and paradigms.

## Overview

This repository is organized as a Cargo workspace with multiple independent projects. Each project focuses on a specific Rust concept with practical examples and exercises. All projects support hot-reloading with `cargo-watch` for an optimal learning experience.

## Structure

The repository follows a progressive learning path:

```
rust-concepts-and-exercises/
├── 01-ownership-borrowing/    # Ownership, borrowing, and lifetimes
├── 02-advanced-types/          # Enums, pattern matching, type system
├── 03-error-handling/          # Result, Option, custom errors
├── 04-traits-generics/         # Traits, generics, trait bounds
├── 05-smart-pointers/          # Box, Rc, RefCell, Arc, Mutex
├── 06-concurrency/             # Threads, channels, async/await
├── 07-iterators-closures/      # Iterator patterns, closure captures
├── 08-macros/                  # Declarative and procedural macros
├── 09-unsafe-ffi/              # Unsafe Rust, FFI, raw pointers
├── 10-advanced-traits/         # Associated types, GATs, trait objects
├── 11-zero-cost-abstractions/  # Performance optimization patterns
└── 12-real-world-projects/     # Integration projects
```

## Quick Start

### Prerequisites

- Rust toolchain (rustc, cargo) - assumed already installed
- `cargo-watch` for auto-recompilation:
  ```bash
  cargo install cargo-watch
  ```

### Running a Project

Navigate to any concept folder and use cargo-watch:

```bash
cd 01-ownership-borrowing
cargo watch -x run
```

For tests with auto-reload:

```bash
cargo watch -x test
```

For specific examples:

```bash
cargo watch -x "run --example example_name"
```

## Learning Path

See [STUDY_PLAN.md](STUDY_PLAN.md) for the complete curriculum with detailed topics, exercises, and learning objectives for each module.

## Development

### Workspace Commands

From the root directory:

- **Build all projects**: `cargo build --workspace`
- **Test all projects**: `cargo test --workspace`
- **Check all projects**: `cargo check --workspace`
- **Run specific project**: `cargo run -p project-name`
- **Test specific project**: `cargo test -p project-name`

### Individual Project Commands

Within each project directory:

- **Development mode**: `cargo watch -x run`
- **Test mode**: `cargo watch -x test`
- **Check on save**: `cargo watch -x check`
- **Multi-command**: `cargo watch -x check -x test -x run`

## AI Assistant Support

This repository is optimized for use with:
- **Claude Code** - See [CLAUDE.md](CLAUDE.md) for specific guidance
- **GitHub Copilot** - See [.github/copilot-instructions.md](.github/copilot-instructions.md)

## Contributing

When adding new concepts or exercises:
1. Create a new workspace member in the appropriate sequence
2. Include comprehensive comments explaining Rust-specific behavior
3. Add both runnable examples and unit tests
4. Update STUDY_PLAN.md with the new content
5. Ensure cargo-watch works correctly with the new project

## Resources

- [The Rust Book](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rustlings](https://github.com/rust-lang/rustlings)
- [Rust Design Patterns](https://rust-unofficial.github.io/patterns/)
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/)
