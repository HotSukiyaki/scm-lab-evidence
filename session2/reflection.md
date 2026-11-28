# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
Issues establish a clear, documented reason for a change—including context, expected results, and acceptance criteria—before any code is edited. Pull requests then isolate the proposed solution on a separate branch so it can be reviewed and verified against those criteria before entering the main codebase. Linking them with a closing keyword like `Closes #1` creates a permanent traceability chain from the original request to the merged commit.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict in Part 4 occurred because `branch-a` and `branch-b` both branched off the same base commit and modified the exact same line in `session2/conflict-demo.md` differently, leaving Git unable to choose one automatically. Teams can reduce these conflicts by pulling updates from the default branch frequently and keeping feature branches small and short-lived. Clear task division so teammates do not edit the same lines of the same file at the same time also helps prevent conflicts.

## Q3. What would be lost if people merged straight into main without a pull request?
Merging directly into the main branch skips the review checkpoint that catches bugs, incomplete work, or accidental secrets before they reach the shared baseline. It also eliminates structured discussion and approval records, making it difficult to tell who verified a change or why it was made. Without pull requests, teams lose consistent quality control and clean traceability between issues and code changes.
