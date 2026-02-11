## Git Best Practices

---

### Commit Guidelines

**Commit often, commit small:**
- Each commit should represent a single logical change
- Easier to review, revert, and understand history
- Do not commit unrelated changes together

**Write good commit messages:**

```
feat: add user authentication

- Implement JWT token generation
- Add login and signup endpoints
- Add password hashing with bcrypt
```

Structure:
- First line: summary (50 chars max, imperative mood)
- Blank line
- Body: explain what and why (wrap at 72 chars)

Common prefixes:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `refactor:` - Code restructuring
- `test:` - Adding tests
- `chore:` - Maintenance tasks

---

### Branching Strategy

**Main branches:**
- `main` or `master` - Production-ready code
- `develop` - Integration branch for features

**Supporting branches:**
- `feature/*` - New features (branch from develop)
- `bugfix/*` or `fix/*` - Bug fixes
- `hotfix/*` - Urgent production fixes (branch from main)
- `release/*` - Release preparation

**Naming:**
```
feature/user-authentication
fix/login-error-message
hotfix/critical-security-patch
```

---

### Workflow

**Before starting work:**
```bash
git checkout main
git pull origin main
git checkout -b feature/my-feature
```

**During development:**
```bash
git add -p  # Review changes before staging
git commit -m "feat: implement validation"
```

**Before pushing:**
```bash
git fetch origin
git rebase origin/main  # Keep linear history
git push origin feature/my-feature
```

**After merge:**
```bash
git checkout main
git pull origin main
git branch -d feature/my-feature  # Delete local branch
git push origin --delete feature/my-feature  # Delete remote
```

---

### Keeping History Clean

**Rebase for feature branches:**
```bash
git checkout feature/my-feature
git rebase main
```

**Squash commits before merge:**
```bash
git rebase -i HEAD~5  # Combine last 5 commits
```

**Never rebase public branches:**
- Do not rebase main or develop
- Only rebase your personal feature branches

---

### Common Rebase Scenarios

**Scenario 1: Someone pushed to main while you were working**

You have uncommitted changes, main is ahead:

```bash
# 1. Stash your work
git stash push -m "feature xyz in progress"

# 2. Update main
git checkout main
git pull origin main

# 3. Go back to your branch and rebase
git checkout feature/my-feature
git rebase main

# 4. Restore your work
git stash pop

# 5. Handle any conflicts if stashed changes conflict with new main
# Edit files, git add ., continue
```

**Scenario 2: Your feature branch is behind main**

You have committed changes, want to update branch:

```bash
# 1. Save uncommitted work if any
git status
# If dirty:
git stash push -m "wip"

# 2. Fetch latest
git checkout main
git pull origin main

# 3. Rebase your branch
git checkout feature/my-feature
git rebase main

# 4. Restore stashed work
git stash pop
```

**When to stash vs commit:**
- **Stash** - Work is messy, not ready for commit, just need to save temporarily
- **Commit** - Work is logically complete, even if not perfect (you can amend later)

**General rule:** If you have meaningful progress, commit it with `git add . && git commit -m "wip: progress on feature"` before rebasing. Stash is for truly temporary state.

**Step 2: Fetch latest changes**
```bash
git checkout main
git pull origin main
```

**Step 3: Start rebase**
```bash
git checkout feature/my-feature
git rebase main
```

**What happens during rebase:**
- Git temporarily removes your feature commits
- Moves your branch tip to latest main
- Re-applies your commits one by one

**Step 1: Handle conflicts (if any)**

If you see:
```
CONFLICT (content): Merge conflict in src/file.ts
Resolve all conflicts manually, mark them as resolved with
git add/rm <conflicted-file>, then run "git rebase --continue".
```

Do this:
```bash
# 1. Open conflicted files and resolve conflicts
# 2. Stage resolved files
git add src/file.ts

# 3. Continue rebase
git rebase --continue
```

If you get stuck:
```bash
git rebase --abort  # Cancel rebase, go back to before
```

**Step 2: Push (requires force)**
```bash
git push origin feature/my-feature --force-with-lease
```

Use `--force-with-lease` not `--force` - it fails if someone else pushed to your branch.

---

### What NOT to Rebase (Ever)

**Never rebase these:**

| Branch | Why |
|--------|-----|
| `main` or `master` | Everyone bases work on this. Rewriting it breaks everyone's local copy. |
| `develop` | Team integration branch. Same problem as main. |
| Any branch others work on | If someone else has pulled your branch, rebasing creates duplicate commits for them. |
| Commits already pushed to shared repo | Once pushed, treat as immutable. Others may have based work on it. |

**The golden rule:**
Only rebase branches that exist only on your local machine, or you are 100% certain no one else has pulled.

---

### Rebase vs Merge - When to Use Each

