# Rust Study Plan

A comprehensive curriculum for mastering Rust from intermediate to advanced level. This plan assumes you have programming experience in other languages and understand basic programming concepts.

## Learning Objectives

By completing this curriculum, you will:
- Master Rust's ownership system and borrow checker
- Understand zero-cost abstractions and performance optimization
- Write safe concurrent and parallel code
- Use advanced type system features (GATs, trait objects, etc.)
- Work with unsafe Rust and FFI responsibly
- Build production-ready applications with idiomatic Rust

---

## Module 01: Ownership and Borrowing

**Directory**: `01-ownership-borrowing/`

### Core Concepts

1. **Ownership Rules**
   - Move semantics vs. copy semantics
   - Stack vs. heap allocation
   - Drop trait and RAII pattern
   - Ownership transfer in function calls and returns

2. **Borrowing**
   - Immutable references (`&T`)
   - Mutable references (`&mut T`)
   - Borrow checker rules and lifetime guarantees
   - Reference validity and dangling references

3. **Lifetimes**
   - Lifetime annotations syntax
   - Lifetime elision rules
   - Multiple lifetime parameters
   - Lifetime bounds on structs and functions
   - `'static` lifetime

### Exercises

- Implement a simple linked list (understanding ownership challenges)
- Create a string splitting function with proper lifetime annotations
- Build a resource pool with borrow tracking
- Fix common borrow checker errors (learning by debugging)

### Key Takeaways

- Why Rust doesn't need a garbage collector
- How the borrow checker prevents data races at compile time
- When to use owned values vs. references

---

## Module 02: Advanced Types

**Directory**: `02-advanced-types/`

### Core Concepts

1. **Enums and Pattern Matching**
   - Sum types and algebraic data types
   - `match` exhaustiveness checking
   - Pattern syntax (destructuring, guards, ranges)
   - `if let` and `while let` expressions

2. **Type System Features**
   - Newtype pattern for type safety
   - Type aliases with `type`
   - Never type (`!`)
   - Unit type and unit structs
   - Tuple structs

3. **Advanced Patterns**
   - @ bindings
   - Multiple patterns with `|`
   - Ignoring values with `_` and `..`
   - Match guards
   - Pattern matching in function parameters

### Exercises

- Implement a state machine using enums
- Create a CLI parser with pattern matching
- Build a type-safe units system (newtype pattern)
- Implement algebraic data types for expression trees

### Key Takeaways

- How to use types to make invalid states unrepresentable
- Pattern matching as a control flow mechanism
- Zero-cost abstractions with newtypes

---

## Module 03: Error Handling

**Directory**: `03-error-handling/`

### Core Concepts

1. **Result and Option**
   - `Result<T, E>` for recoverable errors
   - `Option<T>` for optional values
   - Combinators: `map`, `and_then`, `or_else`, `unwrap_or`
   - The `?` operator for error propagation

2. **Custom Error Types**
   - Implementing `std::error::Error`
   - Error type composition
   - Using `thiserror` crate
   - Using `anyhow` for application errors

3. **Error Handling Patterns**
   - Early returns with `?`
   - Error conversion and `From` trait
   - Multiple error types in one function
   - When to panic vs. return Result

### Exercises

- Build a parser with custom error types
- Create a file processing pipeline with proper error handling
- Implement retry logic with Result
- Build a library with ergonomic error types

### Key Takeaways

- How Rust forces you to handle errors explicitly
- When to use `Result` vs. `Option` vs. `panic!`
- Designing error types for libraries vs. applications

---

## Module 04: Traits and Generics

**Directory**: `04-traits-generics/`

### Core Concepts

1. **Traits Fundamentals**
   - Defining and implementing traits
   - Default method implementations
   - Trait bounds and where clauses
   - Orphan rule and coherence

2. **Generics**
   - Generic functions and structs
   - Generic type parameters and constraints
   - Monomorphization and code generation
   - Const generics

3. **Advanced Trait Concepts**
   - Supertraits
   - Derive macros
   - Trait inheritance
   - Blanket implementations

### Exercises

- Implement a generic data structure (Vec-like container)
- Create a trait-based plugin system
- Build a serialization framework with traits
- Implement a generic graph library

### Key Takeaways

