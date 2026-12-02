# Refactoring Catalog: Code Smells, Techniques & GoF Patterns

This reference provides a systematic catalog of **23 Code Smells**, **66 Refactoring Techniques**, and **22 Gang of Four Design Patterns** (derived from Martin Fowler, Joshua Kerievsky, and Refactoring Guru) for diagnosing and resolving structural defects in code.

---

## 1. The 23 Code Smells Taxonomy

### Category A: Bloaters (Code, methods, and classes that have ballooned to giant proportions)
1. **Long Method**: A function that contains too many lines of code or handles multiple levels of abstraction. *Fix: Extract Method, Replace Temp with Query, Decompose Conditional.*
2. **Large Class**: A class attempting to do too many jobs, holding too many instance variables. *Fix: Extract Class, Extract Subclass, Extract Interface.*
3. **Primitive Obsession**: Using primitives instead of small domain objects (e.g. `String` for phone number, currency, or email). *Fix: Replace Data Value with Object, Introduce Parameter Object, Replace Type Code with Class/State/Strategy.*
4. **Long Parameter List**: More than 3-4 arguments in a method call. *Fix: Introduce Parameter Object, Preserve Whole Object, Replace Parameter with Method Call.*
5. **Data Clumps**: Groups of data that frequently appear together (e.g. `start_date`, `end_date` or `x`, `y`, `z`). *Fix: Extract Class, Introduce Parameter Object, Preserve Whole Object.*

### Category B: Object-Orientation Abusers (Incomplete or incorrect application of OO principles)
6. **Switch Statements / Type Cascades**: Complex `switch` or `if-else` chains switching on type codes. *Fix: Replace Conditional with Polymorphism, Replace Type Code with Subclasses/State/Strategy.*
7. **Temporary Field**: Instance variables that only hold values under certain edge circumstances. *Fix: Extract Class, Introduce Null Object.*
8. **Refused Bequest**: A subclass uses only a fraction of inherited methods and properties. *Fix: Replace Inheritance with Delegation, Push Down Method/Field.*
9. **Alternative Classes with Different Interfaces**: Two classes perform identical functions but differ in method names. *Fix: Rename Method, Move Method, Extract Superclass.*

### Category C: Change Preventers (Architectural friction: one change requires modifying many places)
10. **Divergent Change**: A single class is repeatedly altered in different ways for different reasons. *Fix: Extract Class.*
11. **Shotgun Surgery**: A single change forces minor modifications across a dozen disparate classes. *Fix: Move Method, Move Field, Inline Class.*
12. **Parallel Inheritance Hierarchies**: Adding a subclass in one tree forces adding a matching subclass in another tree. *Fix: Move Method, Move Field.*

### Category D: Dispensables (Pointless code that clutters and obscures the design)
13. **Comments**: Comments written as crutches to explain obscure, poorly named, or overly complex code. *Fix: Extract Variable, Extract Method, Rename Method.*
14. **Duplicate Code**: Identical or subtle variants of code in two or more places. *Fix: Extract Method, Pull Up Method, Form Template Method.*
15. **Lazy Class**: A class that does so little it doesn't justify its existence. *Fix: Inline Class, Collapse Hierarchy.*
16. **Data Class**: A class with only fields and getters/setters, lacking domain behaviors. *Fix: Move Method, Encapsulate Field, Encapsulate Collection.*
17. **Dead Code**: Unused variables, unreachable methods, unused parameters, or obsolete files. *Fix: Delete completely (trust Git).*
18. **Speculative Generality**: "Just in case" abstractions, interfaces with only one implementation, or unrequested hooks. *Fix: Collapse Hierarchy, Inline Class, Remove Parameter.*

### Category E: Couplers (Excessive coupling between classes or excessive delegation)
19. **Feature Envy**: A method accesses the data of another object more than its own. *Fix: Move Method, Extract Method.*
20. **Inappropriate Intimacy**: Classes know too much about each other's private fields or inner workings. *Fix: Move Method, Move Field, Change Bidirectional Association to Unidirectional, Hide Delegate.*
21. **Message Chains**: Long trains of calls like `$a->getB()->getC()->getD()->doSomething()`. *Fix: Hide Delegate, Extract Method, Move Method.*
22. **Middle Man**: A class whose sole purpose is delegating work to another object. *Fix: Remove Middle Man, Inline Method.*
23. **Incomplete Library Class**: Third-party library lacking a crucial method. *Fix: Introduce Foreign Method, Introduce Local Extension.*

