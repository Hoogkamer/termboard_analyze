# AGENTS.md

Instructions for AI assistants working in `termboard_analyze` (Termboard knowledge, vision, case studies, and outbound content repository).

## Purpose

This repository holds domain knowledge about semantic modeling, vision/strategy explorations, real-world case studies, and outbound content (LinkedIn posts, presentations, articles). It is intentionally decoupled from `termboard_app` so drafts, experiments, and marketing/educational material do not clutter application code or release gates.

## Style & Content Rules

- **Plain Language**: Write for domain experts, business analysts, and leaders. Keep outbound and conceptual docs free of internal code/stack jargon (no Vue, Pinia, Cytoscape, Dexie, etc. unless writing a technical architecture piece).
- **No Third-Party Trademarks**: Avoid trademarked methodology names (such as `RuleSpeak`) in docs, posts, and slides. Use neutral descriptive wording (e.g., "plain-English business rules", "declarative business rules").
- **No Emojis or Decorative Icons**: Do not use emojis or decorative icons in documentation, outlines, or section headers.
- **File Naming**: Use lowercase `kebab-case` for new directories and markdown files (no spaces in filenames). For dated drafts (e.g., LinkedIn posts or talks), prefix with `YYYY-MM-DD-topic.md`.

## Boundaries & Anti-Drift

- **Related Repositories**:
  - `../termboard_app` (`https://github.com/Hoogkamer/termboard_app`) — canonical product docs (`docs/project/positioning-and-guardrails.md`, `docs/project/messaging.md`, `docs/architecture/domain-metamodel.md`).
  - `../termboard_manual` (`https://github.com/Hoogkamer/termboard_manual`, published at `https://termboard.com/manual/`) — end-user documentation (`docs/`).
- **Canonical Product Truth**: When referencing current Termboard capabilities, positioning, or domain concepts, verify against `../termboard_app/docs/project/positioning-and-guardrails.md`, `../termboard_app/docs/project/messaging.md`, and `../termboard_app/docs/architecture/domain-metamodel.md` (when available in workspace).
- **Promotion Rule**: Ideas start and evolve here. When a vision exploration or modeling convention becomes an official product decision, summarize and promote it to `termboard_app` (and `termboard_manual` if user-facing).
- **Git**: Do not commit automatically unless explicitly requested by the user.
