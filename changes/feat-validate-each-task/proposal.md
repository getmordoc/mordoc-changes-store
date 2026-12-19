# Validate each task instead of approving it

## Description
As a maintainer who uses the changes workflow, I want to review what and why, then how, and then the pull request, and let the agent build and validate each task in between, so that I spend my attention on the decisions and the results instead of on approvals that repeat what I already approved.

## Why
- The user approves each document on its own, and then each task before it is built. In `test-template-build`, one change of about 400 lines needed about 15 approvals, and most of them were a plain "yes".
- The explanation before a task mostly repeats `plan.md` and `tasks.md`, which the user already approved, and adds only details of the code that the user doesn't need to approve.
- The problems that mattered in `test-template-build`, such as the lockfile in the release workflow and the side navigation link that the build already rejects, came up while the agent built and checked the tasks, not in the approval before a task.
- A task names its functional requirements, but a check in `qa.md` names an acceptance criterion. Nothing links a task to the checks that prove it, so the agent has to work out which checks to run after which task.
- The checks of `qa.md` run only when all tasks are built, so a task that doesn't meet its acceptance criterion is found late.
- With fewer approvals, each one asks for a real decision, and short answers such as "yes" are less likely to be misread.

## What
- The user reviews what and why in one review: the proposal or problem, and the specification.
- The user reviews how in one review: the technical plan, and the QA plan and the tasks of each repository.
- The technical plan is a short overview for people: what happens in the whole change and in each repository, and the decisions that set the direction.
- The tasks hold the details. A task is a logical step in the implementation, and a change can have one task or several. Each task names the acceptance criteria whose checks prove it, and `tasks.md` has one section with the technical decisions.
- The QA plan validates the acceptance criteria. Whether the code meets the functional and non-functional requirements is judged in the review of the pull request.
- The agent builds all tasks of a repository without an approval before each task.
- After each task, the agent runs the tests and the checks that the task names, writes their results in `tasks.md`, and commits the task when they pass.
- The agent stops and asks only in defined cases, such as a deviation from the plan, a check with an unexpected result or a decision that the plan doesn't make.
- Before the pull request, the agent runs all checks again and reviews its own work. The user reviews the result in the pull request.
- Asking before the agent creates a branch, pushes or opens a pull request stays as it is.
