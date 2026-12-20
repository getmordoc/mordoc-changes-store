# Validate each task instead of approving it: Specification

**Proposal:** [proposal.md](./proposal.md)

## Acceptance Criteria
- **AC-001:** The user reviews the proposal or problem and the specification in one review, and the agent writes the technical plan only after the user has approved both.
- **AC-002:** The user reviews the technical plan, and the QA plan and the tasks of each repository, in one review, and the agent writes code only after the user has approved them.
- **AC-003:** After the second review, the agent builds all tasks of a repository in order without asking for approval before each task, and stops only in the cases that the workflow lists.
- **AC-004:** After each task, the agent runs the tests and the checks that the task names, writes their results under the task in `tasks.md`, and ticks the task off only when they pass.
- **AC-005:** When a task has passed its tests and checks, the agent commits it on the change's branch without asking, and it doesn't push.
- **AC-006:** The technical plan has a high-level overview of the change, a section for each repository with a summary and the order in which it is built, and the decisions that set the direction, while the implementation details and the detailed technical decisions are only in `tasks.md`.
- **AC-007:** Each task is a logical step that names the acceptance criteria whose checks prove it, every acceptance criterion in `qa.md` is named by at least one task, and `tasks.md` has one section with the technical decisions of the repository.
- **AC-008:** Before the agent asks to open the pull request, it has run every check in `qa.md` and reviewed its own work, and the pull request lists the results and any remaining findings.
- **AC-009:** A repository that installs the new version of the workflow gets the new instructions, the new templates and a README that describes the new steps.

## Functional Requirements

### FR-001: Reviewing what and why
The agent writes the proposal or the problem and then the specification, and asks the user to review both in one review.

- For a problem, the agent reproduces the problem and finds its cause before it writes the specification. When it can't, it stops and tells the user.
- When the user's answer changes one of the two documents, the agent also updates the other one before it asks again.
- The agent asks for the type, the short name and the goal of the change when the user didn't give them.

### FR-002: Reviewing how
When the user has approved the documents of FR-001, the agent writes the technical plan, and then the QA plan and the tasks of each repository that the change touches. It asks the user to review all of them in one review.

- When the user's answer changes one of these documents, the agent also updates the documents that depend on it before it asks again. For example, a new decision in the technical plan can change a task.

### FR-003: Keeping the technical plan high-level
The technical plan is a short, high-level plan of what happens in the change, written for people to read. The implementation details are in the tasks, so that each fact is written in one place.

- The technical plan starts with an overview of the whole change in a few sentences.
- The technical plan has one section for each repository that the change touches. It summarizes at a high level what is built in that repository, such as "The tests follow the same approach as in the mordoc repository", without a list of steps. A reader such as a product owner understands from these sections how the change is built, without reading the tasks.
- The section of each repository has one sentence that says in what order the parts are built, and why when that matters. For example: "First the tests of the command and the build, then the browser tests, which reuse them, and last the workflows that run them on GitHub."
- The technical plan has a section for the decisions that set the direction of the change, each with its reason. When there are none, the section says "None".
- The technical plan can link to a system design, such as a diagram or a design document.
- The technical plan doesn't name files, functions, settings or tests, and doesn't hold detailed technical decisions. These are in `tasks.md`.
- How the change is proven is in `qa.md`, not in the technical plan.

### FR-004: Writing the tasks as logical steps
A change has one or more tasks in each repository. A task is a logical step in the implementation that builds on the tasks before it and adds behavior that can be validated on its own. For example: first read and parse the content files, then check the content of each file, then report the problems in the build.

- The title of a task says what the system can do after the task, not only which files change.
- The agent proposes the tasks when it writes `tasks.md` for a repository. The user decides on the number and the order of the tasks in the second review, and can also say beforehand how the change is split, such as into one task or into certain layers in a certain order.
- Most changes have one to four tasks. One task for the whole change is allowed, such as for a small change. The agent splits a change into several tasks only when each task adds behavior of its own, and when that helps to validate each step, to set the order, such as a risky part first, or to follow the progress.
- The agent doesn't split a task by file or by tool. For example, adding a workflow file and changing another workflow file are one task when together they make the tests run on GitHub.
- The task lists the concrete things to build, such as the files, the functions and the tests.
- `tasks.md` has one section with the detailed technical decisions of the repository, each with its reason and the task it applies to. For example: "T-001: `test/package.json` sets `"type": "module"`, because `bin/create.js` must stay CommonJS."
- The task names the acceptance criteria whose checks prove it. For example: `T-002 · checks AC-002`.
- Every acceptance criterion in this repository's `qa.md` is named by at least one task. Together, the tasks implement every functional requirement, non-functional requirement and acceptance criterion, without naming the requirements one by one.
- A check that only proves that other code works, such as a run against broken input that must fail, is part of the task whose code it proves, not a task of its own.
- A check that can only run after the branch is pushed, such as a check on the pull request or a release, is named by the last task, and its result is written when it has run.
- The task has a place for the results of its checks.
- The user can mark a task with `[pause]` in the second review, so that the agent stops after that task, as FR-005 describes. The task template shows where the marker goes.

