# Decisions: skill for creating tasks

General rules for all skills, such as language and invocation, are in the [spec skills log](../spec-skills/decisions.md).

| No. | Decision | Why |
|---|---|---|
| D1 | Each task is a separate file in `docs/specs/<name>/tasks/`. | A fresh session reads only its own task, and parallel sessions don't edit the same file. |
| D2 | Tasks cover only the difference between the spec and the code. | The spec is updated in place, so most of it may already work. |
| D3 | What has to be tried becomes a prototype task that blocks the work depending on it. | Risky assumptions are checked before more is built on them. |
| D4 | The skill requires a spec. | A change too small for a spec rarely needs splitting into tasks. |
| D5 | Open tasks are in `tasks/todo/` and finished ones in `tasks/done/`. | User's decision: progress is visible at a glance and finished tasks are kept. |
| D6 | A task file has no status field. | Its directory already is the status. |
| D7 | The skill is named `/create-tasks`. | Consistent with `/create-spec`. |
| D8 | A task fits in one fresh session and has a result that can be checked. Smaller pieces are merged. | Avoids both oversized tasks and needless fragmentation. |
| D9 | A task states what should work, its criteria, how to check them, what blocks it, and the related spec parts and decisions. | A session without the earlier conversation can pick it up. |
| D10 | A task contains no file paths of the code to change. | They go stale quickly. |
| D11 | The user approves the list of tasks before any file is written. | Changing a list is cheaper than changing files. |
| D12 | The skill doesn't implement anything. | That belongs to the next skill. |
| D13 | Every acceptance criterion in the spec is either already met or covered by a task. | Nothing from the spec gets lost in the split. |
| D14 | The skill doesn't settle undecided matters; it names them and points to `/create-spec`. | In the trial, the technology stack was chosen as an aside to approving 14 tasks. See D26 in the spec skills log. |
| D15 | The skill writes only in `tasks/`. | Each document has one skill responsible for it. |
| D16 | More than about seven criteria is a warning sign that a task should be split. | In the trial, one task had 11 criteria and covered several mechanisms. |
| D17 | Every task criterion comes from the spec, a decision, an ADR or existing behaviour. | In the trial, tasks contained rules that the user had never agreed to. |
| D18 | Gaps in the spec are listed before the files are written, not after. | The user can still settle them in the spec first. |
