# Validate each task instead of approving it: Tasks

**Change:** `feat-validate-each-task`
**QA plan:** [qa.md](./qa.md)

## Tasks
- [x] **T-001 · checks AC-001, AC-002, AC-006, AC-007: Review what and why, then how, with a short plan and tasks as logical steps**

  After this task, the agent writes the documents of a change for two reviews: a short technical plan, and tasks that hold the implementation details as logical steps.

  - `workflow.md`: the general rules and stages 1 and 2 describe the two reviews.
  - `templates/plan.md`: the sections "Overview", one section for each repository with a summary and one sentence about the order in which it is built, and "Decisions", and a line for a link to a system design.
  - `templates/tasks.md`: the new task format, with the checks, the `[pause]` marker, the things to build and the list for the results, and one section "Decisions" at the end.
  - `writing.md`: the section "Tasks" has the rules for tasks as logical steps, and a short rule for what belongs in the technical plan, including that its sentence about the order matches the tasks.
  - `SKILL.md`: the lines for `plan.md` and `tasks.md` in the folder overview describe their new content.
  - `README.md`: the section "Stages", the folder overview and the section "Starting a change" describe the two reviews before the build, the short plan and the tasks.
  - The trial: a new `plan.md` and `tasks.md` for `test-template-build`, written with the new templates and rules in a temporary folder outside the store.

  Results:
  - AC-001: Passed. Stage 1 asks for one review of both documents, updates the other one when an answer changes one, and starts stage 2 only when both are approved. A problem is still reproduced and its cause found first. The README's section "Stages" says that the user reviews what the change does and why at the end of the specification, and "Starting a change" describes the same review.
  - AC-002: Passed. Stage 2 asks for one review of `plan.md`, `qa.md` and `tasks.md`, in which the user decides on the number and order of the tasks and can mark `[pause]`, and starts stage 3 only when all are approved. The README's section "Stages" says that the user reviews the technical plan and decides on the number and order of the tasks, and "Starting a change" describes the same review.
  - AC-006: Passed. The plan template has "Overview", a section per repository with a summary and a sentence about the order, "Decisions" and a line for a system design, and says that files, functions, settings, tests and detailed decisions belong in the tasks. In the trial, the rewritten plan of `test-template-build` names no file, function, setting or test, its sentence about the order matches its three tasks, and all nine decisions of its old plan are in the plan (two) or in the section "Decisions" of the tasks (seven, written as ten lines).
  - AC-007: Passed. The task template shows the title line with the checks and `[pause]`, the things to build, the results, and one section "Decisions" at the end. `writing.md` has every rule of FR-004. In the trial, the new `tasks.md` of `test-template-build` has three tasks instead of seven, no task that only proves another one, and names all seven acceptance criteria. `tests/install.sh` still passes.

- [x] **T-002 · checks AC-003, AC-004, AC-005, AC-008, AC-009: Build, validate and commit each task without approvals**

  After this task, the agent builds all tasks without asking before each one, validates and commits each task, stops only in the listed cases or after a task marked `[pause]`, and checks the whole change before the pull request.

  - `workflow.md`: the general rules allow the commits of stage 3. Stage 3 describes the build, the validation, the commit, the `[pause]` marker and the cases in which the agent stops. The end of stage 3 describes the check of all of `qa.md`, the agent's own review and the pull request.
  - `README.md`: the sections "Stages" and "Building a change" describe the build without approvals, the validation and the commit after each task.
  - Run `tests/install.sh`, and install into a temporary repository to compare the installed files with `install/repository/`.

  Results:
  - AC-003: Passed. Stage 3 builds all tasks in order without explaining a task or asking before it, waits only after a task marked `[pause]`, allows merging and reordering tasks with an update of the sentence about the order in `plan.md`, and lists the five cases in which the agent stops. The README's section "Building a change" says the same and refers to the rules for the build for the cases. The phrases "each approved before it is built" and "asks for your approval before each task" are gone from the README.
  - AC-004: Passed. Stage 3 runs the new and all existing tests and the checks of the task's acceptance criteria, fixes a failure that fits the task and the plan, writes each result under the task, and ticks the task off only when everything passes. It says how to choose the checks when a task names none.
  - AC-005: Passed. Stage 3 commits each passed task in the repository and in the store without asking, never commits a failing task, makes a new commit for a fix to an earlier task, and doesn't push. The general rules allow these commits and still ask before a branch, a push and a pull request.
  - AC-008: Passed. The section "When all tasks are built" at the end of stage 3 runs every check once more, reviews the agent's own work with the points of stage 4, Review, reports, and asks before the push and the pull request, which lists the results of each task, the deviations, the fixed mistakes and the remaining findings. Stage 4 still asks for a reviewer who didn't build the change. `git diff main` shows that the sign-off changes only its number and that the review changes only its number and its points "Coverage" and "Plan".
  - AC-009: Passed. `tests/install.sh` passes. After `./install.sh --repo` into a temporary repository, the installed skill and templates are identical to `install/repository/`. The README describes the three reviews, the tasks as logical steps, `[pause]`, the validation and the commit after each task, the cases in which the agent stops, and the check before the pull request.

  Fixed during the build: the opening line of `workflow.md` still said "Start a step only when the step before it is approved", which contradicts the build without approvals. It now names the three reviews and says that stages 2 and 3 start after an approval.

  Fixed after the review of the user and the agent: the technical decisions moved from each task into one section "Decisions" of `tasks.md`, tasks no longer name the functional requirements, and the points "Coverage" and "Plan" of the review match the new plan and tasks. The checks of AC-006, AC-007 and AC-009 ran again and passed.

  Changed after the build, at the user's request: the README explains the workflow as five stages (specification, technical plan, build, review and sign-off), with a diagram and a section for each stage. `workflow.md` also has five stages now: the old step 4, Test, is the end of stage 3, Build, as D-001 says, and stage 1 is called "Specification" as in the README. A style check against `writing.md` made seven sentences in `workflow.md` and the README clearer without changing the rules. The commit message of a task is now the task's title. The commits in the repository were squashed into one at the user's request. The rules, `SKILL.md`, `writing.md` and the README call the five parts of the workflow "stages", as D-003 says. The checks of AC-001, AC-002, AC-003, AC-005, AC-008 and AC-009 ran again and passed.

## Decisions
- **T-001:** The task format is one title line, `T-001 · checks AC-001 · [pause]: <title>`, because the checks and the marker are then visible at a glance, and the user adds `[pause]` with one edit. Tasks don't name the functional requirements, because together they implement the whole specification.
- **T-001:** The technical decisions are in one section "Decisions" at the end of `tasks.md`, each naming its task, because the user then reads them in one place.
- **T-001:** The rules for writing the plan and the tasks go into `writing.md`, and the rules for building them into `workflow.md`, because `writing.md` is about the documents and `workflow.md` about the stages. No new file is added, so the agent doesn't have to find and read one more file.
- **T-001:** The results of the checks are a list under each task, with one line for each acceptance criterion, because the review then finds the task, its checks and their results in one place.
- **T-002:** The cases in which the agent stops are listed once, in stage 3 of `workflow.md`, because the agent reads that stage while it builds. The README refers to them instead of repeating them, so the two lists can't drift apart.
- **T-002:** `tests/install.sh` doesn't change, because it already checks that the installed rules and templates are identical to the files in `install/repository/`.
