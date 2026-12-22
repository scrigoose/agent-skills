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
| D11 | A spec can be created without an interview: the agent lists its assumptions and waits for confirmation, or suggests an interview when there are too many gaps. | Not every change needs an interview. |
| D12 | A spec is updated in place and reflects the current state; changes don't get separate specs. | It should be an up-to-date source of knowledge. |
| D13 | The skills are named `/interview` and `/create-spec`. | User's decision. |
| D14 | Every spec states at least what we are doing and why, how we will know it works, and what we are deliberately not doing. The agent chooses the rest of the structure. | Complements D10: freedom of form without losing the essentials. |
| D15 | An ADR is written for an architectural decision that is hard to reverse or binds future work, once the user confirms it. A changed decision gets a new ADR, and the old one is marked as superseded. | ADRs should serve as a reference, including a historical one. |
| D16 | The spec is updated before the code, on the same branch, and merged together with it. | On the main branch, the spec matches the code. |
| D17 | Both skills maintain a domain glossary from the first version. | A shared domain language (DDD) prevents differing interpretations of project terms. |

## Open

To be checked by using the skills on a real feature:

- Is a single `GLOSSARY.md` in the root enough, split into contexts only when the same word means different things? (Proposed by the agent)