### FR-005: Building all tasks without an approval before each task
When the user has approved the documents of FR-002, the agent builds all tasks of the repository in the order of `tasks.md`, without explaining each task and waiting for approval.

- When the user names one task, the agent builds only that task.
- The agent doesn't stop after a task for the user to confirm it, because the validation of FR-006 confirms it. When a task is marked with `[pause]`, the agent stops after it has validated and committed that task, reports the results of its checks, and waits until the user tells it to continue.
- The agent may merge tasks or change their order when the technical plan stays the same, and reports it. It then also updates the sentence about the order in the technical plan, so that the technical plan and the tasks stay the same.
- The agent may change code of an earlier task when a later task shows that it must change.

### FR-006: Validating each task
After the agent has built a task, it validates the task before it starts the next one.

- The agent runs the new tests and all existing tests, and reports a test as passed only if it actually ran.
- The agent runs the checks in `qa.md` of the acceptance criteria that the task names.
- The agent writes the result of each check under the task in `tasks.md`, including the checks that didn't run and why.
- When a check fails and the fix fits the task and the technical plan, the agent fixes it and runs the checks again.
- The agent ticks the task off only when its tests and checks pass.
- When a task names no acceptance criteria, such as in a `tasks.md` written before this change, the agent chooses the checks in `qa.md` that belong to the task's functional requirements, and says which ones it chose.

### FR-007: Committing each validated task
When a task has passed its tests and checks, the agent commits it on the change's branch in the repository, without asking the user. The user's approval of the documents of FR-002 includes the permission for these commits.

- The agent never commits a task whose tests or checks fail.
- The commit message is the task's title, which names the logical step, such as "Check the content of each file".
- The agent also commits the ticked-off task and the results of its checks in the store, on the change's branch, so that the store and the repository show the same progress.
- A fix to the code of an earlier task is a new commit. The agent doesn't change commits that already exist.
- The agent doesn't push. Creating the change's branch, pushing and opening the pull request still need the user's permission.

### FR-008: Stopping and asking the user
While it builds, the agent stops and asks the user only in these cases:

- A task can't be built without deviating from the technical plan.
- A check gives a different result than `qa.md` expects.
- A decision comes up that the technical plan and `tasks.md` don't make and that changes what is built, such as adding a dependency that they don't name.
- A test fails, and the agent can't find the cause or can't fix it within the task.
- An approved document contains a factual mistake that changes what the system must do.

A factual mistake in an approved document that doesn't change what the system must do, such as a wrong list of files, is fixed by the agent and reported.

### FR-009: Checking the whole change before the pull request
When all tasks of a repository are built, the agent runs every check in `qa.md` once more and reviews its own work with the points of stage 4, Review, before it asks to open the pull request.

- The agent fixes a finding of its own review when the fix fits the technical plan, and validates the fix as FR-006 describes. Otherwise it stops and asks, as FR-008 describes.
- The pull request lists the results of the tests and checks of each task, the deviations from the technical plan, the mistakes in documents that the agent fixed, and the findings of the agent's own review that remain.
- The user, or preferably someone who didn't build the change, still reviews the pull request in stage 4, Review.

### FR-010: Updating the description of the workflow
The README of the workflow describes the three reviews, the tasks as logical steps, the `[pause]` marker, the build without an approval before each task, the validation and the commit after each task, the cases in which the agent stops, and the check of the whole change before the pull request.

## Non-Functional Requirements

### NFR-001: Compatibility with changes in progress
A change whose documents were approved under the current workflow can be built with the new workflow without rewriting its documents, as FR-006 describes for tasks without acceptance criteria.

## Boundaries
- Asking before the agent creates a branch, pushes or opens a pull request stays as it is, because a push and a pull request are visible to others. Only the commits of FR-007 no longer need a question.
- The review changes only where it refers to the technical plan and the tasks. The sign-off stays as it is. Both get a new number, because the old step 4, Test, becomes the end of the build.
- The QA plan stays as it is: it validates the acceptance criteria. Whether the code meets the functional and non-functional requirements is judged by the reviewer in stage 4, Review.
- The documents of changes in the store that are already approved aren't changed.

## Constraints
- The workflow reaches repositories only through `install.sh`, so every change is made in the files that `install.sh` installs.
- The new instructions follow `writing.md`.

## Risks
- The agent builds more before the user sees the code, so a misunderstanding in the technical plan is found later, in the pull request. The validation after each task, the cases of FR-008 and the agent's own review limit this.
- The user reviews more code at once in the pull request, because the user no longer sees each task before it is built.
- An agent can read the cases of FR-008 too narrowly and continue when it should ask.
- A requirement that no acceptance criterion covers is only checked by the judgement of the reviewer. The specification should express what matters most as acceptance criteria.

## Open Issues
- None
