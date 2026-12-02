# Software Design Principles, Naming & Comment Standards

This reference provides canonical definitions for core OO/software design principles, naming & multi-language letter-case conventions, and comment hygiene—complementing the macro-architecture rules in [01-macro-architecture.md](01-macro-architecture.md) and the refactoring catalog in [02-code-smells-refactoring.md](02-code-smells-refactoring.md).

---

## 1. Core Software & OO Design Principles

### 1.1 SOLID Principles (Complete)
1. **Single Responsibility Principle (SRP)**: A module should have **one reason to change** (aligned to one cohesive actor or business capability)—not merely "do one tiny thing" at the cost of fragmenting cohesive logic into shallow wrappers.
2. **Open-Closed Principle (OCP)**: Modules should be open for extension (via composition, callbacks, strategies, or polymorphism at real seams) without modifying stable core callers.
3. **Liskov Substitution Principle (LSP — Behavioral Subtyping)**: Subtypes MUST be substitutable for their base types without altering correctness or breaking the base contract:
   *   Do NOT strengthen preconditions in subtypes.
   *   Do NOT weaken postconditions or violate base class invariants.
   *   *Classic Anti-Pattern*: `Square extends Rectangle` with mutable `setWidth()`/`setHeight()` breaks callers expecting independent width and height. Prefer immutable value types or separate abstractions sharing a read-only shape contract.
4. **Interface Segregation Principle (ISP)**: Keep interfaces small and role-specific so callers are never forced to depend on or stub out methods they do not use (prevents *Refused Bequest*).
5. **Dependency Inversion Principle (DIP)**: High-level policy and low-level details should depend on abstractions—applied selectively at **real seams** (Two-Adapter Rule, `CC-ARC-002`), not single-implementation boilerplate.

