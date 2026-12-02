# Clean Code & Architecture Master Reference

This master reference expands on the mandatory rules defined in [SKILL.md](SKILL.md). It integrates tactical clean code practices, macro-architecture patterns, the Martin Fowler refactoring catalog, and enterprise quality governance.

---

## 📚 Deep Reference Guides

For in-depth explanations, catalogs, and operational playbooks, consult the specialized documents in the `references/` directory:

1. **[01-macro-architecture.md](references/01-macro-architecture.md)**
   *   Deep Modules vs. Shallow Modules (John Ousterhout)
   *   Seams and Adapters (Michael Feathers)
   *   Leverage, Locality, and the Deletion Test
   *   The Two-Adapter Rule (YAGNI on Seams)
   *   Preventing AI Software Entropy in Fast-Paced Codebases

2. **[02-code-smells-refactoring.md](references/02-code-smells-refactoring.md)**
   *   The 23 Code Smells Taxonomy (Bloaters, OO Abusers, Change Preventers, Dispensables, Couplers)
   *   The 66 Refactoring Techniques organized by category (Composing Methods, Moving Features, Organizing Data, Simplifying Conditionals, Simplifying Calls, Generalization)
   *   The 22 Gang of Four (GoF) Design Patterns and selection heuristics

3. **[03-enterprise-rules-security.md](references/03-enterprise-rules-security.md)**
   *   The Stable `CC-*` Rule System (`CC-NAM`, `CC-CMT`, `CC-FNC`, `CC-ARC`, `CC-ERR`, `CC-SEC`, `CC-TST`)
   *   Security-by-Design Baseline (OWASP Top 10, NIST SSDF, Boundary Validation)
   *   Indirect Prompt Injection Defense (treating code as passive untrusted data)
   *   Normative Review Language (RFC 2119 / RFC 8174) and Waiver Protocols

4. **[04-principles-naming-comments.md](references/04-principles-naming-comments.md)**
   *   Complete SOLID (SRP, OCP, LSP, ISP, DIP), DRY vs. Rule of Three, DbC vs. Defensive Programming, Law of Demeter, CCP
   *   6 Bad Naming Anti-Patterns, 6 Good Naming Practices & Multi-Language Letter Case Matrix
   *   Comment Taxonomy (10 Bad vs. 5 Good Comment Categories)

---

## 🛠️ Tactical Clean Code Guidelines

Examples below illustrate language-agnostic clean code principles. Adapt syntax to your project's idiom (`isActive` in TypeScript/Java, `is_active` in Python, `active?` in Ruby).

### 1. Naming Guidance (`CC-NAM`)
*For the 6 bad-naming anti-patterns, 6 good-naming practices, and multi-language letter-case matrix, see [references/04-principles-naming-comments.md](references/04-principles-naming-comments.md).*
- **Reveal Intent**: Names must answer what this is, why it exists, and how it is used.
- **Specific over Generic**: Ban default filler words: `data`, `info`, `thing`, `stuff`, `process`, `manager`, `helper`, `util`, `temp`, `value`, `obj`. Use domain terminology consistently.
- **Action Verbs for Functions**: Describe the exact action:
  *   ✅ `calculate_invoice_total`, `load_workspace_settings`, `enqueue_retry`
  *   ❌ `do_invoice`, `handle_settings`, `process_retry`

### 2. Methods and Parameters (`CC-FNC`)
- **Single Level of Abstraction**: A method should do one thing and remain at one level of conceptual abstraction. If it mixes high-level orchestration, low-level string slicing, and network retries, extract helper methods.
- **Parameter Economy**:
  *   Prefer 0, 1, or 2 parameters.
  *   3 parameters trigger close scrutiny.
  *   $\ge 4$ parameters indicates a missing domain concept; bundle into a Parameter Object.
- **No Boolean Behavior Selectors**:
  *   ✅ `render_public_profile(user)` and `render_private_profile(user)`
  *   ❌ `render_profile(user, include_private_data)`

### 3. Conditionals & Error Handling (`CC-ERR`)
- **Guard Clauses First**: Eliminate deep nested pyramids:
  ```typescript
  // ✅ Guard Clause (Clean & Shallow)
  function publishArticle(article, user) {
    if (!user.canPublish) return UnauthorizedError();
    if (!article.isDraft) return InvalidStateError();
    return database.savePublished(article);
  }

  // ❌ Nested Pyramid (Avoid)
  function publishArticle(article, user) {
    if (user.canPublish) {
      if (article.isDraft) {
        return database.savePublished(article);
      } else {
        return InvalidStateError();
      }
    } else {
      return UnauthorizedError();
    }
  }
  ```
- **Fail Fast & Explicit Context**: Validate assumptions early. Attach diagnostic context to errors (entity ID, attempted operation, reason).

### 4. Comments & Code Self-Documentation (`CC-CMT`)
*For the full 10 Bad Comments vs. 5 Good Comments taxonomy, see [references/04-principles-naming-comments.md](references/04-principles-naming-comments.md).*
- **Comments are not deodorants**: Do not use comments to compensate for bad naming or messy code. Refactor the code first.
- **Valid Comments**:
  *   Legal notices and license headers.
  *   Non-obvious operational tradeoffs or external protocol quirks.
  *   Intent that cannot be expressed purely in code.
  *   Specific, actionable TODOs with issue tickets.

### 5. Objects vs. Data Structures
- **Data Structures**: Expose transparent fields with little to no domain behavior (DTOs, records, API payloads).
- **Domain Objects**: Expose rich domain behaviors, enforce invariants, and hide internal representation.
- *Never conflate the two*: Don't sprinkle business rules across anemic transport records.

### 6. Test-Driven Development (`CC-TST`)
- **TDD Cycle**: RED (failing test) $\rightarrow$ GREEN (minimal working code) $\rightarrow$ REFACTOR (clean up while protected).
- **Focus**: Test behaviors and invariants across public seams, not private implementation details.

---

## ⚖️ Decision Heuristic: Judgment Over Dogma

When facing tradeoffs:
1. Prefer the design that is easiest for the next engineer to understand.
2. Keep responsibilities separated without creating speculative single-use abstractions.
3. Treat clean code as an integral delivery requirement, not an optional polish pass.
