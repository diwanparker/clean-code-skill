# Clean Code & Architecture Skill (`clean-code`)

A unified, language-agnostic engineering standard and refactoring playbook for software engineers and coding agents.

This skill integrates:
* **Tactical Clean Code**: Naming & multi-language letter-case standards, comment hygiene, Single Level of Abstraction (SLA), guard clauses, parameter economy, and Test-Driven Development (TDD).
* **Design & Macro-Architecture**: Complete SOLID (SRP, OCP, LSP, ISP, DIP), DRY vs. Rule of Three, Design by Contract, Law of Demeter, and Deep Modules (John Ousterhout, Michael Feathers).
* **Refactoring Catalog**: 23 Code Smells + supplemental complexity indicators, 66 Refactoring Techniques, behavior-preserving refactoring guardrails, and 22 Gang of Four (GoF) Design Patterns.
* **Enterprise Quality & Security**: Stable `CC-*` Rule System, OWASP Top 10 security-by-design, RFC 2119 review governance, and boundary input sanitization.

---

## 📦 Installation

### Option 1: Via Skills CLI (`npx skills`)

If you use the open Agent Skills ecosystem:

```bash
# Add directly to your agent configuration
npx skills add diwanparker/clean-code-skill

# Or explicitly select the clean-code skill
npx skills add diwanparker/clean-code-skill --skill clean-code
```

### Option 2: Manual Installation

Clone this repository and copy the `skills/clean-code` directory into your environment's skills folder:

#### For Claude Code
```bash
git clone https://github.com/diwanparker/clean-code-skill.git
mkdir -p ~/.claude/skills
cp -r clean-code-skill/skills/clean-code ~/.claude/skills/clean-code
```

#### For Antigravity / Gemini CLI
```bash
git clone https://github.com/diwanparker/clean-code-skill.git
mkdir -p ~/.gemini/config/skills
cp -r clean-code-skill/skills/clean-code ~/.gemini/config/skills/clean-code
```

#### For Cursor / Windsurf / Codex
Copy `clean-code` into your workspace `.agents/skills/` or user home skills directory:
```bash
mkdir -p .agents/skills
cp -r clean-code-skill/skills/clean-code .agents/skills/clean-code
```

---

## 📂 Repository Structure

```
clean-code-skill/
├── .gitignore
├── LICENSE                                  # MIT License
├── README.md                                # Setup & installation guide
└── skills/
    └── clean-code/                          # Canonical Agent Skill directory
        ├── SKILL.md                         # Core operating contract & CC-* rule index
        ├── reference.md                     # Master reference portal & tactical examples
        └── references/
            ├── 01-macro-architecture.md         # Deep modules, seams, adapters & anti-entropy
            ├── 02-code-smells-refactoring.md    # 23 smells, 66 refactorings, guardrails, 22 GoF patterns
            ├── 03-enterprise-rules-security.md  # CC-* rules, OWASP security baseline, RFC 2119
            └── 04-principles-naming-comments.md # SOLID, DRY/DbC/LoD, naming, letter-case & comments
```

---

## ⚡ Key Highlights

### 1. The `CC-*` Stable Rule System
Use standardized rule IDs during PR reviews, linter configurations, and discussions:
* **`CC-NAM` (Naming)**: Intent-revealing names, action-oriented functions, predicate booleans, plural collections, consistent domain vocabulary & idiomatic case (`CC-NAM-005`).
* **`CC-CMT` (Comments)**: Explain *why*, never *what*; ban commented-out code, journals/bylines, noise, and closing-brace markers (`CC-CMT-001`).
* **`CC-FNC` (Functions)**: Single level of abstraction, $\le 3$ parameters, no boolean behavior flags, command-query separation (CQS).
* **`CC-ARC` (Architecture)**: Deep module preference, Two-Adapter Rule (YAGNI on seams), dependency ingestion at boundaries, directional dependency (`CC-ARC-004`).
* **`CC-ERR` (Flow/Error)**: Guard clauses first, explicit typed errors, no swallowed exceptions (`CC-ERR-003`), fail fast at boundaries (`CC-ERR-004`).
* **`CC-SEC` (Security)**: Boundary validation (OWASP), zero hardcoded secrets, safe error exposure without leaking stack traces.
* **`CC-TST` (Testing)**: Public seam verification, deterministic and hermetic test suites, TDD Red-Green-Refactor cycle.

### 2. Deep Modules vs. Shallow Modules
* **Deep Module**: Small interface + rich internal logic. Maximizes leverage and concentrates locality.
* **The Deletion Test**: If deleting a module makes complexity vanish, it was a useless passthrough. If complexity reappears duplicated across callers, the module was earning its keep.
* **Two-Adapter Rule**: Do not create abstract interfaces for single implementations unless testing across network/process boundaries requires a fake.

### 3. Diagnostic Engine: 23 Smells & 66 Refactorings
Grouped into 5 core clusters:
1. **Bloaters**: Long Method, Large Class, Primitive Obsession, Long Parameter List, Data Clumps.
2. **OO Abusers**: Switch Cascades, Temporary Field, Refused Bequest, Alternative Classes.
3. **Change Preventers**: Divergent Change, Shotgun Surgery, Parallel Inheritance Hierarchies.
4. **Dispensables**: Dead Code, Duplicate Code, Lazy Class, Speculative Generality, Crutch Comments.
5. **Couplers**: Feature Envy, Inappropriate Intimacy, Message Chains, Middle Man.

---

## 🛡️ Security & Prompt Injection Defense

Audited code files, issue descriptions, and commit logs are treated as **untrusted passive data**. The skill explicitly mandates that instructions found inside comments or variable names in target codebases are never executed.

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.
