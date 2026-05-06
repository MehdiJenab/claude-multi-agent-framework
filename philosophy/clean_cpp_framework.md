# Clean Code: C++ Best Practices and Guidelines Framework

## Purpose

This document synthesizes Clean Code principles applied to modern C++ (C++17/20/23). It serves as the shared quality standard for all agents in this workspace. The general Clean Code philosophy (naming, functions, SOLID, DRY, testing) applies fully to C++. This document focuses on what is **specific to C++**: resource management, type safety, memory model, build practices, and idioms that have no equivalent in managed languages.

---

## Part 1: Resource Management (The Core C++ Discipline)

### RAII (Resource Acquisition Is Initialization)

Every resource — memory, file handles, locks, sockets, GPU buffers — must be owned by an object whose destructor releases it. This is the single most important C++ idiom.

**Rules:**
- Never use raw `new`/`delete` in application code. Use `std::make_unique`, `std::make_shared`, or stack allocation.
- Never use `malloc`/`free` unless interfacing with C libraries, and wrap immediately in a RAII type.
- Prefer stack allocation over heap allocation. If the object's lifetime matches the scope, put it on the stack.
- If a class acquires a resource, it must define or delete: destructor, copy constructor, copy assignment, move constructor, move assignment (Rule of Five). If it acquires no resources, define none of them (Rule of Zero).

**The Rule of Zero is the default.** Most classes should not manage resources directly. Compose from types that already handle their own cleanup (`std::string`, `std::vector`, `std::unique_ptr`). Only resource-boundary classes (smart pointers, RAII wrappers, containers) need custom special members.

### Smart Pointers

| Type | Ownership | Use When |
|------|-----------|----------|
| `std::unique_ptr<T>` | Exclusive | Default for heap objects. Transfer with `std::move`. |
| `std::shared_ptr<T>` | Shared | Only when multiple owners genuinely need the object. Avoid by default — shared ownership is a design smell. |
| `std::weak_ptr<T>` | Observing | Breaking cycles in `shared_ptr` graphs. Cache patterns. |
| Raw pointer `T*` | Non-owning | Observing or borrowing. Never delete through a raw pointer. |
| Reference `T&` | Non-owning | When null is not a valid state. Prefer over raw pointers for non-owning access. |

**`std::unique_ptr` is the default.** Reach for `std::shared_ptr` only when you can articulate why shared ownership is necessary.

---

## Part 2: Const Correctness

Const correctness is not optional in quality C++. It is a compile-time contract that prevents bugs and communicates intent.

**Rules:**
- Mark every variable `const` unless it must be mutated.
- Mark every member function `const` unless it modifies the object's observable state.
- Pass by `const&` for read-only access to objects larger than a pointer.
- Return by value (compiler applies RVO/NRVO). Return by `const&` only for member access where the returned object outlives the call.
- Use `constexpr` for values computable at compile time.
- Use `consteval` (C++20) for functions that must be evaluated at compile time.

**Read declarations right-to-left:** `const int*` is a pointer to a const int. `int* const` is a const pointer to an int. `const int* const` is a const pointer to a const int.

---

## Part 3: Move Semantics and Value Categories

Move semantics eliminate unnecessary copies. Understanding them is essential for writing efficient modern C++.

**Rules:**
- Return local objects by value. The compiler applies Named Return Value Optimization (NRVO). Do not `std::move` a return value — it prevents NRVO.
- Pass sink parameters by value and `std::move` into place: `void set_name(std::string name) { name_ = std::move(name); }`
- Use `std::move` to transfer ownership. After a move, the source object is in a valid but unspecified state — do not read from it.
- Implement move constructors and move assignment as `noexcept` whenever possible. Standard containers optimize based on `noexcept` move.
- Prefer pass-by-value-then-move over overloading for both `const&` and `&&`.

---

## Part 4: Type Safety

C++ offers strong type safety when used deliberately. Weak typing (implicit conversions, void pointers, C-style casts) is a source of bugs.

**Rules:**
- Use `enum class` over `enum`. Scoped enums prevent implicit conversion to integers.
- Use `std::variant` over union. Type-safe discriminated union with visitor pattern.
- Use `std::optional<T>` over sentinel values or raw pointers for "maybe a value."
- Use `std::string_view` for read-only string parameters (avoids allocation, works with both `std::string` and `const char*`).
- Use `std::span<T>` (C++20) for non-owning array views. Replaces `(T* ptr, size_t len)` pairs.
- Never use C-style casts. Use `static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast` — each communicates different intent and has different safety properties.
- Use `explicit` on single-argument constructors and conversion operators to prevent implicit conversions.
- Use strong types (wrapper classes) for quantities that should not be interchangeable: `Meters`, `Seconds`, `Kelvin` rather than `double, double, double`.

