# When AI Removes Software Layers, Your Domain Model Becomes the Source Code

Talk notes and structured outline reacting to the "next wave of software innovation will come from removing layers" thesis. Keep slide copy and spoken narrative in plain language for engineering leaders, software architects, data/domain modelers, and AI platform teams (no internal app stack jargon on slides).

- **Prepared**: 2026-12-30
- **Formats**: 20-minute main talk (~10 slides) and 5-minute lightning cut
- **Companion Draft**: [2026-12-30-removing-layers-semantic-truth.md](../../linkedin/2026-12-30-removing-layers-semantic-truth.md)
- **Positioning Alignment**: Verified against `positioning-reference.md` (anti-hype tone, zero emojis, zero third-party trademarks, local-by-default privacy wording with opt-in cloud AI caveat).

---

## Core Thesis & The Hourglass Model

The "removing abstraction layers" movement is directionally right, but incomplete:

- AI coding agents change the build-versus-wrap trade-off. Teams can now shed bloated third-party libraries, replace generic ORMs, move hot paths to compiled runtimes, and even write formally verified low-level primitives that used to be prohibitively expensive.
- **The nuance:** AI removes *accidental middle plumbing layers* (boilerplate, generic wrappers, lowest-common-denominator glue), not essential abstractions. Two kinds of abstraction remain irreplaceable:
  1. **Bug museums**: mature libraries encoding decades of subtle edge cases (security sanitization, binary file formats, browser quirks, accessibility, OS/network edge cases).
  2. **Coordination and interoperability boundaries**: shared open standards and interfaces that let teams, tools, and organizations work together.
- **The real shape is an hourglass, not a flat stack:**
  - **Middle collapses**: thick framework glue, boilerplate, and kitchen-sink wrappers shrink or disappear.
  - **Bottom sharpens**: lean compiled runtimes, solid databases, and verified low-level primitives carry execution.
  - **Top becomes load-bearing**: explicit domain models, agreed vocabulary, plain-English business rules, and automated quality checks become the primary source of truth. Generating tailored low-level code only succeeds when intent and semantics are unambiguous and verifiable.

---

## Audience & Framing

- **Primary audience**: Engineering leaders, software architects, tech leads adopting AI coding agents.
- **Secondary audience**: Business analysts, domain experts, data architects, enterprise stewards.
- **Opening frame**: Start from an idea many engineers just read ("we will remove abstraction layers because AI makes bespoke code cheap"), validate what is genuinely true, then show where the naive version breaks down and where real leverage moves.

---

## Slide-by-Slide Outline (20-Minute Talk, ~10 Slides)

### Slide 1: Hook — David Wheeler's Quote Revisited
- **Visual**: Two stacked quotes: "Any problem in computer science can be solved with another level of indirection" / "...except for the problem of too many levels of indirection."
- **Key points**:
  - For decades we stacked layers because of human cognitive limits and high engineering cost.
  - Abstractions bought speed and portability — at the cost of hidden behavior, lower performance, and lowest-common-denominator interfaces.
  - Now AI agents shift that trade-off: writing tailored code without thick layers is suddenly much cheaper.

### Slide 2: The Shift — Where Layer Removal Is Already Winning
- **Visual**: Three clean columns: Dependency Shedding | Runtime Down-Shifts | Verified Primitives.
- **Key points**:
  - Replacing fat third-party libraries with small, project-tailored code reduces bloat and supply-chain exposure.
  - Moving performance-critical infrastructure from interpreted/managed runtimes to compiled systems languages pays off immediately at scale.
  - Combining AI authoring with formal verification unlocks low-level optimizations (e.g., cryptographic kernels) that few teams could previously afford.
