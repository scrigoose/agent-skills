# Project records

Three kinds of record, each with one job. State a fact in one of them and link to it from the others.

| Record | Holds | Location |
|---|---|---|
| Decision log | Every decision made about one subject | `docs/specs/<name>/decisions.md` |
| Glossary | What the project's domain terms mean | `GLOSSARY.md` |
| ADR | Architectural decisions that bind future work | `docs/adr/NNNN-<slug>.md` |

If the project already keeps any of these elsewhere or in another format, follow the project. Create a file only when there is something to put in it. Translate headings and labels into the document's language.

## Decision log

```markdown
# Decisions: <subject>

| No. | Decision | Why |
|---|---|---|
| D1 | Export runs in the background; the user gets an e-mail with a link. | Large exports take minutes. |
| D2 | Export links expire after 24 hours. | Delegated to the agent. |
| D3 | Files are stored in object storage. | [ADR-0004](../../adr/0004-object-storage.md) |

## Open

- Who may export another team's data?
```

- One decision per entry, so that each can change on its own. If you need "and" to join two choices, write two entries.
- Numbers are permanent, because specs refer to them. Never renumber or reuse them.
- When a decision changes, add a new one and mark the old one "replaced by D7". Then reread the whole log and mark every other entry the change contradicts. If only part of an entry no longer holds, say which part: "D7 replaces the 24-hour limit".
- Remove an open item once a decision settles it. For one that needs trying out, write what to try and which result settles it.

## Glossary

The glossary is the project's shared domain language. Use its terms in conversation, documents and names in code.

```markdown
# Glossary

**Shipment**: Goods from one order sent together to one address. One order may need several.
Not: delivery, package
```

- Include words whose meaning is specific to this project's domain. Leave out general programming terms and implementation details.
- Define what the thing is, in a sentence or two, and what separates it from its neighbours.
- Choose one term per concept and list the rejected synonyms after "Not:".
- Add a term as soon as its meaning is agreed. Ask before changing an existing definition, since other documents rely on it.
- If the same word legitimately means different things in different parts of the domain, group the terms under a heading per context instead of forcing one definition.

## ADR

Write an ADR when a decision is architectural **and** is either costly to reverse or a rule that future work must follow. Everything else stays in the decision log.

The user confirms each ADR. In a round of questions, add "(ADR)" to the question and explain the mark once: accepting the answer then also accepts the record. Otherwise, ask before writing it.

```markdown
# ADR-0004: Object storage for generated files

Status: accepted
Date: 2026-01-15

## Context
What forced the choice, including constraints the code doesn't show.

## Decision
What we do from now on, worded so that later work can be checked against it.

## Alternatives
What else was considered and why it lost.

## Consequences
What becomes easier, what becomes harder, and what to watch for.
```

- Use the next free number.
- Keep accepted ADRs as history. When a decision changes, write a new ADR and set the old one's status to "superseded by ADR-NNNN".
- If current work contradicts an accepted ADR, tell the user: either the work changes or a new ADR replaces the old one.