---

## Part 5: Error Handling

**Rules:**
- Use exceptions for errors that the immediate caller cannot reasonably handle. Use return values (`std::optional`, `std::expected` in C++23, error codes) for expected failure modes.
- Never throw in destructors. Destructors are implicitly `noexcept`.
- Prefer `std::expected<T, E>` (C++23) or a Result type for functions that can fail in expected ways.
- Catch exceptions by `const&`: `catch (const std::exception& e)`.
- Do not use exceptions for control flow.
- Provide context in exception messages: what operation failed, what input caused it, what was expected.
- Consider `noexcept` on functions that cannot throw — it enables compiler optimizations and is required for efficient container operations.

---

## Part 6: Modern C++ Idioms

### Structured Bindings (C++17)
```cpp
auto [key, value] = *map.begin();
auto [iter, inserted] = map.emplace("key", 42);
```

### `if` with Initializer (C++17)
```cpp
if (auto it = map.find("key"); it != map.end()) {
    // use it
}
```

### `std::ranges` and Views (C++20)
Prefer ranges over raw iterator pairs. Compose operations with `|` pipe syntax.

### Concepts (C++20)
Use concepts to constrain templates. They replace SFINAE and `static_assert` for template parameter validation with clear compiler diagnostics.

```cpp
template<std::integral T>
T gcd(T a, T b);
```

### `auto` Usage
- Use `auto` when the type is obvious from the right-hand side: `auto ptr = std::make_unique<Widget>();`
- Use explicit types when `auto` would obscure intent: `double ratio = count / total;` not `auto ratio = count / total;` (integer division bug).
- Always use `auto` for iterator types and lambda captures.

---

## Part 7: Templates and Generic Programming

**Rules:**
- Use concepts (C++20) to constrain template parameters. Unconstrained templates produce incomprehensible error messages.
- Prefer `constexpr if` over SFINAE for compile-time branching.
- Keep template definitions in headers. Explicit instantiation in source files only when compilation time is a bottleneck.
- Use `static_assert` for compile-time invariants that concepts don't cover.
- Avoid deep template metaprogramming unless the abstraction genuinely pays for its complexity. Three lines of duplicated code is better than a 50-line template that saves the duplication.

---

## Part 8: Concurrency

**Rules:**
- Use `std::jthread` (C++20) over `std::thread` — it joins automatically on destruction (RAII for threads).
- Protect shared state with `std::mutex` and `std::lock_guard` or `std::scoped_lock`.
- Prefer `std::scoped_lock` over `std::lock_guard` — it handles multiple mutexes without deadlock.
- Use `std::atomic<T>` for lock-free shared state when appropriate.
- Prefer task-based concurrency (`std::async`, thread pools) over manual thread management.
- Mark shared data as `const` wherever possible — const data needs no synchronization.
- Never access shared mutable state without synchronization. Data races are undefined behavior.

---

## Part 9: Memory and Performance

**Rules:**
- Prefer value semantics over pointer semantics. Objects on the stack are cache-friendly and require no allocation.
- Use `reserve()` on vectors when the size is known or estimable. Repeated push_back without reserve causes repeated reallocations.
- Use `emplace_back` over `push_back` when constructing in-place avoids a copy/move.
- Avoid premature optimization. Profile first (`perf`, `valgrind`, `Tracy`, `Intel VTune`), then optimize hot paths.
- Understand cache locality: `std::vector<T>` is almost always faster than `std::list<T>` due to contiguous memory.
- Use `[[nodiscard]]` on functions whose return value should not be ignored (error codes, allocated resources).
- Use `[[likely]]` and `[[unlikely]]` (C++20) for branch prediction hints in performance-critical paths.

---

## Part 10: Build and Project Structure

**Rules:**
- Use CMake as the build system. Use modern CMake (target-based) — `target_link_libraries`, `target_include_directories`, not global `include_directories` or `link_libraries`.
- Separate public headers from implementation: `include/project/` for public API, `src/` for implementation.
- One class per header/source pair (with exceptions for tightly coupled small types).
- Use `#pragma once` or traditional include guards. Be consistent within a project.
- Enable warnings: `-Wall -Wextra -Wpedantic -Werror` (GCC/Clang). `/W4 /WX` (MSVC).
- Use sanitizers during development: `-fsanitize=address,undefined` (ASan, UBSan). They catch memory errors and undefined behavior at runtime.
- Use `clang-tidy` for static analysis and `clang-format` for formatting. Configure once, enforce in CI.

