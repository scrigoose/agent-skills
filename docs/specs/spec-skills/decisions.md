# Decisions: skills for creating specs

| No. | Decision | Why |
|---|---|---|
| D1 | Specs are files in the repo, not issue tracker entries. | Works without configuration and is versioned with the code. |
| D2 | Interviewing and spec writing are two separate skills. | An interview is useful without a spec, too. |
| D3 | The interview asks questions in rounds: independent of each other, about five at most. | Asking one at a time makes the interview too long. |
| D4 | The decision log is a separate file kept up to date as decisions are made: `docs/specs/<name>/decisions.md`, next to `spec.md`. | Decisions survive an interrupted session. |
| D5 | Only the user starts the skills. | An interview that starts by itself on small changes gets in the way. |
| D6 | Only Claude Code is supported for now. | User's decision; other tools may follow later. |
| D7 | Skills are written in English; conversation and documents use the user's language. Documents in this repository are in English. | Easier to share, comfortable to work with. |
| D8 | Questions are ordinary text, not Claude Code's question dialog. | No limit of four questions and no pre-made options. |
| D9 | ADRs are part of the first version, both in the interview and when creating a spec. | They standardise architectural decisions and serve as a reference for later work. |
| D10 | A spec has no fixed set of sections. | Not every problem, idea or project fits the same frame. |
| D11 | A spec can be created without an interview: the agent lists its assumptions and waits for confirmation, or suggests an interview when there are too many gaps. Refined by D22. | Not every change needs an interview. |
| D12 | A spec is updated in place and reflects the current state; changes don't get separate specs. | It should be an up-to-date source of knowledge. |
| D13 | The skills are named `/interview` and `/create-spec`. | User's decision. |
| D14 | Every spec states at least what we are doing and why, how we will know it works, and what we are deliberately not doing. The agent chooses the rest of the structure. | Complements D10: freedom of form without losing the essentials. |
| D15 | An ADR is written for an architectural decision that is hard to reverse or binds future work, once the user confirms it. A changed decision gets a new ADR, and the old one is marked as superseded. | ADRs should serve as a reference, including a historical one. |
| D16 | The spec is updated before the code, on the same branch, and merged together with it. | On the main branch, the spec matches the code. |
| D17 | Both skills maintain a domain glossary from the first version. | A shared domain language (DDD) prevents differing interpretations of project terms. |
| D18 | The glossary is a single `GLOSSARY.md` in the root, split into contexts only when the same word means different things. | One file was enough in the first real trial, a secure coding game. |
| D19 | Each question and each log entry holds one decision. | In the trial, bundled questions produced entries that were hard to change separately. |
| D20 | What can only be settled by trying is recorded as an open item, with what to try and which result settles it. | The trial left "is the game engaging?", its central goal, unverified. |
| D21 | An interview doesn't finish until someone could state how to check the main behaviour. | In the trial, the rules for passing a mission surfaced only while creating the spec. |
| D22 | `/create-spec` asks about decisions that shape the main behaviour one by one, and lists only the remaining details as assumptions to confirm together. | In the trial, a rule confirmed in bulk was reversed as soon as the spec was written. |
| D23 | `/create-spec` looks for gaps and contradictions before writing. | In the trial, an export without an import was noticed only afterwards. |
| D24 | Both skills propose a split when the subject covers several parts that could be built and checked separately. | The trial put a whole game, with 48 decisions, into one spec. |
| D25 | When a decision changes, the whole log is reread and every contradicted entry is marked, even if only partly. | In the trial, older entries still contradicted a changed rule. |
| D26 | Technical foundations, such as the language, framework, data storage and hosting, are settled in the interview or the spec, not while creating tasks. | Cost, hosting and the split into tasks depend on them. In the trial, the stack was missed until the tasks and then accepted without a comparison. |
| D27 | `/interview` checks the foundations before it finishes. | It is the earliest place to decide them. |
| D28 | `/create-spec` asks about each missing foundation separately, with at least one alternative. | A recommendation alone invites accepting it unexamined. |
| D29 | A postponed decision is listed as open together with what it blocks. | It stays visible to whoever plans the work. |
| D30 | In an existing project, foundations are read from the code instead of asked about. | The user shouldn't be asked for what can be looked up. |
| D31 | Gaps are looked for in every feature, not only in the main behaviour. Limited by D33. | In the trial, five smaller rules, such as the order of hints, were first noticed while creating tasks. |
| D32 | A detail belongs in the spec if the user could notice it or reasonably want it otherwise. | Separates product decisions from implementation details. |
| D33 | When a spec is updated, `/create-spec` looks for gaps only in what changes and what the change touches. | Every full pass finds something new, so the user would never be done. |
| D34 | `/create-spec` lists at most seven assumptions in a message. | The user found the long lists tiring; a simple article search had produced 15. |
| D35 | `/create-spec` decides the remaining details itself and lists them after writing. | They stay visible and can still be questioned. |

## Open

To be checked in the next real interview:

- Does the interview now go on until the main behaviour can be checked? Settled if `/create-spec` has no questions left about what counts as success.
- Are open items that need trying recorded usefully? Settled if a prototype can be planned from them alone.
- Does `/create-spec` propose a split for a large subject? Settled by running it on one.
