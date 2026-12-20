# Validate each task instead of approving it: Technical Plan

**Proposal:** [proposal.md](./proposal.md)
**Specification:** [spec.md](./spec.md)

## Overview
The changes workflow gets three moments for the user: a review of what and why, a review of how, and the review of the pull request. In between, the agent builds the tasks on its own, validates and commits each task, and stops only in defined cases. The technical plan becomes a short overview, and the tasks become logical steps that hold the implementation details and name the checks that prove them.

## mordoc-changes-workflow
The rules for the agent and the templates that the install script installs are rewritten. The workflow gets five stages, the same in the rules and in the README: specification, technical plan, build, review and sign-off. The old step 4, Test, becomes the end of the build. The install script and its test don't change, because they copy and compare the files without reading them. Repositories get the new rules when they run the install script again.

First the reviews and the documents change, and then the build, so that the rules for the build can refer to the new task format.

## Decisions
- **D-001:** The old step 4, Test, becomes the end of stage 3, Build, because the agent already checks each task while it builds. The workflow then has five stages, and the review and the sign-off become stages 4 and 5. Rejected: keeping six steps so that the numbers stay the same, because the README and the rules would then describe different stages.
- **D-002:** The new rules are checked by reading them and by a trial with the documents of `test-template-build`, because the rules are text that an agent follows, and a test that searches the text for words breaks when a sentence is rewritten.
- **D-003:** The rules and the README call the five parts of the workflow "stages", because one word for one thing keeps them consistent, and "stage" can't be confused with the logical steps of a task or the steps to reproduce a problem. Rejected: "steps".