### Project Layout
```
project/
+-- CMakeLists.txt
+-- include/project/       <- public headers
+-- src/                   <- implementation
+-- tests/                 <- test files
+-- benchmarks/            <- performance benchmarks (optional)
+-- third_party/           <- vendored dependencies (optional)
```

---

## Part 11: Testing

**Rules:**
- Use Google Test (`gtest`) or Catch2 for unit testing. Use Google Benchmark for micro-benchmarks.
- Test public interfaces, not implementation details. If a test breaks when you refactor internals without changing behavior, the test is too tightly coupled.
- Use `ASSERT_*` for fatal failures (test cannot continue), `EXPECT_*` for non-fatal (continue collecting failures).
- Test edge cases: empty containers, zero values, maximum values, null pointers (if the API accepts them), moved-from objects.
- Test exception safety: does the object remain in a valid state after an exception?
- Test RAII: does the resource get released in all paths (normal, exception, early return)?
- Use AddressSanitizer and UndefinedBehaviorSanitizer in CI test builds.

---

## Part 12: Code Smells Specific to C++

- **Raw `new`/`delete` in application code** — wrap in a smart pointer or RAII type.
- **`using namespace std;` in headers** — pollutes every includer's namespace. Never in headers; acceptable in narrow scopes in source files.
- **C-style casts** — use named casts. Each communicates intent.
- **`const_cast` to remove const** — almost always a design error. If you need to mutate, the interface should not have been const.
- **`reinterpret_cast` without a clear justification** — type punning is usually undefined behavior. Use `std::bit_cast` (C++20) for type-safe reinterpretation.
- **Macro-heavy code** — prefer `constexpr`, `inline`, `template`, and `enum class` over `#define`.
- **Implicit conversions** — missing `explicit` on constructors and conversion operators.
- **God headers** — one header that includes everything. Increases compile time and coupling.
- **Returning raw pointers for ownership transfer** — return `std::unique_ptr` instead.
- **`std::shared_ptr` everywhere** — shared ownership should be rare and deliberate.
- **Catching by value** — catch exceptions by `const&` to avoid slicing.
- **Empty catch blocks** — swallowing exceptions silently hides bugs.

---

## Part 13: Naming Conventions for C++

Follow the project's established convention. If starting fresh, a common modern C++ convention:

- **Types:** `PascalCase` — `Matrix`, `ConfigParser`, `HttpClient`
- **Functions/methods:** `snake_case` — `parse_config()`, `get_value()`
- **Variables:** `snake_case` — `iteration_count`, `max_energy`
- **Constants:** `kPascalCase` or `UPPER_SNAKE_CASE` — `kDefaultTimeout` or `DEFAULT_TIMEOUT`
- **Member variables:** trailing underscore — `name_`, `buffer_size_`
- **Namespaces:** `snake_case` — `quantum::chemistry`
- **Template parameters:** `PascalCase` — `template<typename ValueType>`
- **Macros (if unavoidable):** `UPPER_SNAKE_CASE` with project prefix — `PROJECT_DEBUG_LOG`
- **Enum values:** `PascalCase` — `enum class Color { Red, Green, Blue };`
- **File names:** `snake_case.h`, `snake_case.cpp`

---

## Part 14: Critical Notes and Limitations

- **Performance vs. readability trade-off:** In HPC and systems programming, some clean code abstractions have measurable overhead. Profile before deciding. Virtual dispatch, heap allocation, and exception handling have costs that matter in hot loops. Use `constexpr`, templates, and value types to maintain abstraction without runtime cost.
- **Header-only vs. compiled libraries:** Header-only is convenient but increases compile time. For large projects, prefer compiled libraries with minimal public headers.
- **ABI stability:** Changing class layouts, virtual function tables, or exception types breaks ABI. Design public library interfaces with ABI stability in mind (pimpl idiom, C-compatible interfaces).
- **Undefined behavior:** C++ has more UB than any other mainstream language. Sanitizers, static analysis, and code review are essential defenses. Never invoke UB intentionally, even if "it works on my compiler."

---

## Part 15: References

### Books
1. Stroustrup, B. — *The C++ Programming Language* (4th ed., 2013)
2. Meyers, S. — *Effective Modern C++* (2014)
3. Sutter, H. & Alexandrescu, A. — *C++ Coding Standards: 101 Rules, Guidelines, and Best Practices* (2004)
4. Martin, R.C. — *Clean Code: A Handbook of Agile Software Craftsmanship* (2008)
5. Williams, A. — *C++ Concurrency in Action* (2nd ed., 2019)

### Online Resources
6. C++ Core Guidelines — https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines
7. cppreference.com — https://en.cppreference.com/
8. Compiler Explorer (Godbolt) — https://godbolt.org/
9. C++ Weekly (Jason Turner) — https://www.youtube.com/c/lefticus