**Use rebase when:**
- Updating your personal feature branch with latest main
- Cleaning up local commits before pushing
- You want linear history

**Use merge when:**
- Combining completed feature into main
- Working on shared branches with team
- You want to preserve exact history

---

### Interactive Rebase (Clean Up Commits)

Before merging, clean up messy commit history:

```bash
git checkout feature/my-feature
git rebase -i main
```

This opens editor with:
```
pick abc1234 Initial commit
pick def5678 WIP
pick ghi9012 Fix bug
pick jkl3456 Add tests
```

Change to:
```
pick abc1234 Initial commit
squash def5678 WIP
fixup ghi9012 Fix bug  # combines with previous, discards message
pick jkl3456 Add tests
```

Save and exit. Git will:
- Keep first commit
- Combine WIP into first commit
- Silently combine bug fix (no extra commit message)
- Keep tests as separate commit

Result: Clean, logical commits.

**Commands in interactive rebase:**
- `pick` - Keep commit as is
- `reword` - Keep commit, edit message
- `squash` - Combine with previous, edit combined message
- `fixup` - Combine with previous, discard this message
- `drop` - Remove commit
- `reorder` - Just move lines around

---

### Quick Reference

```bash
# Basic rebase
git rebase main

# Interactive rebase (last 5 commits)
git rebase -i HEAD~5

# Continue after resolving conflicts
git rebase --continue

# Skip current commit
git rebase --skip

# Abort rebase
git rebase --abort

# Push after rebase
git push --force-with-lease
```

---

### Why Rebase and Squash?

**Rebase feature branches:**

Without rebase, merging creates "merge commits" and a messy history:
```
*   Merge branch 'feature/login' into main
|\
| * Fix typo
| * Add validation
| * Merge main into feature/login
|/|
* | Another main commit
| * Add login form
|/
* Initial commit
```

With rebase, history stays linear:
```
* Add validation
* Fix typo
* Add login form
* Another main commit
* Initial commit
```

Benefits:
- Clean, readable history that looks like a straight line
- Easier to `git bisect` when finding bugs
- Easier to read `git log`
- No meaningless "merge branch into..." commits

**Squash commits:**

During development, you might have many small commits:
```
* Fix typo
* WIP - debugging
* Add login test
* Add login form
* Fix bug in validation
* Add validation
* Initial login commit
```

After squash, merged as one logical change:
```
* feat: implement user login
```

Benefits:
- Each commit in main represents a complete feature/fix
- No "WIP" or "fix typo" noise in main history
- Easier to revert entire features if needed
- Main history tells a clear story

Trade-off:
- You lose granular commit history (kept in PR, but not in main)
- Some prefer keeping full history for audit purposes

---

### Code Review

**Before creating pull request:**
- Self-review your changes
- Ensure tests pass
- Rebase on latest main
- Write clear PR description

**PR description should include:**
- What changed
- Why it changed
- How to test
- Screenshots for UI changes

**After approval:**
- Use "Squash and merge" for feature branches
- Use "Rebase and merge" for clean commits
- Delete branch after merge

---

### Handling Mistakes

**Undo last commit (keep changes):**
```bash
git reset --soft HEAD~1
```

**Undo last commit (discard changes):**
```bash
git reset --hard HEAD~1
```

**Amend last commit:**
```bash
git add .
git commit --amend --no-edit
```

**Revert pushed commit:**
```bash
git revert <commit-hash>
git push origin main
```

---

### Useful Commands

**See what changed:**
```bash
git status
git diff  # Unstaged changes
git diff --staged  # Staged changes
git log --oneline --graph  # Visual history
```

**Stash temporary changes:**
```bash
git stash push -m "work in progress"
git stash list
git stash pop  # Apply and remove
```

**Find commits:**
```bash
git log --grep="fix"  # Search commit messages
git blame <file>  # Who changed which line
git log -p <file>  # History of specific file
```

---

### Configuration

**Set identity:**
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

**Useful aliases:**
```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --decorate"
```

**Default branch naming:**
```bash
git config --global init.defaultBranch main
```

---

### Security

**Never commit:**
- Passwords or API keys
- `.env` files with secrets
- Private keys
- Large binary files

**Use .gitignore:**
```
node_modules/
.env
.env.local
*.log
dist/
build/
.DS_Store
```

**If you commit secrets:**
1. Rotate the secret immediately
2. Use `git filter-repo` or BFG to remove from history
3. Do not just delete in new commit (remains in history)

---

### Team Collaboration

**Pull before push:**
```bash
git pull --rebase origin main
git push origin main
```

**Resolve merge conflicts:**
```bash
git status  # See conflicted files
# Edit files to resolve
git add .
git rebase --continue
```

**Communicate:**
- Notify team before force pushing
- Use meaningful branch names
- Keep PRs small and focused
- Respond to review comments promptly
