# Module 01: Ownership and Borrowing

This module covers Rust's most fundamental and unique feature: the ownership system. Understanding ownership is critical to mastering Rust.

## Learning Objectives

After completing this module, you will understand:

- How Rust's ownership rules eliminate entire classes of bugs
- The difference between move semantics and copy semantics
- How borrowing allows safe references without garbage collection
- When and how to use lifetime annotations
- Why Rust doesn't need a garbage collector

## Topics Covered

### 1. Ownership Rules

- **Rule 1**: Each value has a single owner
- **Rule 2**: When the owner goes out of scope, the value is dropped
- **Rule 3**: Ownership can be transferred (moved)

### 2. Move vs Copy Semantics

- Stack-allocated types (Copy trait)
- Heap-allocated types (Move semantics)
- Clone vs Copy

### 3. Borrowing

- Immutable references (`&T`)
- Mutable references (`&mut T`)
- The borrowing rules:
  - Any number of immutable references OR one mutable reference
  - References must always be valid

### 4. Lifetimes

- Lifetime annotation syntax
- Lifetime elision rules
- Struct lifetimes
- The `'static` lifetime

## Running the Examples

```bash
# Run the main demonstration
cargo watch -x run

# Run tests
cargo watch -x test

# Run specific example
cargo watch -x "run --example ownership_basics"
```

## Exercises

Work through the examples in order:

1. `ownership_basics.rs` - Basic ownership transfers
2. `borrowing.rs` - References and borrowing rules
3. `lifetimes.rs` - Lifetime annotations
4. `slice_lifetimes.rs` - Working with slices

## Key Concepts

### Ownership Transfer (Move)

```rust
let s1 = String::from("hello");
let s2 = s1; // s1 is moved to s2, s1 is no longer valid
```

### Borrowing

```rust
let s = String::from("hello");
let len = calculate_length(&s); // s is borrowed, not moved
println!("{}", s); // s is still valid
```

### Lifetimes

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

## Common Mistakes

1. **Using a value after it's been moved**
   ```rust
   let s1 = String::from("hello");
   let s2 = s1;
   println!("{}", s1); // Error: s1 was moved
   ```

2. **Returning a reference to a local variable**
   ```rust
   fn dangle() -> &String {
       let s = String::from("hello");
       &s  // Error: s goes out of scope
   }
   ```

3. **Multiple mutable references**
   ```rust
   let mut s = String::from("hello");
   let r1 = &mut s;
   let r2 = &mut s; // Error: can't have two mutable references
   ```

## Resources

- [The Rust Book - Chapter 4](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [Rust by Example - Ownership](https://doc.rust-lang.org/rust-by-example/scope/move.html)
- [Visualizing Memory Layout](https://rust-unofficial.github.io/too-many-lists/)

## Next Steps

After mastering ownership and borrowing, proceed to Module 02: Advanced Types to learn how to use Rust's type system to make invalid states unrepresentable.
