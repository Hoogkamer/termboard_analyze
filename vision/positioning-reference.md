# Positioning Reference (Working Summary)

Quick reference for outbound writing (LinkedIn, presentations, articles) and vision explorations.

**Canonical source of truth**: Always verify against `../termboard_app/docs/project/positioning-and-guardrails.md` and `../termboard_app/docs/project/messaging.md` before publishing.

## Core Positioning (Dual Wedge)

1. **Bottom-Up Wedge (Product, Engineering, AI Teams & Business Analysts)**
   - Visually align domain experts, developers, and AI agents on one shared source of truth.
   - Capture concepts, relationships, and plain-English business rules, verify quality automatically, and export structured context (`AGENTS.md`, Markdown + YAML-LD vault, interactive HTML Living Spec, TypeScript contracts, JSON Schema, Mermaid diagrams).
2. **Enterprise & Standards Moat (Data Architects, Stewards, Ontologists & Regulated Sectors)**
   - Formal rigor behind an approachable visual studio: 32 automated quality checks (19 semantic + 13 business analysis checks), 0-100 Quality Scorecard, Competency Questions, External Catalog / LDM Mapping with Schema Drift detection, and open-standards round-tripping (OWL, Turtle, SKOS, Dutch NL-SBB, JSON-LD).

## Tone & Word-Choice Guardrails

- **Anti-hype**: Lead with concrete domain alignment problems and verifiable outputs. Stay warmly inclusive of non-AI workflows (glossaries, taxonomies, policy graphs, mind maps, user story maps, public-sector vocabularies, research/education).
- **Privacy precision**: Always say **"local by default"** (browser storage, zero accounts, zero Termboard servers) and explicitly note that optional cloud AI providers are **opt-in with your own API key** (with offline in-browser AI and copy-paste prompts as zero-egress alternatives). Never claim "100% local" without that qualifier.
- **No third-party trademarks**: Use neutral terms ("plain-English business rules", "declarative business rules") instead of trademarked methodology names.

## What Termboard Is Not

- Not a cloud SaaS requiring accounts, logins, or model uploads.
- Not a heavy enterprise triplestore or specialist-only desktop ontology workbench.
- Not an unstructured AI chat wrapper generating unverified prose.
- Not a code-only indexer (it captures human-agreed domain intent before and alongside code).
