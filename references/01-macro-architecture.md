# Macro-Architecture: Deep Modules, Seams & Entropy Defense

This reference provides foundational architectural principles for designing, structuring, and refactoring modular codebases. It is grounded in John Ousterhout's *A Philosophy of Software Design* and Michael Feathers' *Working Effectively with Legacy Code*, adapted for high-velocity and AI-assisted development.

---

## 1. Core Architectural Vocabulary

Use these exact terms to prevent architectural ambiguity:

*   **Module**: Any coherent unit with an interface and an implementation. Deliberately scale-agnostic: a function, class, package, subsystem, or tier-spanning slice. *(Avoid vague terms: unit, component, service).*
*   **Interface**: Everything a caller must know to use the module correctly: type signatures, invariants, ordering constraints, error modes, configuration, and operational characteristics.
*   **Implementation**: The internal body of code behind the interface that callers never directly touch.
*   **Depth (Leverage)**: The amount of capability and behavior a caller receives per unit of interface complexity they must learn. A module is **deep** when substantial capability sits behind a minimal surface; **shallow** when its interface is nearly as complex as its internal logic.
*   **Seam** *(Michael Feathers)*: A place where you can alter behavior without editing code in that place; the exact location where a module's interface lives.
*   **Adapter**: A concrete realization that satisfies an interface at a seam (e.g., Postgres implementation vs. in-memory test fake).
*   **Leverage**: High capability delivered across $N$ caller sites from a single well-abstracted module.
*   **Locality**: The concentration of change, domain logic, bug fixes, and tests in one place rather than leaking across caller sites.

---

## 2. Deep vs. Shallow Modules

```
┌───────────────────────────────────────┐
│           Deep Module                 │
│  ┌─────────────────────────────────┐  │
│  │   Small, Intuitive Interface    │  │  ← Few methods, simple params, clear types
│  └─────────────────────────────────┘  │
│  │                                 │  │
│  │    Rich, Self-Contained Logic   │  │  ← Hides internal invariants, caching, edge cases
│  │                                 │  │
│  └─────────────────────────────────┘  │
└───────────────────────────────────────┘

┌───────────────────────────────────────┐
│          Shallow Module               │
│  ┌─────────────────────────────────┐  │
│  │   Wide, Bloated Interface       │  │  ← Many exposed methods, flags, leaky config
│  ├─────────────────────────────────┤  │
│  │   Thin / Passthrough Logic      │  │  ← Merely forwards or barely transforms data
│  └─────────────────────────────────┘  │
└───────────────────────────────────────┘
```

### Deepening Heuristics
When reviewing or refactoring an interface, ask:
1. **Can I reduce the surface area?** Fewer public methods, fewer parameters, fewer exposed internal states.
2. **Can internal decisions be encapsulated?** Do callers have to specify flags or configuration that the module could deduce itself?
3. **Does this module hide complexity or just relocate it?** If callers must coordinate 4 calls to accomplish 1 task, the module is too shallow.

---

## 3. Structural Laws & Heuristics

### A. The Deletion Test
> *Imagine completely deleting the module.*
- If complexity simply vanishes from the codebase, the module was an unnecessary passthrough layer (a shallow wrapper).
- If complexity now reappears duplicated across $N$ caller sites, the module was genuinely earning its keep.

### B. The Interface is the Test Surface
Callers and automated tests must cross the exact same seam.
- If unit tests need private access, reflection, or internal monkey-patching to test behavior, the interface is improperly shaped.
- Design public interfaces that make boundary testing natural and hermetic.

### C. The Two-Adapter Rule (YAGNI on Seams)
- **1 implementation/adapter**: A hypothetical seam. Do NOT introduce an abstract interface, factory, or plugin layer if only one concrete class ever exists.
- **2+ implementations/adapters** (e.g., Production API + In-Memory Test Fake, or Stripe + PayPal): A real seam. Formulate an explicit interface.

### D. Dependency Ingestion: Accept, Don't Instantiate
Modules should accept dependencies at the seam rather than constructing them internally:
```typescript
// ✅ TESTABLE & DECOUPLED: Accepts dependency at seam
class OrderService {
  constructor(private readonly paymentGateway: PaymentGateway) {}
}

// ❌ HARD TO TEST & RIGID: Hardcodes concrete dependency
class OrderService {
  private paymentGateway = new StripePaymentGateway();
}
```

---

## 4. Preventing AI Software Entropy

When AI agents add features iteratively, they tend to accumulate "entropy": shallow helper functions, repetitive glue code, and leaky boundaries.

### Defending Against Entropy:
1. **Consolidate Shallow Helpers**: If 5 separate files each have their own 10-line date formatter or HTTP retry loop, pull them into a single deep utility module.
2. **Resist Premature Abstraction**: Do not create generic base classes or meta-programming wrappers for single-use logic.
3. **Enforce Cohesion over Splitting**: Splitting a 60-line function into 6 ten-line functions across 3 files often hurts readability. Only extract when the extracted unit has an independent, reusable identity.
