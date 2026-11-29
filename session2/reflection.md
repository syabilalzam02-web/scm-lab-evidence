# Session 2 Reflection

## Q1: How do Issues and pull requests together support change control?
Issues establish the documented justification, scope, and acceptance criteria before any files are altered, ensuring every modification has an approved reason. Pull requests then provide an isolated channel to propose, inspect, and discuss the exact line-by-line changes before they reach the main branch. Linking them with closing keywords such as `Closes #2` creates an auditable trail connecting the original request, peer review, and final merge commit.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict in Part 4 occurred because both `branch-a` and `branch-b` branched off the same base commit and modified the exact same line in `session2/conflict-demo.md` with incompatible values (`staging` versus `production`). Since Git cannot automatically determine which value is authoritative, it paused the merge for human resolution. A team can reduce such conflicts by pulling updates from `main` frequently, keeping feature branches small and short-lived, and coordinating task ownership across shared configuration files.

## Q3: What would be lost if people merged straight into main without a pull request?
Merging directly into `main` without a pull request would eliminate pre-merge peer review, making it easy for bugs, formatting errors, or accidental secrets to enter the baseline unnoticed. It would also break traceability between a change and its driving Issue, leaving maintainers without context on why a commit was introduced. Over time, unreviewed direct pushes increase integration conflicts and destabilize the shared codebase.
