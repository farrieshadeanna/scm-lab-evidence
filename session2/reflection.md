# Session 2 Reflection
## What Went Smoothly
- Triggering and resolving the merge conflict in `session2/conflict-demo.md` on the CLI made the role of `<<<<<<<`, `=======`, and `>>>>>>>` markers concrete.
- Linking the pull request to the issue with `Closes #1` and merging with a merge commit kept the change history clear and automatically closed the issue.
## Friction Points & What I Learned
- **Terminal & line-ending details:** Working in Git Bash involved multi-line `cat << 'EOF'` input, Windows CRLF warnings, and keeping track of branch state (`main` vs. feature branches) before and after merging.
- **Solo PR review flow:** Reviewing my own pull request meant using the `Comment` review action rather than approving my own PR, and carefully checking my own diff against the issue's acceptance criteria.
## Improvements for Future Work
- Double-check issue numbers and URLs right as each step is completed so evidence is captured cleanly without backtracking.
- Keep branches short-lived and delete both remote and local feature branches promptly after merging.