- How traits enable polymorphism without runtime overhead
- The difference between static and dynamic dispatch
- When to use trait bounds vs. trait objects

---

## Module 05: Smart Pointers

**Directory**: `05-smart-pointers/`

### Core Concepts

1. **Box, Rc, and Arc**
   - `Box<T>` for heap allocation
   - `Rc<T>` for shared ownership (single-threaded)
   - `Arc<T>` for shared ownership (multi-threaded)
   - Weak references and breaking cycles

2. **Interior Mutability**
   - `RefCell<T>` for runtime borrow checking
   - `Cell<T>` for Copy types
   - `Mutex<T>` and `RwLock<T>` for thread-safe interior mutability
   - When to use interior mutability

3. **Custom Smart Pointers**
   - `Deref` and `DerefMut` traits
   - `Drop` trait for custom cleanup
   - Implementing RAII patterns
   - Pin and Unpin for self-referential structures

### Exercises

- Implement a reference-counted tree structure
- Build a graph with `Rc` and `Weak`
- Create a custom smart pointer with logging
- Implement a memory pool allocator

### Key Takeaways

- When to use each smart pointer type
- How to handle shared ownership without garbage collection
- The trade-offs of interior mutability

---

## Module 06: Concurrency

**Directory**: `06-concurrency/`

### Core Concepts

1. **Threading**
   - Creating and joining threads
   - Thread safety with `Send` and `Sync`
   - Shared state with `Arc<Mutex<T>>`
   - Thread pools and scoped threads

2. **Message Passing**
   - Channels: `mpsc`, `crossbeam_channel`
   - Select operations
   - Bounded vs. unbounded channels
   - Actor pattern in Rust

3. **Async/Await**
   - Futures and async functions
   - Tokio runtime
   - async traits and Send bounds
   - Async vs. threaded concurrency
   - Streams and async iterators

### Exercises

- Build a multi-threaded web crawler
- Implement a producer-consumer pattern with channels
- Create an async HTTP client
- Build a work-stealing task scheduler

### Key Takeaways

- How Rust prevents data races at compile time
- When to use threads vs. async
- The cost and benefits of async runtimes

---

## Module 07: Iterators and Closures

**Directory**: `07-iterators-closures/`

### Core Concepts

1. **Iterator Trait**
   - `Iterator`, `IntoIterator`, `FromIterator`
   - Iterator adaptors (`map`, `filter`, `fold`, etc.)
   - Lazy evaluation
   - Iterator performance characteristics

2. **Closures**
   - Closure syntax and type inference
   - Capture modes: `Fn`, `FnMut`, `FnOnce`
   - Move closures
   - Closure as function parameters

3. **Advanced Iterator Patterns**
   - Custom iterators
   - Double-ended iterators
   - `Iterator::collect()` and type-driven collection
   - Parallel iterators with Rayon

### Exercises

- Implement a custom iterator for a data structure
- Build a lazy computation pipeline
- Create iterator adaptors (zip, enumerate, etc.)
- Implement parallel iteration with Rayon

### Key Takeaways

- How iterators achieve zero-cost abstraction
- When to use closures vs. function pointers
- The power of lazy evaluation

---

## Module 08: Macros

**Directory**: `08-macros/`

### Core Concepts

1. **Declarative Macros**
   - `macro_rules!` syntax
   - Pattern matching in macros
   - Repetition and metavariables
   - Hygiene and scoping

2. **Procedural Macros**
   - Derive macros
   - Attribute macros
   - Function-like macros
   - TokenStream manipulation

3. **Macro Patterns**
   - Domain-specific languages (DSLs)
   - Code generation
   - Builder patterns with macros
   - Compile-time validation

### Exercises

- Implement a `vec!`-like macro
- Create a custom derive macro
- Build a simple DSL with macros
- Implement a compile-time HTML template system

### Key Takeaways

- When to use macros vs. functions
- How macros enable zero-cost abstractions
- The limits and capabilities of the macro system

---

## Module 09: Unsafe Rust and FFI

**Directory**: `09-unsafe-ffi/`

### Core Concepts

1. **Unsafe Rust**
   - Unsafe superpowers (raw pointers, calling unsafe functions, etc.)
   - Writing safe abstractions over unsafe code
   - Undefined behavior and how to avoid it
   - Aliasing rules and `UnsafeCell`

