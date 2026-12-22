---
name: create-tasks
description: Split a spec into tasks that can each be built and checked in one session.
argument-hint: "[spec name]"
disable-model-invocation: true
---

# Create tasks

Spec: $ARGUMENTS

Turn what the spec describes but the code doesn't do yet into tasks. Each task will be picked up by a session that has seen neither this conversation nor the other tasks.

Tasks live next to the spec, one file each, and the directory shows their state:

```
docs/specs/<name>/
├── spec.md
├── decisions.md
└── tasks/
    ├── todo/03-<slug>.md
    ├── postponed/05-<slug>.md
    └── done/01-<slug>.md
```

`todo/` holds the current scope, `postponed/` the work that is still wanted but belongs to a later version or stage.

Talk to the user in their language and write the tasks in the language of the spec.

## 1. Find what is missing

1. Read the spec, its decision log, the glossary, the related ADRs, and any existing tasks. If no spec was named and several could match, ask. If there is no spec, recommend `/create-spec` and stop.
2. Compare the spec with the code, criterion by criterion: met, partly met or missing. Judge by the code and its tests; a file in `done/` doesn't prove that the current spec is met. If nothing is missing, say so and stop.
3. Look for what the split needs but the spec doesn't settle: contradictions, open questions, and missing technical foundations such as the language, framework, data storage or hosting, unless existing code answers them.
   - **It affects most of the work:** name it, recommend `/create-spec <name>`, and stop. Don't offer a quick recommendation instead; a choice like this deserves its own discussion.
   - **The spec says it must be tried, or it concerns only work outside the current scope:** carry on.
   - **Anything smaller:** settle it with the user here, as described in step 3. Never send them back to another skill for it.

## 2. Split

- **By result, not by layer.** A finished task lets someone see or do something new, passing through every layer it needs. "Reader can extend a loan" is a task; "database tables" is not. Work that only prepares the ground belongs to the first task that needs it.
- **One session each.** A task should fit comfortably in one session, including its tests and a review of the result. Merge pieces that make sense only together or are trivial alone. Split when a task has two results that are useful separately. More than about seven criteria, or several new mechanisms at once, usually means two tasks: get the shortest working path first, then add error handling and variants.
- **Always working.** After every task, the system runs and its tests pass. If one mechanical change would break too much at once, add the new form first, move usages over in batches, and remove the old form last.
- **Uncertain things first.** Anything the spec or decision log says must be tried becomes a prototype task: what to try, and which result settles it. It blocks the tasks that rely on the answer. If the answer could change what those tasks even are, don't invent them: list that part as not planned yet, to be split by running this skill again.
- **Only real blockers.** A task is blocked when it can't be built or checked without the other one, not because it reads better in that order.

Every criterion that isn't met yet must belong to a task, be listed as not planned yet, or be reported as blocked by an open question. Work that no part of the spec asks for doesn't get a task.

## 3. Agree on the list

Draft the criteria of every task before you show the list. Each one must come from the spec, a decision, an ADR or behaviour that already exists. Where a rule is missing, first check whether existing decisions already imply it. If they don't, and the user could notice the difference or want it otherwise, note it as a detail to settle. Leave everything else to the implementer without mentioning it.

Show the tasks in the order you would do them. For each: number, title, what will work afterwards, and what blocks it. Then say which can start right away, which criteria the code already meets, and what isn't planned yet.

Then list the details to settle, if any. Number them, name the task each one affects, and give the answer you would choose, so that one "ok" accepts both the tasks and the answers.

If tasks already exist, show what happens to each one that no longer fits:

- **Changed:** the work is still in scope, but the spec describes it differently now.
- **Postponed:** the work is outside the current scope but still wanted. Move it to `postponed/`.
- **Back in scope:** move it from `postponed/` to `todo/` and bring it up to date with the spec.
- **Deleted:** only when the work no longer makes sense at all, for example because a decision dropped it. Give the reason. Being out of the current scope is never one, and neither is "it stays in git".

Ask whether to go ahead, and end your turn. Write nothing before the user agrees.

## 4. Write the files

First record the details the user has just settled: a new entry in the decision log for each, following [records.md](records.md), and the matching sentence in the spec. Change nothing else in those documents. If the user left a detail open, name it in the task it affects, so that the implementer asks instead of guessing.

Next move the files that change directory, so that `todo/` never mixes current and postponed work. If a move isn't permitted, stop and say so before writing anything else. A changed task keeps its file name, even if its title changes.

Write each task to `tasks/todo/NN-<slug>.md`. Numbers are permanent: continue after the highest one in `todo/`, `postponed/` and `done/` together. Leave the files in `done/` as they are; when finished work has to change, that is a new task. Move postponed files unchanged, except for a line saying what they wait for, such as `Postponed until: public release`. They are updated when they come back.

```markdown
# 03: Reader extends a loan

Spec: [Rules](../../spec.md#rules), D5, D6
Blocked by: 01

## Result
What works after this task, seen from the outside, and where the task ends if that isn't obvious.

## Criteria
- [ ] A loan due on 10 March can be extended on 10 March; the new date is 31 March.
- [ ] On 11 March the extension is refused with the reason "past due".

## How to check
What to run or do, and what to observe.
```

- Refer to blockers by number only, because files move between directories. A task in `todo/` can't be blocked by a postponed one. Leave the line out when there are none.
- Copy exact values and limits from the spec into the criteria. For the reasoning, link to it.
- Every criterion must fail today and be achievable within this task.
- Add no rules that weren't agreed. If you notice another missing one while writing, report it with your suggestion instead of filling it in quietly.
- For a prototype, the criteria are the questions it answers. The result is an answer recorded in the decision log, not finished code.
- Describe behaviour. Leave out paths of code to change and implementation steps, unless a decision settled them.

Finally, list the files and name the tasks that can start now. Do not start implementing.
