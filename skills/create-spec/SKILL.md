---
name: create-spec
description: Create a spec in the repo from settled decisions, or update an existing one so it stays current.
argument-hint: "[spec name or what to specify]"
disable-model-invocation: true
---

# Create spec

Subject: $ARGUMENTS

Write `docs/specs/<name>/spec.md`: a description of one part of the system, complete enough to build from and to check the result against. There is one living spec per subject. It always describes the intended current state, never the history of changes.

Talk and write documents in the user's language. If the project's existing documents use another language, follow them for documents.

## 1. Gather

1. Read [records.md](records.md). It defines the decision log, glossary and ADRs.
2. Find the subject's directory in `docs/specs/`. If several could match, ask which one. If there is none, choose a short kebab-case name.
3. Read its `decisions.md` and `spec.md`, the glossary, the related ADRs and specs, and the relevant code. Include what was settled in this conversation, and add to the log any decision missing from it.

If a spec already covers the subject, update that spec, even if the request sounds like a new feature. Create a separate one only for a subject that stands on its own.

If the subject covers several parts that could be built and checked separately, propose a split before writing: a short overview spec with the purpose and boundaries, plus one spec per part. List the parts and the order you suggest, then end your turn and wait for the user's choice.

## 2. Close the gaps

Before writing anything, draft the acceptance criteria in your head and walk through the main behaviour from start to finish, including failure and recovery. This exposes what nobody has decided, decisions that contradict each other, and features that are useless without a missing counterpart.

When you update an existing spec, do all of this only for what changes and what the change touches. The rest was already agreed: mention an older gap only if it contradicts something or would stop the work.

Do the same for every other feature, however small. Ask of each one:

- What happens when someone repeats it, returns to it later, or does worse the second time?
- In what order or how gradually does it show things?
- What could it reveal to the wrong person, and how could it be abused?
- How is it switched off or undone if it goes wrong after release?
- If it depends on an open question, how does it behave until that is answered?

A detail belongs in the spec if the user could notice it or reasonably want it otherwise. Leave the rest to whoever implements it.

Then check the technical foundations: languages and frameworks, where data is stored, where it runs, and which outside services it needs. Existing code usually answers this; otherwise each one must be decided or listed as open. Look up what you can. For the rest:

- **Few gaps:** send one message with two separate lists, numbered throughout, then end your turn and wait:

  ```markdown
  ## Questions
  Each one shapes the main behaviour, so please answer them individually.
  1. **Does finishing the quiz count as passing, whatever the score?** I recommend yes: … Otherwise …

  ## Assumptions
  Details I will use unless you object. One "ok" covers them all.
  2. Daily quiz: a new one appears at midnight, Polish time.
  ```

  Questions cover what counts as success or failure, what the user can and cannot do, what happens to their data, and any missing technical foundation. For a foundation, compare your recommendation with at least one real alternative. Put one decision in each item of either list, and start each assumption with the feature it concerns. A blanket "ok" settles the assumptions; for a question it counts only if the user clearly means the questions too.

  List at most seven assumptions: the ones the user is most likely to want otherwise. Don't merge several into one to fit. Decide the remaining details yourself, leave out the obvious ones, and say in one line that you will list your choices after writing.
- **Purpose or scope unclear, or too many gaps to review at a glance:** say what is missing, recommend `/interview <name>`, and stop.

Record the answers and confirmed assumptions as decisions, and the details you decided yourself as decisions marked "chosen by the agent". If an architectural decision qualifies for an ADR and has none, propose it in the same message. Skip this step when nothing is missing.

## 3. Write

Every spec makes three things clear:

- **What and why:** the problem, who has it, and what will be true once it is solved.
- **How we know it works:** criteria that someone else could check and get the same answer. "Search is fast" is not one; "results appear within 300 ms for 10,000 records" is. Don't invent numbers: a target nobody agreed on is a gap.
- **What we are deliberately not doing.**

Beyond that, let the subject shape the document. A process may need states and transitions, an API its contract and errors, a migration its order and way back, an investigation its questions. Don't add a section only because specs usually have one, and don't force these three into headings if the text reads better without them.

- Refer to decisions by number (D3) and link to ADRs instead of repeating their reasoning.
- Use glossary terms exactly, and add missing domain terms to the glossary.
- Describe behaviour and constraints. Mention code structure only where it was decided.
- Leave out general project knowledge such as build commands and code style. It belongs in `CLAUDE.md`.
- Mark what is still undecided as open, and say what it blocks. Never fill it in quietly.

When updating, edit the text so it reads as if written today: replace outdated statements and leave untouched parts alone. Git keeps the previous version.

The spec changes before the code, on the same branch, and both are merged together. If the default branch is checked out, suggest creating a branch, but don't create one unasked.

## 4. Check

Go through the decision log entry by entry. Each decision in force must be visible in the spec with its precision intact, or clearly have no bearing on it. Then check the other direction: any requirement in the spec that comes from neither a decision, an ADR nor existing behaviour is your own addition, so remove it or raise it with the user.

## 5. Hand over

Tell the user which files changed, what the spec says in a few lines (for an update, what is different), which details you chose yourself, one short line each, and what remains open. Mention that `/create-tasks <name>` splits an approved spec into tasks. Ask for approval or corrections, then end your turn. Do not plan or implement until the user asks for it.
