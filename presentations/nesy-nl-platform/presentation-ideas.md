# Presentation Ideas — Termboard at Platform NeSy NL (Track 4)

Working document for Michael Hoogkamer's **40-minute** session (*User-friendly, Crowd-oriented Concept Modelling with TermBoard*) inside Track 4 of the Platform NeSy NL launch (8 March 2027, Arnhem).

## Scope & Slot

- **Time budget**: 40 minutes (within the 95-minute Track 4 block: Stijn Hoppenbrouwers 15 min, Marco Wobben 40 min, Michael Hoogkamer 40 min).
- **Language**: English (EN) — confirmed.
- **Preparation approach**: Develop Michael's 40-minute presentation first; align transitions, speaker order, and shared hooks with Stijn and Marco afterward.
- **Explicit exclusion**: **No TermStorm live round.** Running a separate live brainstorming tool eats too much session time and distracts from what makes Termboard distinct beyond a generic brainstorming board. Keep the entire hands-on experience inside Termboard itself.

## Presentation Goals

1. **Fit the NeSy afternoon (core thesis)**
   - Address the Neuro-Symbolic AI knowledge acquisition bottleneck: symbolic AI starves when only a handful of specialist ontologists can author knowledge.
   - Bridge Prof. dr. Frank van Harmelen's opening keynote (knowledge representation, Semantic Web, Neuro-Symbolic AI) and Prof. dr. Luc de Raedt's closing keynote (declarative Neuro-Symbolic AI) by showing how everyday human domain language becomes verifiable symbolic structure — echoing DEMAND Data Semantics: *"AI does not start with the machine, it starts with the human story."*

2. **Fun, practical, and immediately hands-on on phones**
   - Break afternoon conference fatigue by getting the audience into a real model within the session.
   - Share a QR code (zero install, zero account) opening Termboard in its small-screen exploration mode so attendees can pan/zoom, tap summary cards with inline definitions, switch Perspectives, and inspect rules right on their phones — while live crowd input drives modeling on the big screen.

3. **Show what makes Termboard special (beyond a whiteboard)**
   - **Visual co-authoring**: Concepts, relationships, and plain-English business rules in one approachable browser workspace.
   - **Built-in formal rigor without specialist ontology friction**: 32 automated quality checks (19 semantic + 13 business analysis checks), 0–100 Quality Scorecard with Knowledge Balance, Competency Questions with live coverage and subgraph highlighting, and External Catalog / LDM Mapping with Schema Drift detection.
   - **Dual NeSy bridge from one agreed model**:
     - Symbolic standards round-tripping: OWL, Turtle, SKOS, Dutch NL-SBB, and JSON-LD.
     - Neural / AI agent context: `AGENTS.md`, Markdown + YAML-LD vault, interactive HTML Living Spec, TypeScript contracts, and JSON Schema.
   - **Local by default privacy posture**: Browser storage, zero accounts, zero Termboard servers. Optional cloud AI providers are **opt-in with your own API key**, with offline in-browser AI and copy-paste prompts as zero-egress alternatives.

4. **Actionable "Monday morning" takeaway**
   - Mixed audience (researchers, enterprise practitioners, government, policymakers) leaves knowing they can run a 60-minute concept modeling session with domain experts right away without heavy ontology tooling.

5. **Clean Track 4 fit (easy later alignment)**
   - Complements Stijn (15 min: language-based conceptual modeling / FBM foundations) and Marco (40 min: formal FBM + agent-supported modeling conversations in CaseTalk) by owning broad, accessible, crowd-oriented visual concept modeling and its bridge to both symbolic standards and AI agent workflows.

## Success Criteria

- The room debates at least one deceptively simple everyday term ("wait — what does X actually mean?").
- A majority of attendees open Termboard on their phones via QR code during the talk.
- One clear takeaway sticks: *NeSy needs crowd-scale symbolic foundations — and domain experts can co-author verifiable models without becoming ontologists.*

## Speaker Ontologies & Taxonomies (Context for Alignment)

