# Quick Start Guide

Get started learning Rust with this repository in under 5 minutes.

## Prerequisites

Ensure you have:
- Rust toolchain installed (check with `rustc --version`)
- `cargo-watch` installed: `cargo install cargo-watch`

## Step 1: Verify Setup

From the repository root:

```bash
# Check that all projects build
cargo check --workspace

# Run all tests
cargo test --workspace
```

## Step 2: Start with Module 01

```bash
cd 01-ownership-borrowing

# Read the module README
cat README.md

# Run the main program with auto-reload
cargo watch -x run

# Or run tests with auto-reload
cargo watch -x test
```

## Step 3: Work Through Examples

Each module has examples you can run:

```bash
# List available examples
ls examples/

# Run a specific example
cargo run --example example_name

# With auto-reload
cargo watch -x "run --example example_name"
```

## Typical Workflow

1. **Read the module README** - Understand what you'll learn
2. **Read the STUDY_PLAN.md section** - Get detailed objectives
3. **Run the main program** - See the concept in action
4. **Study the code** - Read comments and understand the implementation
5. **Run the tests** - See how concepts are validated
6. **Modify and experiment** - Change the code and see what happens
7. **Complete exercises** - Practice what you learned

## cargo-watch Commands

### Most Common

```bash
# Run on save
cargo watch -x run

# Test on save
cargo watch -x test

# Check syntax on save (fastest)
cargo watch -x check

# Chain commands
cargo watch -x check -x test -x run
```

### Advanced

```bash
# Run with custom arguments
cargo watch -x "run --release"

# Run specific test
cargo watch -x "test test_name"

# Clear screen before each run
cargo watch -c -x run

# Watch specific files only
cargo watch -w src/ -x run
```

## Learning Path

Follow the modules in order:

1. **01-ownership-borrowing** - Start here (most important)
2. **02-advanced-types** - Type system fundamentals
3. **03-error-handling** - Handling errors the Rust way
4. **04-traits-generics** - Polymorphism without runtime cost
5. **05-smart-pointers** - Advanced memory management
6. **06-concurrency** - Safe concurrent programming
7. **07-iterators-closures** - Functional programming patterns
8. **08-macros** - Metaprogramming in Rust
9. **09-unsafe-ffi** - Low-level programming
10. **10-advanced-traits** - Advanced type system features
11. **11-zero-cost-abstractions** - Performance optimization
12. **12-real-world-projects** - Putting it all together

## Tips

### For Beginners
- Don't rush through Module 01 - ownership is fundamental
- Fight the borrow checker to understand it
- Read compiler error messages carefully - they're helpful
- Comment out code that doesn't compile to understand why

### For Faster Learning
- Use `cargo watch` to get instant feedback
- Modify examples to break them, then fix them
- Read the generated code with `cargo expand` (requires cargo-expand)
- Use `cargo doc --open` to read local documentation

### For Best Results
- Write code by hand instead of copy-paste
- Explain concepts to someone else (or to yourself)
- Solve problems without looking at solutions first
- Join the Rust community forums for help

## Troubleshooting

### cargo-watch not installed
```bash
cargo install cargo-watch
```

### Compilation errors
```bash
# Check what's wrong
cargo check

# Get detailed error info
cargo check --verbose

# Clean and rebuild
cargo clean && cargo build
```

### Workspace issues
```bash
# From repository root
cargo check --workspace

# Check specific project
cargo check -p project-name
```

## Getting Help

- Read the module README for concept-specific help
- Check [STUDY_PLAN.md](STUDY_PLAN.md) for detailed learning objectives
- See [CLAUDE.md](CLAUDE.md) for AI assistant usage
- Visit [The Rust Book](https://doc.rust-lang.org/book/) for official docs
- Ask in [Rust Users Forum](https://users.rust-lang.org/)

## Next Steps

After the quick start:

1. Review [STUDY_PLAN.md](STUDY_PLAN.md) for the complete curriculum
2. Set a learning schedule (suggested: 1 module per week)
3. Join Rust community for support
4. Start building your own projects

Happy learning!
