# Validate each task instead of approving it: Tasks

**Change:** `feat-validate-each-task`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 (FR-001, FR-002, FR-003, FR-004, FR-010) · checks AC-001, AC-002, AC-006, AC-007: Review what and why, then how, with a short plan and tasks as logical steps**

  After this task, the agent writes the documents of a change for two reviews: a short technical plan, and tasks that hold the implementation details as logical steps.

  - `workflow.md`: the general rules and steps 1 and 2 describe the two reviews.
  - `templates/plan.md`: the sections "Overview", one section for each repository with a summary and one sentence about the order in which it is built, and "Decisions", and a line for a link to a system design.
  - `templates/tasks.md`: the new task format, with the requirements, the checks, the `[pause]` marker, the things to build, the detailed technical decisions and the list for the results.
  - `writing.md`: the section "Tasks" has the rules for tasks as logical steps, and a short rule for what belongs in the technical plan, including that its sentence about the order matches the tasks.
  - `SKILL.md`: the lines for `plan.md` and `tasks.md` in the folder overview describe their new content.
  - `README.md`: the diagram, the folder overview and the section "Starting a change" describe the two reviews, the short plan and the tasks.
  - The trial: a new `plan.md` and `tasks.md` for `test-template-build`, written with the new templates and rules in a temporary folder outside the store.

  Technical decisions:
  - The task format is one title line, `T-001 (FR-001) · checks AC-001 · [pause]: <title>`, because the requirements, the checks and the marker are then visible at a glance, and the user adds `[pause]` with one edit.
  - The rules for writing the plan and the tasks go into `writing.md`, and the rules for building them into `workflow.md`, because `writing.md` is about the documents and `workflow.md` about the steps. No new file is added, so the agent doesn't have to find and read one more file.
  - The results of the checks are a list under each task, with one line for each acceptance criterion, because the review of step 5 then finds the task, its checks and their results in one place.

  Results:
  - AC-001: Passed. Step 1 asks for one review of both documents, updates the other one when an answer changes one, and starts step 2 only when both are approved. A problem is still reproduced and its cause found first. The README's diagram shows "review 1: what and why", and "Starting a change" describes the same review.
  - AC-002: Passed. Step 2 asks for one review of `plan.md`, `qa.md` and `tasks.md`, in which the user decides on the number and order of the tasks and can mark `[pause]`, and starts step 3 only when all are approved. The README shows "review 2: how" and describes it.
  - AC-006: Passed. The plan template has "Overview", a section per repository with a summary and a sentence about the order, "Decisions" and a line for a system design, and says that files, functions, settings, tests and detailed decisions belong in the tasks. In the trial, the rewritten plan of `test-template-build` names no file, function, setting or test, its sentence about the order matches its three tasks, and all nine decisions of its old plan are in the plan (two) or in the tasks (seven).
  - AC-007: Passed. The task template shows the requirements, the checks, `[pause]`, the things to build, the technical decisions and the results. `writing.md` has every rule of FR-004. In the trial, the new `tasks.md` of `test-template-build` has three tasks instead of seven, no task that only proves another one, and names all seven acceptance criteria. `tests/install.sh` still passes.

- [ ] **T-002 (FR-005, FR-006, FR-007, FR-008, FR-009, FR-010) · checks AC-003, AC-004, AC-005, AC-008, AC-009: Build, validate and commit each task without approvals**

  After this task, the agent builds all tasks without asking before each one, validates and commits each task, stops only in the listed cases or after a task marked `[pause]`, and checks the whole change before the pull request.

  - `workflow.md`: the general rules allow the commits of step 3. Step 3 describes the build, the validation, the commit, the `[pause]` marker and the cases in which the agent stops. Step 4 describes the check of all of `qa.md`, the agent's own review and the pull request.
  - `README.md`: the diagram and the section "Building a change" describe the build without approvals, the validation and the commit after each task.
  - Run `tests/install.sh`, and install into a temporary repository to compare the installed files with `install/repository/`.

  Technical decisions:
  - The cases in which the agent stops are listed once, in step 3 of `workflow.md`, because the agent reads that step while it builds. The README refers to them instead of repeating them, so the two lists can't drift apart.
  - `tests/install.sh` doesn't change, because it already checks that the installed rules and templates are identical to the files in `install/repository/`.

  Results:
  - AC-003: <result>
  - AC-004: <result>
  - AC-005: <result>
  - AC-008: <result>
  - AC-009: <result>
