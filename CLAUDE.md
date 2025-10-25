# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a Rust learning repository organized as a Cargo workspace. Each numbered directory (01-ownership-borrowing, 02-advanced-types, etc.) is an independent Rust project focusing on specific language concepts. The repository targets developers with programming experience who want to master Rust's unique features.

## Project Structure

- **Cargo Workspace**: Root `Cargo.toml` defines all project members
- **Numbered Projects**: Each `0X-concept-name/` directory is a complete Cargo project
- **Progressive Learning**: Projects build on each other sequentially
- **Examples Directory**: Each project may have `examples/` for runnable demonstrations
- **Tests**: Comprehensive unit tests in each project to validate understanding

## Common Commands

### Workspace-Level Commands

From repository root:

```bash
# Build all projects
cargo build --workspace

# Test all projects
cargo test --workspace

# Check all projects without building
cargo check --workspace

# Run specific project
cargo run -p project-name

# Test specific project
cargo test -p project-name
```

### Project-Level Commands

Within any `0X-*/` directory:

```bash
# Development with auto-reload
cargo watch -x run

# Test with auto-reload
cargo watch -x test

# Check syntax on save
cargo watch -x check

# Chain multiple commands
cargo watch -x check -x test -x run

# Run specific example
cargo run --example example_name
cargo watch -x "run --example example_name"

# Run specific test
cargo test test_name
cargo test --test integration_test_name
```

## Development Workflow

### Adding New Concept Projects

1. Create directory with sequential number: `0X-concept-name/`
2. Initialize with `cargo init --name concept-name` inside the directory
3. Add to workspace members in root `Cargo.toml`
4. Create examples in `examples/` directory
5. Add comprehensive tests demonstrating the concept
6. Update `STUDY_PLAN.md` with learning objectives
7. Verify `cargo watch` works correctly

### Code Style for Learning

- **Extensive Comments**: Explain Rust-specific behavior, not just what code does
- **Comparison Comments**: Compare to other languages when helpful (e.g., "Unlike C++, Rust...")
- **Ownership Annotations**: Explicitly comment on ownership transfers, borrows, lifetimes
- **Error Examples**: Include examples of what doesn't compile and why
- **Performance Notes**: Explain zero-cost abstractions and performance implications

### Example Structure

Each example should:
- Start with a comment block explaining the concept
- Include runnable `main()` function
- Demonstrate both correct usage and common pitfalls
- Use `println!` to show observable behavior
- Include inline comments for non-obvious Rust semantics

### Test Structure

Tests should:
- Cover both happy path and edge cases
- Demonstrate concept understanding, not just correctness
- Use descriptive test names: `test_ownership_transfer_invalidates_original`
- Include `#[should_panic]` for demonstrating compile-time guarantees at runtime

## Project-Specific Notes

### cargo-watch Integration

Every project must work with `cargo-watch`. Common configurations:

- `cargo watch -x run` - for projects with `main.rs`
- `cargo watch -x test` - for library-focused projects
- `cargo watch -x "run --example name"` - for example-heavy projects

### Unsafe Code (Projects 09+)

- Always document why `unsafe` is necessary
- Explain the invariants that must be upheld
- Provide safe wrappers when possible
- Reference Rustonomicon sections

### Async Code (Project 06)

- Use `tokio` runtime for async examples
- Explain executor vs futures vs tasks
- Compare with sync equivalents
- Show common pitfalls (e.g., blocking in async)

## AI Assistant Workflow

When asked to:

1. **Explain a concept**: Read the relevant project, then provide explanation with code references
2. **Add exercise**: Create in appropriate project's `examples/` or `tests/`, update STUDY_PLAN.md
3. **Fix compilation error**: Explain the Rust principle being violated, not just the fix
4. **Add new concept**: Create new numbered directory, full project setup, update workspace
5. **Debug**: Use `cargo check` first, explain borrow checker messages in detail

## Testing Philosophy

- Tests are teaching tools, not just validation
- Include tests that demonstrate "this won't compile" with commented-out code
- Use doc tests in comments to show usage examples
- Property-based tests (with `proptest`) for advanced projects

## Dependencies

Keep dependencies minimal and educational:
- Prefer standard library when teaching core concepts
- Use popular crates for real-world patterns (tokio, serde, etc.)
- Always explain why a dependency is needed
- Pin versions in `Cargo.toml` for reproducibility
