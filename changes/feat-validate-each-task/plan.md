# Validate each task instead of approving it: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Overview
The changes workflow gets three moments for the user: a review of what and why, a review of how, and the review of the pull request. In between, the agent builds the tasks on its own, validates and commits each task, and stops only in defined cases. The technical plan becomes a short overview, and the tasks become logical steps that hold the implementation details and name the checks that prove them.

## mordoc-changes-workflow
The rules for the agent and the templates that the install script installs are rewritten. The six steps of the workflow keep their names and numbers, so that existing references stay right, and the README describes the same steps for people. The install script and its test don't change, because they copy and compare the files without reading them. Repositories get the new rules when they run the install script again.

The agent writes the documents of a change for two reviews, first what and why, then how. The technical plan becomes a short overview for people, and the tasks become logical steps that hold the implementation details and name the checks that prove them. The agent then builds all tasks without asking before each one, validates and commits each task, stops only in the listed cases or after a task marked `[pause]`, and checks the whole change before it asks to open the pull request.

First the reviews and the documents change, and then the build, so that the rules for the build can refer to the new task format.

## Decisions
- **D-001:** The workflow keeps its six steps and changes what happens in steps 1 to 4, because the review in step 5 and the sign-off in step 6 stay the same, and other documents refer to the steps by number.
- **D-002:** The new rules are checked by reading them and by a trial with the documents of `test-template-build`, because the rules are text that an agent follows, and a test that searches the text for words breaks when a sentence is rewritten.