- **Frank van Harmelen** (13:20 opening keynote, VU + TNO): Co-created **Boxology** (*Design Patterns for Hybrid Learning and Reasoning Systems*, van Harmelen & ten Teije 2019; van Bekkum et al. 2021). An open-source OWL/RDF Boxology ontology exists at [SDM-TIB/Tool4Boxology](https://github.com/SDM-TIB/Tool4Boxology) (`Ontology/`).
- **Luc de Raedt** (16:15 closing keynote, KU Leuven): Co-authored *From Statistical Relational to Neurosymbolic Artificial Intelligence* (Marra et al. 2024), defining a **7-dimension NeSy taxonomy** (logical inference, syntax, semantics, learning scope, representations, paradigm capture, learning tasks).
- **Erwin Folmer** (13:00 opener, HAN / former Kadaster): Linked Data, Knowledge Graphs, and Dutch semantic standards (**NL-SBB**, supported natively in Termboard).
- **Stijn Hoppenbrouwers & Marco Wobben** (Track 4 co-chairs): Fact-Based Modeling (**FBM / FCO-IM**) and Dutch **MIM** metamodels (modeling methodologies and languages rather than a domain ontology).

## Interactive & Phone-First Ideas (No TermStorm)

### Idea 1 — "One Word, Three Meanings" Live Warm-Up
Pick one familiar term on stage. Ask the room for conflicting definitions from their own organizations or perspectives. Model the disagreement live in Termboard in 2–3 minutes, turning vague debate into crisp concepts, relationships, and plain-English business rules.

### Idea 2 — QR Code Phone Micro-Challenge (Termboard Small-Screen Mode)
Put up a QR code pointing to a deep-linked model (`?demo=...`, `?perspective=...`, `?view=perspectives`, or `?url=...`). Attendees explore on their phones (no login, instant summary cards on tap) to solve a 60-second prompt:
- Spot a hidden contradiction or ambiguous term.
- Trace a specific business rule.
- Check whether the model can answer a Competency Question.

### Idea 3 — From 10 Concepts to Real-World Scale
Contrast the compact live-modeled example with a full real-world enterprise or public-sector ontology from Termboard's Model Library (such as FIBO, W3C DCAT v3, gist, or DPROD) navigated via Perspectives — proving the same approachable browser UI scales up to formal standards.

### Idea 4 — The "NeSy Payoff" Demo (Break It -> Check It -> Export It)
1. Introduce a realistic modeling flaw live.
2. Run the 32 automated semantic and business analysis checks plus Competency Questions.
3. Watch the 0–100 Quality Scorecard flag the issue and fix it on screen.
4. Export both **symbolic** artifacts (OWL, Turtle, SKOS, or NL-SBB) and **neural/agent** context (`AGENTS.md`, Markdown + YAML-LD vault, interactive HTML Living Spec).

## Demo Domain Options & 2-Model Combo

### Option 1 — Koepelgevangenis Arnhem (Venue-Themed)
- Venue magic (the room sits inside Koepelgevangenis), zero specialist jargon, easy DIY on phones.
- **Parole / Risk Rules angle**: Iconic explainable / NeSy case — transparent symbolic criteria and definitions vs opaque black-box neural risk scoring.
- **Same Building, 3 Meanings angle**: Prison -> AZC -> Event Venue — the same everyday words (*Cell*, *Resident*, *Visitor*, *Security*) carry three different meanings across eras.

### Option 2 — AI / Neuro-Symbolic AI ("What is an AI Agent?" / EU AI Act High-Risk AI)
- 100% on-topic for the NeSy afternoon; sparks instant debate even among AI experts.
- **Watch-out**: Pure meta-AI modeling can feel abstract for policymakers and managers asking how to apply this to their own domain on Monday.

### Option 3 — Education (HAN: Exams, Credits, Exemptions, AI-Use Policy)
- Relatable to HAN hosts and academics; easy DIY.
- **Watch-out**: Risks feeling like a classic textbook database example.

### Option 4 — Banking (ABN AMRO: Loans / KYC / Customer Ambiguity -> FIBO)
- High real-world credibility (EU AI Act, regulated AI) and direct bridge to the built-in **FIBO** demo (2,605 concepts, 10 Perspectives).
- **Watch-out**: Heavier after lunch for non-bankers.

### Current Frontrunner — 2-Model Combo
1. **Model A (live build + break + check + export, 10–12 concepts)**: Concrete, fun domain (Koepelgevangenis Parole / Venue or AI Agent / EU AI Act). Deliberately introduce flaws, catch them with Termboard's 32 automated checks and Competency Questions, fix the Quality Scorecard, and export symbolic (OWL / Turtle / NL-SBB) + AI context (`AGENTS.md`, Markdown + YAML-LD vault, Living Spec).
2. **Model B (QR phone explore wow-moment)**: Import **Frank van Harmelen's Boxology OWL ontology** (`SDM-TIB/Tool4Boxology`) into Termboard with Perspectives so the room explores it on phones right after his opening keynote.
   - **Tone guardrail**: Keep Model B celebratory — show how Termboard makes formal OWL ontologies crowd-accessible on phones. Run quality bug-hunts on Model A, not on Frank's ontology.
   - **Optional scale glance (1–2 min)**: Brief look at **FIBO**, **W3C DCAT v3**, or **NL-SBB** for enterprise and public-sector scale.

## Rough 40-Minute Pacing Sketch (Draft)

| Time | Beat | Notes |
| --- | --- | --- |
| 00–05 min | Hook & NeSy framing | Connect plenary keynotes to the knowledge acquisition bottleneck |
| 05–13 min | Live crowd warm-up | "One word, three meanings" -> build a tiny model live in Termboard |
| 13–21 min | Hands-on phone moment | QR code into Termboard small-screen mode + 60-second exploration / Competency Question challenge |
| 21–31 min | NeSy payoff demo | Automated checks, Quality Scorecard, Competency Questions, real ontology scale via Perspectives, symbolic + AI handoff exports |
| 31–36 min | "Monday morning" playbook | How to run a 60-minute domain workshop + local-by-default privacy posture |
| 36–40 min | Wrap-up & bridge | Key takeaway + brief Q&A / handoff into Track 4 discussion (no separate Q&A block scheduled for Track 4 as a whole) |

## Open Decisions (Next Steps)

- [x] Presentation language: English (EN)
- [ ] Inspect `SDM-TIB/Tool4Boxology` OWL ontology and test-import into Termboard to check cleanliness and Perspective structure
- [ ] Pick Model A domain (Koepelgevangenis vs AI Agent / EU AI Act vs HAN Education vs Banking)
- [ ] Decide whether to host a dedicated event demo model via `?demo=` or `?url=` for the QR code
- [ ] Draft `outline.md` (40-minute English talk) once Model A & Model B are locked
- [ ] Confirm Track 4 speaker order and transitions with Stijn Hoppenbrouwers and Marco Wobben