2. **Foreign Function Interface (FFI)**
   - Calling C from Rust
   - Calling Rust from C
   - `#[repr(C)]` and ABI compatibility
   - Working with C strings and arrays

3. **Low-Level Programming**
   - Raw pointer manipulation
   - Manual memory management
   - Inline assembly
   - Implementing low-level primitives

### Exercises

- Wrap a C library with safe Rust API
- Implement a lock-free data structure
- Create a custom allocator
- Build bindings to a native library

### Key Takeaways

- When `unsafe` is necessary and justified
- How to maintain safety invariants
- The contract between safe and unsafe code

---

## Module 10: Advanced Traits

**Directory**: `10-advanced-traits/`

### Core Concepts

1. **Associated Types**
   - Associated types vs. generic parameters
   - Associated type bounds
   - Generic associated types (GATs)

2. **Trait Objects**
   - Dynamic dispatch with `dyn Trait`
   - Object safety rules
   - Vtables and performance implications
   - Downcasting and type erasure

3. **Advanced Trait Patterns**
   - Extension traits
   - Type-level programming
   - Phantom types
   - Conditional trait implementations

### Exercises

- Implement a plugin system with trait objects
- Create a type-level state machine
- Build a generic collection library
- Implement the Iterator trait family

### Key Takeaways

- When to use associated types vs. generics
- The cost of dynamic dispatch
- Advanced type system techniques

---

## Module 11: Zero-Cost Abstractions

**Directory**: `11-zero-cost-abstractions/`

### Core Concepts

1. **Performance Optimization**
   - Inlining and monomorphization
   - Copy vs. Clone performance
   - String types and allocation strategies
   - Arena allocation

2. **Compile-Time Computation**
   - Const functions and const generics
   - Compile-time evaluation
   - Type-level computation
   - SIMD and vectorization

3. **Memory Layout**
   - `repr` attributes
   - Structure padding and alignment
   - Cache-friendly data structures
   - Memory order and cache coherence

### Exercises

- Benchmark different abstraction approaches
- Optimize a data structure for cache performance
- Implement SIMD operations
- Build a zero-allocation parser

### Key Takeaways

- How Rust achieves zero-cost abstractions
- When abstractions do have cost
- Measuring and optimizing performance

---

## Module 12: Real-World Projects

**Directory**: `12-real-world-projects/`

### Integration Projects

1. **CLI Tool**
   - Argument parsing with `clap`
   - Error handling and user feedback
   - File I/O and streaming
   - Cross-platform considerations

2. **Web API**
   - Async web framework (Axum/Actix)
   - Database integration (sqlx, diesel)
   - Authentication and middleware
   - Error handling in web context

3. **Systems Programming**
   - Building a custom allocator
   - Implementing a container runtime
   - Network protocol implementation
   - Performance-critical service

4. **Library Design**
   - Public API design
   - Documentation and examples
   - Testing strategies
   - Publishing to crates.io

### Key Takeaways

- Applying all concepts in real applications
- Idiomatic Rust patterns
- Production-ready code practices

---

## Recommended Learning Order

1. Start with Module 01 (Ownership) - fundamental to everything else
2. Progress through Modules 02-04 - core language features
3. Study Module 05 (Smart Pointers) before Module 06 (Concurrency)
4. Modules 07-08 can be studied in parallel with others
5. Module 09 (Unsafe) should come after solid understanding of safety
6. Module 10 requires strong grasp of Module 04
7. Module 11 ties together performance concepts from all modules
8. Module 12 should be done last as integration practice

## Time Estimates

- **Beginner to Intermediate**: Modules 01-04 (4-6 weeks)
- **Intermediate**: Modules 05-08 (4-6 weeks)
- **Advanced**: Modules 09-11 (3-4 weeks)
- **Integration**: Module 12 (2-3 weeks)

**Total**: 3-4 months with consistent daily practice

## Additional Practice

- Solve Rustlings exercises alongside this curriculum
- Contribute to open-source Rust projects
- Participate in Advent of Code using Rust
- Read production Rust codebases (Tokio, Serde, etc.)
- Join Rust community forums and discussions

## Assessment

After each module, you should be able to:
- Explain the concepts to someone else
- Write code using the patterns without looking them up
- Debug common errors related to the module
- Recognize when to use each pattern in real code
