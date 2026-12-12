# Session 1 Reflection
## What I Learned
- Initialized a local Git repository, staged changes, and committed history cleanly on `main`.
- Used branches (`git switch -c`), inspected commit graphs (`git log --oneline --graph --all`), fast-forward merged back into `main`, and discarded an unstaged edit with `git restore`.
- Connected a local repository to GitHub (`origin`), pushed commits, and cloned into a separate folder to verify remote history.
## Key Git & GitHub Concepts
| Concept | Purpose | Example Command |
| :--- | :--- | :--- |
| Working directory & staging area | Edit files locally and select exact changes before recording a snapshot | `git status`, `git add README.md` |
| Commit & history graph | Save immutable snapshots and inspect branch/commit relationships | `git commit -m "..."`, `git log --oneline --graph --all` |
| Branching & merging | Isolate work on a branch and integrate changes into `main` | `git switch -c session1-notes`, `git merge session1-notes` |
| Undoing unstaged edits | Discard un-staged working-tree edits back to the last commit | `git restore README.md` | 
| Remote (`origin`) & clone | Sync local history with GitHub and download a copy elsewhere | `git push -u origin main`, `git clone <url>` |