### Supplemental Smells (Structural & Complexity Indicators)
*   **High Cyclomatic Complexity**: Too many independent branch paths in one function. *Fix: Decompose Conditional, Replace Conditional with Polymorphism, Extract Method.*
*   **Magic Numbers / Strings**: Unexplained literal values embedded directly in logic. *Fix: Replace Magic Number with Symbolic Constant, Replace Type Code with Enum/Class.*
*   **Arrow Anti-Pattern**: Deeply nested `if`/`else` pyramids drifting rightward. *Fix: Replace Nested Conditional with Guard Clauses, Extract Method.*

---

## 2. The 66 Refactoring Techniques Index

### 1. Composing Methods
*   **Extract Method**: Turn a coherent code fragment into a dedicated named function.
*   **Inline Method**: Replace calls with the method body when the body is as clear as the name.
*   **Extract Variable**: Put the result of an expression into a well-named temporary variable.
*   **Inline Temp**: Eliminate a temporary variable that just stores the result of an expression.
*   **Replace Temp with Query**: Replace a local variable with a private getter/query method.
*   **Split Temporary Variable**: Split a temp variable that is assigned to more than once for different purposes.
*   **Remove Assignments to Parameters**: Never reassign parameter variables inside a function body.
*   **Replace Method with Method Object**: Turn a huge method into a dedicated class where locals become fields.
*   **Substitute Algorithm**: Replace a convoluted algorithm with a cleaner, simpler implementation.

### 2. Moving Features Between Objects
*   **Move Method / Move Field**: Relocate behavior/state to the class that uses it most.
*   **Extract Class / Inline Class**: Split responsibilities into a new class or merge a trivial class back.
*   **Hide Delegate**: Hide a relationship so clients don't traverse message chains.
*   **Remove Middle Man**: Let clients call the delegate directly if forwarding adds no value.
*   **Introduce Foreign Method / Local Extension**: Extend third-party library classes safely.

### 3. Organizing Data
*   **Self Encapsulate Field**: Access private fields via getters/setters inside the class.
*   **Replace Data Value with Object**: Turn a primitive value with domain rules into a Value Object.
*   **Change Value to Reference / Reference to Value**: Switch between identity vs. immutable value semantics.
*   **Replace Array with Object**: Convert arrays used as tuple-structs into strongly-typed objects.
*   **Duplicate Observed Data**: Decouple domain data from GUI presentation components.
*   **Change Unidirectional Association to Bidirectional (and vice versa)**.
*   **Encapsulate Field / Encapsulate Collection**: Return read-only views of collections.
*   **Replace Magic Number with Symbolic Constant**.
*   **Replace Type Code with Class / Subclasses / State / Strategy**.
*   **Replace Subclass with Fields**.

### 4. Simplifying Conditional Expressions
*   **Decompose Conditional**: Extract conditional parts (`if`, `then`, `else`) into separate methods.
*   **Consolidate Conditional Expression**: Combine multiple checks with identical results into one condition.
*   **Consolidate Duplicate Conditional Fragments**: Move identical code out of branches.
*   **Remove Control Flag**: Replace flags (`boolean done = false;`) with `break`, `continue`, or early `return`.
*   **Replace Nested Conditional with Guard Clauses**: Flatten pyramid code via early returns.
*   **Replace Conditional with Polymorphism**: Replace type checks with polymorphic method dispatches.
*   **Introduce Null Object**: Provide an object with default benign behavior instead of `null` checks.
*   **Introduce Assertion**: Make hidden assumptions explicit in code.

### 5. Simplifying Method Calls
*   **Rename Method**: Make method names clearly state what they do.
*   **Add / Remove Parameter**: Adjust parameters cleanly.
*   **Separate Query from Modifier**: A function should either return a value (query) or mutate state (command), never both.
*   **Parameterize Method**: Combine multiple methods with similar bodies using a single parameter.
*   **Replace Parameter with Explicit Methods**: Opposite of parameterize when a flag parameter dictates behavior.
*   **Preserve Whole Object**: Pass an entire domain object instead of extracting 4 of its fields.
*   **Replace Parameter with Method Call**: If a parameter can be computed by the receiver, don't force caller to pass it.
*   **Introduce Parameter Object**: Bundle related primitive parameters into a coherent object or record.
*   **Remove Setting Method**: Make fields immutable after construction.
*   **Hide Method**: Make methods private when external callers do not need them.
*   **Replace Constructor with Factory Method**.
*   **Replace Error Code with Exception / Result Type**.
*   **Replace Exception with Test**: Don't throw exceptions for predictable flow control.

