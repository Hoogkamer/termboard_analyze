# Semantic Modeling Fundamentals

Practical reference of core modeling principles and common pitfalls for domain experts, business analysts, and facilitators. Useful as source material for workshops, presentations, and articles.

## 1. Concepts vs Attributes

- **Concept (Term)**: Something the domain talks about independently, with its own lifecycle, definition, and relationships (e.g., `Customer`, `Order`, `Claim`).
- **Attribute (Property)**: A value that describes a concept without needing its own independent identity in the model (e.g., `Order Date`, `Status`, `Postal Code`).
- **Rule of thumb**: If something has its own rules, relationships to multiple concepts, or lifecycle states that matter to the business, promote it to a Concept.

## 2. Choose the Right Relationship Type

| Relationship Family | Question It Answers | Examples |
| --- | --- | --- |
| **Taxonomy (`is a` / specialization)** | Is X a specific kind of Y? | `Corporate Customer` is a `Customer` |
| **Partonomy (`part of` / composition)** | Is X a component of Y? | `Order Line` is part of `Order` |
| **Association (domain verb)** | How does X act on or relate to Y? | `Customer` places `Order`; `Policy` governs `Claim` |

Avoid weak generic labels (`related to`, `associated with`, `has`, `links to`). Strong active verbs turn a drawing into readable domain statements.

## 3. Plain-English Business Rules

A concept graph shows *what exists and how things connect*. Declarative business rules capture *constraints and obligations* that boxes and arrows alone cannot express:

- **Obligation / necessity**: "An `Order` must be assigned to exactly one `Customer`."
- **Prohibition**: "A `Suspended Account` must not place an `Order`."
- **Derivation / condition**: "An `Order` is eligible for `Express Shipping` only if all `Order Lines` are in stock."

Keep rules technology-agnostic (no UI buttons, database columns, or API endpoints).

## 4. Competency Questions

Validate a model by asking real questions the business needs answered:

- "Which `Policies` apply to a `Claim` filed after a `Contract` expires?"
- "Can a `Shipment` span multiple `Orders`?"

If you cannot trace the answer through concepts, relationships, and rules in the model, the model has a gap.

## 5. Common Anti-Patterns

- **Concept soup**: Mixing processes, UI screens, database tables, and business concepts on one undifferentiated canvas without clear categories.
- **Circular taxonomy**: `A is a B` and `B is a A` (or deep `is a` chains where `part of` was intended).
- **Orphan definitions**: Terms that exist in the glossary with no relationships to the rest of the domain.
- **Synonyms as separate concepts**: Modeling `Client` and `Customer` as two distinct nodes when the business means the same thing (capture aliases/synonyms on one canonical concept instead).
- **Hidden business rules**: Burying critical constraints in free-text descriptions instead of explicit declarative rules.
