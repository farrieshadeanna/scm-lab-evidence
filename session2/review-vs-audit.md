# Change Review vs. Audit & Traceability
## Overview
Change review and audit/traceability serve complementary roles in Software Configuration Management (SCM): review focuses on the quality and correctness of the proposed change before integration, while auditability proves how, why, and by whom a change moved into the baseline.
## Comparison
| Dimension | Change / Pull Request Review | Audit & Change Control Traceability |
| :--- | :--- | :--- |
| **Primary Goal** | Catch defects, missing requirements, or unclear edits before merging | Prove an auditable trail from requirement/issue to merged baseline |
| **Timing** | Before or during PR integration (proactive) | Ongoing during workflow and checked after merge (verification/retrospective) |
| **Key Artifacts** | Line comments, review submission notes, follow-up commits | GitHub Issue, `Closes #<id>` link, branch name, PR history, merge commit, `git log` |
| **Main Question Answered** | "Is this change accurate, clear, and complete?" | "Why was this change made, was it reviewed, and what exact commits entered `main`?" |
## Practical Takeaway
Working solo on a PR still benefits from a structured review pass (checking acceptance criteria line by line) and strict issue-to-PR linkage (`Closes #1`), though independent two-person review provides stronger separation of duties in team settings.