### 6. Dealing with Generalization
*   **Pull Up Field / Method / Constructor Body**: Move common members up to superclass.
*   **Push Down Method / Field**: Move specialized members down to subclasses.
*   **Extract Subclass / Superclass / Interface**: Carve out shared contracts cleanly.
*   **Collapse Hierarchy**: Merge superclass and subclass when distinction is no longer meaningful.
*   **Form Template Method**: Define skeleton algorithm in superclass, defer steps to subclasses.
*   **Replace Inheritance with Delegation**: Compose rather than inherit when only behavior is needed.
*   **Replace Delegation with Inheritance**: When you find yourself writing forwarding methods for every call.

---

## 3. The 22 Gang of Four (GoF) Design Patterns

### Creational
1. **Factory Method**: Defer instantiation to subclasses.
2. **Abstract Factory**: Create families of related objects without specifying concrete classes.
3. **Builder**: Construct complex objects step-by-step with clean fluent methods.
4. **Prototype**: Clone existing objects without depending on their concrete classes.
5. **Singleton**: Ensure exactly one instance with global access point (use sparingly; prefer DI).

### Structural
6. **Adapter**: Convert an incompatible interface to match caller expectations at a seam.
7. **Bridge**: Decouple an abstraction from its implementation so both can vary independently.
8. **Composite**: Compose objects into tree structures to represent part-whole hierarchies.
9. **Decorator**: Attach new responsibilities dynamically without subclassing.
10. **Facade**: Provide a simplified high-level interface to a complex subsystem.
11. **Flyweight**: Share common state among multiple objects to conserve memory.
12. **Proxy**: Provide a surrogate or placeholder to control access, lazy load, or cache.

### Behavioral
13. **Chain of Responsibility**: Pass requests along a handler chain until one handles it.
14. **Command**: Encapsulate a request as an object, supporting undo, queuing, and logging.
15. **Iterator**: Traverse elements of a collection without exposing underlying representation.
16. **Mediator**: Restrict direct communications between components; force them to collaborate via a mediator.
17. **Memento**: Capture and externalize an object's internal state for later restoration (snapshots).
18. **Observer**: Define a subscription mechanism to notify multiple objects about events.
19. **State**: Allow an object to alter behavior when its internal state changes.
20. **Strategy**: Define a family of interchangeable algorithms and swap them at runtime.
21. **Template Method**: Define algorithm skeleton in a base class, allowing overrides of specific steps.
22. **Visitor**: Add operations to composite object structures without modifying their classes.

---

## 4. Behavior-Preserving Refactoring Guardrails

1. **Preserve Observable Behavior**: Refactoring changes internal structure without altering return values, business rules, or side effects. Verify with deterministic tests before and after each step.
2. **Prevent Silent Numeric & Boundary Bugs**: When refactoring math or conditionals, watch for integer-division truncation (`1 / 3 == 0` vs `1.0 / 3.0`), implicit narrowing casts (`int += double`), and boundary off-by-one inversions (`>=` vs `>`).
3. **Parameterize Values or Strategies, Never Type Strings**: When applying *Parameterize Method*, pass the varying data or strategy (`applyDiscount(price, rate)`). Never replace separate methods with a `String type` flag and an `if/else` or `switch` cascade.
4. **Watch for Chained *Hide Delegate* → *Middle Man***: Wrapping multi-hop calls across 3+ layers creates shallow passthrough *Middle Men*—and leaving old public getters/fields exposed defeats encapsulation. Hide internal structure cleanly or remove trivial forwarding layers.
5. **Distinguish *Data Class* Smell from Legitimate Data Structures**: DTOs, `record`/value objects, and Parameter Objects (created by *Introduce Parameter Object*) are valid data carriers. The *Data Class* smell targets mutable, exposed-field domain classes that force *Feature Envy* onto callers.
6. **Ensure Complete Initialization & Real Sync**: Extracted classes (`Extract Class`, `Replace Data Value with Object`) must initialize required state via constructors (avoid all-`null` mutable bags), and `Duplicate Observed Data` requires an actual Observer/Listener sync mechanism.