### 1.2 DRY vs. Rule of Three, KISS & YAGNI
*   **DRY (Don't Repeat Yourself)**: Every piece of **authoritative domain knowledge or business policy** must have a single, unambiguous representation. Repeating a business rule even twice violates DRY.
*   **Rule of Three**: A refactoring heuristic for **accidental syntactic similarity**—tolerate minor mechanical overlap up to twice before abstracting, so you do not couple unrelated concepts prematurely. *(Do not conflate DRY with Rule of Three.)*
*   **KISS (Keep It Simple, Stupid)**: Avoid accidental complexity, deep nesting, and clever tricks. Prefer straightforward control flow and explicit data transformations.
*   **YAGNI (You Aren't Gonna Need It)**: Do not build speculative hooks, future-proofing layers, or unused abstractions for hypothetical requirements. *(Deleting obsolete unused code is Dead Code removal, not YAGNI.)*

### 1.3 Design by Contract (DbC) vs. Defensive Programming
*   **Design by Contract** *(Bertrand Meyer)* defines explicit mutual obligations between caller (*client*) and callee (*supplier*):
    *   **Preconditions**: What the caller MUST guarantee before invoking the module.
    *   **Postconditions**: What the module guarantees upon return when preconditions hold.
    *   **Class Invariants**: State properties that remain true before and after every public method.
*   **Distinction from Defensive Programming**:
    *   Use **Defensive Programming / Boundary Validation** (`CC-SEC-001`, `CC-ERR-004`) at untrusted system boundaries (HTTP requests, CLI inputs, files, third-party payloads).
    *   Use **DbC** across trusted internal module seams so internal callers do not duplicate defensive checks everywhere.

### 1.4 Law of Demeter (LoD — Principle of Least Knowledge)
A method `f` on object `O` should only invoke methods on:
1. `O` itself (`this` / `self`).
2. Parameters passed into `f`.
3. Objects created or instantiated inside `f`.
4. Direct instance fields/components of `O`.
5. Standard static constants or pure utility functions (e.g., `Math.PI`, `Math.max(...)` — **NOT** an LoD violation).

*   **Nuance (Not a Dot-Count Rule)**: LoD is NOT a mechanical cap on chained dots (e.g. "max 2 dots"). Fluent builders, immutable value chains, and collection pipelines (`items.stream().filter(...).map(...).toList()`) are LoD-compliant because they return the same abstraction or pure data transforms. Navigating across internal object graphs to mutate or inspect foreign collaborators (`order.getCustomer().getWallet().deduct(amount)`) **is** a *Train Wreck / Message Chain* violation.

### 1.5 Common Closure Principle (CCP) & Composition over Inheritance
*   **Common Closure Principle (CCP)**: Package together classes that **change together for the same reason at the same time** (component-level SRP)—not merely classes that share a taxonomy word.
*   **Composition over Inheritance**: Prefer delegating to focused collaborator objects over deep inheritance trees, avoiding *Fragile Base Class* coupling and *Refused Bequest*.

---

## 2. Naming Taxonomy & Multi-Language Letter Case Matrix

### 2.1 Six Bad Naming Anti-Patterns to Reject
1. **Disinformation & Meaningless Names**: Names that lie about behavior or units (`counterFactorial` for a divisor count, `idOfMember` for a list index, `mp3URL` for a local `.wav` path) or generic noise (`MyClass`, `var1`, `theList`, `doMethod`).
2. **Encoding / Hungarian Notation**: Type prefixes (`d_base`, `strName`, `m_count`) and non-idiomatic interface prefixes (`IUserService` in Java, TypeScript, or Dart—per Uncle Bob, leave implementation details out of caller-facing names unless the language standard mandates it).
3. **Mental Mapping**: Single-letter or cryptic abbreviations (`a`, `b`, `h`, `nofenmy`, `playerscr`) outside narrow loop indices or canonical math variables (`x`, `y`, `i`).
4. **Cute Words & Jokes**: Slang or humor that obscures intent (`doarrr()`, `wosshhSpeedUp()`, `whack()`).
5. **Punning**: Using the same name for unrelated semantics across classes (e.g., `add()` meaning arithmetic sum in `MathOperation` and collection append in `Transaction`—prefer `append`/`register` when concepts differ).
6. **Gratuitous Context**: Adding redundant application/module prefixes to every symbol (e.g., `GSDAccountAddress` inside module `GSD`). *(Conversely, do not leave bare names ambiguous when domain context is missing—add meaningful context via enclosing class/namespace.)*

### 2.2 Six Good Naming Practices to Enforce
1. **Intention-Revealing**: Name states what it represents, why it exists, and what it returns/does (`isBankrupt()`, `calculateNetPromoterScore`).
2. **One Word per Concept**: Standardize verbs across modules (`fetch`/`get`/`retrieve`, `add`/`remove`—never mix `add/remove` in one manager with `insert/delete` in another for identical collection operations).
3. **Pronounceable**: Favor full readable words (`playerScore`, `generationTimestamp`) over stripped-vowel shorthand.
4. **Searchable**: Replace magic numbers with named symbolic constants (`LOWER_BOUND_PROMOTER_SCORE`, `MAX_RETRY_ATTEMPTS`).
5. **Problem Domain Names**: Borrow exact terminology from the business/domain experts (`Account`, `LedgerEntry`, `Waybill`) when modeling domain concepts.
6. **Solution Domain Names**: Use standard CS/pattern terminology (`AStarPathFinder`, `Base64Codec`, `OrderFactory`) when expressing technical mechanisms.

### 2.3 Multi-Language Letter Case Matrix

| Style | Format | Canonical Usage Across Languages |
| :--- | :--- | :--- |
| **`PascalCase`** | `UpperCamelCase` | Types, classes, interfaces, enums: Java, TS/JS, Dart, C#, Python, Go (exported). **Methods/Properties in C# / .NET** (`CalculateTotal`). |
| **`camelCase`** | `lowerCamelCase` | Variables, fields, parameters, functions/methods: **Java, TS/JS, Dart/Flutter**, Go (unexported). |
| **`snake_case`** *(pothole)* | `lower_snake_case` | Functions, variables, modules: **Python (PEP 8)**, **C++ StdLib / Rust**, **SQL table & column names** (`player_score`). *(NOT Java packages!)* |
| **`SCREAMING_SNAKE_CASE`** | `UPPER_SNAKE_CASE` | Compile-time/immutable constants (`public static final` in Java, `const` globals in TS/Python/C++). |
| **`flatlowercase`** | `alllowercase` | **Java package names** (`com.example.billing`), Go package names (`httputil`). |
| **`kebab-case`** | `lower-hyphen-case` | URL slugs, CSS classes, CLI flags, npm/Dart package & file names (`clean-code`, `user-profile.ts`). |
| **`Train-Case`** | `Title-Hyphen-Case` | HTTP headers (`Content-Type`, `X-Request-Id`). *(Distinct from `COBOL-CASE`!)* |
| **`COBOL-CASE`** *(Screaming Kebab)* | `UPPER-HYPHEN-CASE` | Legacy/COBOL identifiers or loud hyphenated constants (`LEARN-CLEAN-CODE`). |

*(Avoid `Alternating Case` and `StudlyCaps` outside test fixtures or mock text.)*

---

## 3. Comment Taxonomy (`CC-CMT-001`)

> **Core Rule** *(Clean Code Ch. 4)*: *"Don't comment bad code—rewrite it."* Always try to express intent through clear naming, extracted functions, and strong types before writing a comment.

### Bad Comments (Prohibited — Remove or Refactor)
1. **Mumbling**: Hasty, incomplete remarks that leave readers guessing (`// if error happened`, `// check later`).
2. **Redundant / Noise**: Restating what the code visibly declares (`/* The score of player */ private int score;`).
3. **Scary Noise**: Copy-pasted or stale docstrings/comments that contradict the actual code and actively mislead readers.
4. **Mandated Boilerplate**: Empty or tautological Javadoc/JSDoc generated solely to satisfy a rule (`@param email The email of user`).
5. **Journal Comments**: Changelog dates/entries at the top of files (use Git history).
6. **Attribution & Bylines**: `// Added by ...` or author tags inside code (use `git blame`).
7. **Position Markers**: Banners like `// ============== METHODS ==============`.
8. **Closing Brace Comments**: `} // end while`, `} // end if` (sign of an overly long function—extract instead).
9. **Commented-Out Code**: Dead blocks left behind "just in case" (delete—Git preserves history).
10. **Inobvious Connection**: Comments referencing terms, units, or side effects without clarifying how they map to the adjacent code.

### Good Comments (Permitted)
1. **Legal & License Headers**: Copyright and SPDX/license notices required by repository policy.
2. **Intent / Why**: Explaining non-obvious business rationale, protocol quirks, or why an alternative approach was rejected.
3. **Algorithmic Clarification**: Concise explanation of invariants, recurrence, or complexity of an inherently non-trivial algorithm (e.g., explaining boundary initialization and recurrence in DP/DTW—not single-word labels).
4. **Warning of Consequences**: Alerting callers to unavoidable external side effects or constraints (e.g., non-thread-safe legacy handle, destructive migration)—**never** as an excuse to keep a broken or trivially fixable $O(2^n)$ algorithm.
5. **Actionable TODOs**: Specific, bounded follow-up notes linked to an issue ID (`// TODO(ISSUE-123): Remove v1 fallback after 2026-Q4`).
