# GitHub Copilot Instructions

## Repository Context

This is a Rust learning repository organized as a Cargo workspace. Each numbered directory is an independent project focusing on specific Rust concepts for developers learning the language.

## Code Generation Guidelines

### 1. Educational Code Style

When generating Rust code for this repository:

- **Prioritize clarity over cleverness** - code should teach, not confuse
- **Add extensive comments** explaining Rust-specific behavior
- **Include comparisons** to other languages when helpful (e.g., "Unlike C++, Rust requires...")
- **Explain ownership semantics** explicitly in comments when ownership transfers, borrows occur, or lifetimes matter
- **Comment on performance** when using zero-cost abstractions
- **Show both working and non-working examples** (comment out the non-working code and explain why it fails)

### 2. Project Structure

Each learning module follows this structure:

```
0X-concept-name/
├── Cargo.toml
├── src/
│   ├── main.rs or lib.rs
│   └── additional modules
├── examples/
│   └── example_name.rs
└── tests/
    └── integration_tests.rs
```

When creating new files:
- `src/main.rs` - for executable demonstrations
- `src/lib.rs` - for library-style learning with exported functions
- `examples/*.rs` - for runnable examples of specific concepts
- `tests/*.rs` - for comprehensive tests demonstrating understanding

### 3. Documentation Standards

Every function, struct, enum, and trait should have:

```rust
/// Brief description of what this does
///
/// # Rust-Specific Behavior
/// Explain unique Rust aspects (ownership, lifetimes, zero-cost, etc.)
///
/// # Examples
/// ```
/// // Runnable example
/// ```
///
/// # Panics / Errors
/// When applicable
```

### 4. Common Patterns for This Repository

**Ownership Demonstrations:**
```rust
// Good: Explain ownership transfer
let s1 = String::from("hello");
let s2 = s1; // Ownership moved to s2, s1 is now invalid
// println!("{}", s1); // This would not compile - ownership was transferred
```

**Lifetime Annotations:**
```rust
// Good: Explain why lifetime is needed
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    // Returns a reference that lives as long as the shortest input
    if x.len() > y.len() { x } else { y }
}
```

**Error Handling:**
```rust
// Good: Use Result for learning
fn parse_number(s: &str) -> Result<i32, ParseIntError> {
    // The ? operator propagates errors up the call stack
    s.parse::<i32>()
}
```

### 5. Testing Guidelines

Write tests that demonstrate concept understanding:

```rust
#[test]
fn test_ownership_transfer_invalidates_original() {
    let s1 = String::from("hello");
    let s2 = s1; // Move occurs

    // This test verifies that we understand s1 is no longer valid
    assert_eq!(s2, "hello");
    // Cannot use s1 here - it's been moved
}

#[test]
#[should_panic(expected = "index out of bounds")]
fn test_demonstrates_panic_behavior() {
    let v = vec![1, 2, 3];
    let _ = v[99]; // Will panic
}
```

### 6. Dependencies

When suggesting dependencies:
- **Prefer standard library** for core concepts
- **Use popular crates** for real-world patterns (tokio, serde, clap)
- **Always add dependencies to Cargo.toml** with explanatory comments:

```toml
[dependencies]
# For async/await demonstrations
tokio = { workspace = true, features = ["rt-multi-thread", "macros"] }

# For serialization examples
serde = { workspace = true }
```

### 7. cargo-watch Integration

Every project should work with `cargo watch`. Ensure:
- Projects with `main.rs` can run with `cargo watch -x run`
- Library projects work with `cargo watch -x test`
- Examples can be run with `cargo watch -x "run --example name"`

### 8. Module-Specific Guidelines

**Module 01 (Ownership):**
- Show move semantics explicitly
- Demonstrate borrow checker errors (in comments)
- Explain Stack vs Heap

**Module 06 (Concurrency):**
- Always explain `Send` and `Sync` bounds
- Show both thread-based and async approaches
- Comment on performance trade-offs

**Module 08 (Macros):**
- Show macro expansion in comments
- Explain hygiene
- Demonstrate both declarative and procedural macros

**Module 09 (Unsafe):**
- Always document safety invariants
- Provide safe wrappers
- Explain undefined behavior risks

### 9. Anti-Patterns to Avoid

- **Don't use `.unwrap()` without explanation** - show proper error handling
- **Don't use `clone()` unnecessarily** - explain when cloning is needed vs borrowing
- **Don't ignore compiler warnings** - they're teaching opportunities
- **Don't use deprecated features** - use modern Rust idioms
- **Don't skip error cases** - show both happy path and error handling

### 10. Code Examples Format

Always structure examples like this:

```rust
//! # Concept Being Demonstrated
//!
//! This example shows [specific concept] and demonstrates:
//! - Point 1
//! - Point 2
//!
//! ## Rust-Specific Notes
//! Explain what makes this uniquely Rust

fn main() {
    // Step 1: Setup with explanation
    let data = vec![1, 2, 3];

    // Step 2: Demonstrate concept
    // Explain what happens here at ownership/type level
    let result = process_data(&data);

    // Step 3: Show observable behavior
    println!("Result: {:?}", result);
}

fn process_data(data: &[i32]) -> Vec<i32> {
    // Explain why we take &[i32] instead of Vec<i32>
    // (Answer: borrowing vs ownership)
    data.iter().map(|x| x * 2).collect()
}
```

### 11. Workspace Awareness

When adding code:
- Check if dependency is already in `workspace.dependencies`
- Use workspace version: `dependency = { workspace = true }`
- Maintain consistency across all 12 modules

### 12. Performance Comments

When relevant, explain performance characteristics:

```rust
// This is a zero-cost abstraction - compiles to the same code
// as a hand-written loop with no function call overhead
let sum: i32 = vec.iter().sum();

// This allocates - explain why
let owned: Vec<_> = vec.iter().cloned().collect();

// This doesn't allocate - explain why
let slice: &[i32] = &vec;
```

## Quick Reference

**Run a project**: `cargo watch -x run`
**Test a project**: `cargo watch -x test`
**Run example**: `cargo watch -x "run --example name"`
**Check all**: `cargo check --workspace`
**Test all**: `cargo test --workspace`

## Remember

The goal is to teach Rust deeply. Every code suggestion should help the learner understand not just "what" the code does, but "why" it works this way in Rust's unique model of ownership, borrowing, and zero-cost abstractions.