- **Speaker note**: Cite public examples carefully (Redis shrinking dependencies, GitHub Copilot runtime moving from Node to Rust, Discord's runtime migration, Bazel's move from Java to Rust, Amazon's formally verified assembly crypto). Note the selection bias: these are scale-bound infrastructure teams where 10% efficiency saves millions.

### Slide 3: The Trap — Why "Remove All Layers" Fails
- **Visual**: Four short warning cards: Bug Museums | Maintenance Ownership | Agent Context Limits | Lost Interoperability.
- **Key points**:
  - Generating a replacement is cheap; owning decades of silent edge cases (timezones, Unicode, security patches, browser quirks, file-format specs) is expensive.
  - AI agents also need clear abstractions. Huge piles of bespoke low-level code bloat context windows, weaken training priors, and raise regression risk on every future edit.
  - Abstractions are not only for human memory limits; they define team boundaries, tool ecosystems, and shared contracts.

### Slide 4: Two Kinds of Abstraction
- **Visual**: Simple 2x2 or two-column split: Accidental Glue (Remove) vs. Essential Rigor & Standards (Keep).
- **Key points**:
  - **Shed**: boilerplate glue, heavy generic wrappers, unmaintained thin plugins, lowest-common-denominator scaffolding.
  - **Keep**: security defenses, complex format/browser quirk engines, open interoperability standards (OWL, Turtle, SKOS, JSON-LD, SQL, HTTP).
- **Speaker note**: Mention Termboard's own discipline briefly without code jargon — replacing heavy web and semantic-web framework stacks with smaller, tailored modules while deliberately keeping battle-tested security, document-format, and open-standards layers.

### Slide 5: The Hourglass Architecture
- **Visual**: Hourglass diagram — Top (Domain Meaning, Rules, Verification) / Narrow Middle (Thin Tailored Code) / Bottom (Lean Runtimes, DBs, Verified Primitives).
- **Key points**:
  - Most business applications are not bottlenecked by runtime overhead; they are bottlenecked by unclear requirements and conflicting domain meaning.
  - As AI collapses the middle plumbing layer, complexity does not vanish — it moves upward into specification and verification.
  - The thinner your technical glue, the more expensive vague business requirements become.

### Slide 6: Where AI Actually Fails Today
- **Visual**: Before/after contrast: clean code syntax vs. ambiguous business terms (`Order`, `Customer`, `Paid`, `Approved`).
- **Key points**:
  - Agents rarely fail because they cannot write a loop or a SQL query.
  - They fail when two teams define "active customer" differently, when edge-case escalation rules live only in someone's head, or when `is a` and `part of` get muddled.
  - Flat documentation and ad-hoc wikis drift quickly and cannot be checked automatically for contradictions.

### Slide 7: Practical Pattern — Governed Domain Semantics
- **Visual**: 4-step loop: Map Visually -> Verify Automatically -> Test with Competency Questions -> Export Contracts.
- **Key points**:
  - Capture concepts, typed relationships, and plain-English business rules in one visual workspace accessible to non-technical domain experts.
  - Let automated checks catch what prose hides: duplicate/similar names, synonym conflicts, circular hierarchies, weak verbs, missing definitions, and conflicting rules (32 automated checks in Termboard: 19 semantic + 13 business analysis).
  - Run Competency Questions to prove the model actually answers real business questions before generating code.
- **Speaker note**: Keep the "AI-drafted, human-governed" principle clear — AI can accelerate the first draft, but human stakeholders own definitions and trade-offs.

### Slide 8: Closing the Loop — From Visual Model to Agent Context
- **Visual**: Central semantic model fanning out to `AGENTS.md`, Markdown + YAML-LD vault, interactive HTML Living Spec, TypeScript contracts, JSON Schema, and open standards (OWL, Turtle, SKOS, JSON-LD).
- **Key points**:
  - One human-agreed model produces both developer/agent context and enterprise standards artifacts — zero hand-copied drift.
  - Teams can generate lean, tailored implementations directly against explicit contracts and rules instead of wrapping everything in defensive framework layers.
  - Regulated teams stay in control with local-by-default browser workflows (zero accounts, zero Termboard servers; optional cloud AI is strictly opt-in with your own key, alongside offline in-browser AI and copy-paste workflows).

### Slide 9: Live Demo (3-5 Minutes)
- **Beat 1 (60s)**: Open a compact domain model in Termboard (local by default, straight in browser). Walk through concepts, relationships, and a couple of plain-English business rules.
- **Beat 2 (60s)**: Run automated semantic checks and show the 0-100 Model Quality Scorecard catching a real ambiguity or gap (e.g., missing anchor concept, vague relationship label, or ungrounded rule).
- **Beat 3 (60s)**: Check Competency Questions to confirm coverage of real stakeholder questions.
- **Beat 4 (60s)**: Open Developer Handoff export and show generated `AGENTS.md`, YAML-LD vault / Living Spec, TypeScript types, and JSON Schema. Emphasize: this is what lets a coding agent generate lean, accurate code without guessing.

### Slide 10: Takeaway
- **Visual**: Single sentence on clean slide + 3 practical next steps.
- **Takeaway line**: "Strip accidental plumbing layers. Invest the saved complexity budget in clear, verified domain meaning."
- **3 next steps for teams**:
  1. Audit one thick layer you maintain — ask if it is accidental glue or a bug museum/standard.
  2. Before prompting agents to rebuild a feature, align humans on the core concepts, relationships, and plain-English rules.
  3. Export a checked, versioned contract (`AGENTS.md`, schemas, open standards) instead of relying on stale wiki prose.

---

## 5-Minute Lightning Cut (4 Slides)

1. **Hook (45s)**: "AI lets us remove abstraction layers" — true for fat glue, false for bug museums and standards.
2. **Hourglass Diagram (90s)**: Middle plumbing shrinks, bottom primitives sharpen, **top domain layer becomes the source code**.
3. **Why Agents Still Fail (90s)**: They do not trip on syntax; they trip on ambiguous concepts and unwritten rules. Automated checks + Competency Questions + plain-English business rules solve this.
4. **Live Glimpse & Close (75s)**: Show Termboard model -> quality check -> `AGENTS.md` / TypeScript / JSON Schema handoff. Close: "AI kills accidental middle layers, not abstraction. Complexity moves to specification and verification."

---

## Likely Q&A & Crisp Answers

- **"Isn't a Markdown README or prompt file enough for coding agents?"**
  - Flat prose works for small prototypes, then silently drifts. It cannot reliably catch synonym collisions, circular hierarchies, inconsistent cardinalities, or orphaned concepts. A structured domain model keeps prose readable for humans while making consistency machine-checkable.
- **"Why not let AI extract the domain model automatically from code or existing docs?"**
  - Legacy code and internal documents encode drift, workarounds, and contradictions across teams. AI is great at drafting the first pass fast, but consensus, official definitions, and policy intent require human review and automated checks.
- **"Does this mean putting confidential company models in a third-party cloud tool?"**
  - No. Termboard is local by default — it runs in the browser with zero accounts and zero Termboard servers. Optional cloud AI providers are strictly opt-in with your own API key, and teams can use offline in-browser AI or copy-paste workflows with approved corporate AI assistants for zero-egress modeling.
- **"Are you saying enterprises should stop using frameworks and rewrite everything in Rust?"**
  - No. Rewriting stable infrastructure or complex quirk-handling libraries is a trap for most teams. Only remove layers that cost more than they protect — heavy glue, unmaintained thin wrappers, redundant dependencies — and spend that saved effort getting business meaning right.

---

## Case-Study & Proof-Point Checklist

- **Industry examples** (frame as scale-bound infrastructure):
  - Redis replacing oversized dependencies with small targeted code.
  - GitHub migrating the Copilot runtime from Node to Rust.
  - Discord (Project Phoenix) and Bazel moving runtime layers toward Rust.
  - Amazon engineers pairing assembly cryptographic primitives with automated formal verification.
- **Termboard's own practice** (keep high-level in talks):
  - Deliberately shed heavy web-framework and semantic-web library layers in favor of smaller, tailored modules.
  - Kept high-value layers intact: security sanitization, spreadsheet/document engines, accessibility UI primitives, and open semantic standards (OWL, Turtle, SKOS, JSON-LD, Dutch NL-SBB).
  - Put the saved complexity budget into formal rigor: 32 automated checks (19 semantic + 13 business analysis), 0-100 Quality Scorecard, Competency Questions, and structured handoff contracts.
