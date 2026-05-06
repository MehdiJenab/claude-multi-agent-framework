# Naming Conventions

Best practices for naming in code, extracted from conference talks by Robert C. Martin (Uncle Bob), Kate Gregory, Klaus Iglberger, Jon Kalb, Arthur O'Dwyer, Bob Steagall, Dan Saks, and others.

---

## The Central Rule: Names Reveal Intent

A name should tell the reader **what something is for**, not how it is implemented. If a name requires a comment to explain it, the name is wrong.

- Replace a comment like "check if employee is eligible for full benefits" with a method called `isEligibleForFullBenefits()`.
- `partialSortCopy` is an implementor's name; a user searching for "top N" would never find it. Name things for what they are *for*.
- "We don't say 'elevated sleep surface using small underhead paddings and upper body warmth retainer' -- we say bed."

---

## Scope-Proportional Naming

Variable and function name length should scale with scope, but in opposite directions:

| Element | Small scope | Large scope |
|---------|------------|-------------|
| **Variables** | Short: `i`, `j` in a tight loop | Long: `elapsedTimeInDays` for instance/global |
| **Functions** | Long: private helpers get precise names | Short: public API gets concise names (`open`) |
| **Classes** | Long: deeply nested internal types | Short: widely used types get concise names |

---

## Consistency and Precision

- **One word, one concept.** Use the same word for the same concept everywhere. If certifications "expire" and coupons become "invalid," you can grep precisely.
- **Different words for different concepts.** If `Product`, `ProductData`, and `ProductInfo` coexist, the names fail to communicate any real distinction.
- **Natural pairs.** Use established pairs: `begin`/`end`, `open`/`close`, `create`/`destroy`, `source`/`destination`. If you see `begin`, you expect `end`, not `last`.
- **Avoid metaphors.** Use literal, precise words like `includeIf`/`excludeIf` instead of `filter` (ambiguous direction) or `whitelist`/`blacklist`.

---

## Grammar Rules

- **Functions are verbs.** `approve()`, `deny()`, `isEmpty()`, `canShip()`. Not `setStatus()` that secretly sends emails -- that should be `approve` and `deny`.
- **Classes are nouns.** If a class name ends in "-er" (manager, formatter), ask what it manages and fold that noun into the name or remove the suffix.
- **Do not repeat the class name in its members.** An `Employee` has a `name`, not an `employeeName`.
- **Use adjectives to distinguish.** `fullName` beats `name`, `annualSalary` beats `salary`, `remainingEmployees` is clearly plural while `currentEmployee` is clearly singular.

---

## Abbreviations and Noise Words

- **Spell things out.** Abbreviations like `retVal`, `ar`, `ti` are easy to create but hard to decode. Vowels are free; this is not Wheel of Fortune.
- **Avoid noise words.** `Data`, `Info`, and number series (`a1`, `a2`) add no meaning.
- **Template parameters:** Use meaningful names (`Elem`, `Alloc`) when there are multiple parameters, not just `T`, `U`, `T1`, `T2`.

---

## Naming as a Design Tool

- **If you cannot name something, it is the wrong abstraction.** Demanding a good name is a back-door way to demand better design.
- **When a function outgrows its name, rename it.** `setStatus` was fine when it only assigned a field; once it sends emails and updates databases, `approve` and `deny` are the true names.
- **Use temporary names, then follow through.** You may not know a thing's true name when you first write it -- use a placeholder, then rename once you understand. But you must actually rename it.
- **Invest time in naming upfront.** Poor names (e.g., `empty()` vs. `is_empty()`) cause confusion that compounds over the life of a codebase.

---

## C++ Specific Conventions

- **`enum class` over plain `enum`.** Scoped enums prevent accidental implicit conversions to `int` and allow reuse of short enumerator names across different enums.
- **Ownership in the type system.** Use `unique_ptr` for exclusive ownership, `shared_ptr` for shared ownership. The type name itself documents the ownership contract. "Raw pointers are like raw meat."
- **`nullptr` over `NULL` or `0`.** `NULL` is an integer constant that can cause overload resolution to pick an `int` overload. `nullptr` has a unique type.
- **Correct template terminology.** Say "class template" not "template class," "function template" not "template function." "Milk chocolate is an entirely different thing from chocolate milk."
- **East const.** Place `const` to the immediate right of the thing it modifies for consistent readability: `int const*` not `const int*`.
- **Always use `override`.** It documents intent and catches signature mismatches at compile time.
- **Type aliases for encapsulation.** Expose `iterator` / `const_iterator` rather than raw `T*` so the underlying type can change without breaking callers.
- **NVI naming pattern.** Public non-virtual function gets the user-facing name (`logMessage`); the private virtual gets a `do`-prefixed name (`doLogMessage`).
- **`const` by default.** Declare everything `const` that should not change; use `constexpr` for compile-time constants.

---

## Naming in Comments and Code Quality

- **Eliminate comments through naming.** Every comment is a failure to express intent in code. Extract a well-named function instead.
- **TODO comments must be resolved before check-in.** "The word 'to do' means 'don't do.'"
- **Never check in commented-out code.** It is always recoverable from source control.
- **Compassionate code.** Use descriptive names and clear architecture because someone else will read and maintain your code. Critique the code in reviews, not the person.

---

## Function Design Rules That Affect Naming

- **Functions should do one thing.** If you can extract another meaningful function from it, the original did more than one thing. Extract until you cannot extract anymore.
- **3-5 lines per function.** The body of an if-statement or a loop should be a single function call with a descriptive name.
- **Limit arguments to three or fewer.** If you need more, they are cohesive enough to be wrapped in an object.
- **Do not pass boolean arguments.** A boolean parameter signals the function does two things. Split it into two well-named functions.
- **Command-Query Separation.** Functions that return void change state (commands); functions that return a value should not change state (queries).

---

## Summary of Principles

1. **Names reveal intent, not implementation.** Name things for what they are *for*, not how they work.
2. **Scope-proportional naming.** Variable name length proportional to scope; function name length inversely proportional.
3. **One word, one concept.** Same word for the same concept; different words for different concepts.
4. **Functions are verbs, classes are nouns.**
5. **Spell things out.** No abbreviations unless universally understood.
6. **Naming is a design tool.** If you cannot name it concisely, the abstraction is wrong.
7. **Eliminate comments through naming.** If the code needs a comment, extract a well-named function.
8. **Rename when understanding deepens.** Names are not permanent; update them as the code evolves.
9. **Consistency across the codebase.** Use natural pairs, avoid metaphors, never mix synonyms for the same concept.
10. **Ownership in the type system.** Use smart pointer types to make ownership self-documenting.
