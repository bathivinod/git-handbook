# 🔀 Create a new branch locally and push changes to GitHub

**Single-topic guide:** Create a new Git branch in your local repository, make changes, commit them, and push the branch to GitHub.

← [**Git Handbook**](README.md) — back to all guides

---

## 📑 Table of contents

1. [Why branching matters](#why-branching-matters)
2. [Prerequisites](#prerequisites)
3. [Two ways to create a branch](#two-ways-to-create-a-branch) — includes [step-by-step: empty branch → commit → push](#step-by-step-create-an-empty-branch-add-code-commit-and-push-to-github)
4. [Step-by-step workflow](#step-by-step-workflow)
5. [Real-world examples](#real-world-examples)
6. [Best practices](#best-practices)
7. [FAQ and troubleshooting](#faq-and-troubleshooting)

---

## 🌿 Why branching matters

Branching lets you work on features, fixes, or experiments **without changing the main codebase**. Each branch is an independent line of development. You can:

- **🔒 Isolate work** — Develop a feature on its own branch; the main branch stays stable.
- **👥 Collaborate safely** — Multiple people can work on different branches and merge when ready.
- **🧪 Experiment** — Try ideas and discard the branch if you don’t need them.
- **👀 Review before merge** — Use pull requests on GitHub to review and discuss changes before they reach `main` or `develop`.

Understanding how to create branches, commit, and push is essential for any developer using Git and GitHub.

---

## ✅ Prerequisites

Before following this guide, ensure you have:

| Requirement | Description |
|-------------|-------------|
| **Git** | Installed and configured on your machine. Check with `git --version`. |
| **GitHub account** | A [GitHub](https://github.com) account to host your repository. |
| **Repository access** | Either a repo you own or one you have push access to (clone or already linked locally). |
| **Remote configured** | Your local repo has a remote named `origin` pointing to GitHub. Verify with `git remote -v`. |

💡 This guide uses the modern **`git switch`** command (Git 2.23+) for changing and creating branches. It replaces the overloaded `git checkout` for branch operations: use `git switch <branch>` to change branches and `git switch -c <branch>` to create and switch in one step.

---

## 🔀 Two ways to create a branch

It helps to be clear about what you want:

| Scenario | What you get | When to use |
|----------|--------------|-------------|
| **1. 📂 From an existing branch (HEAD)** | New branch with the **same code and history** as the branch you're on. | Almost always: new features, fixes, docs — you want to build on current code. |
| **2. 📭 Empty branch (orphan)** | New branch with **no parent commit** — no files, no shared history. | Fresh start: new docs site, GitHub Pages, or a separate root commit. |

---

### 1️⃣ New branch from an existing branch (same code as HEAD)

You want the new branch to **start with the same commits and files** as `main`, `develop`, or whatever branch you're on.

**📌 Steps:**

1. Switch to the branch that has the code you want (e.g. `main` or `develop`).
2. Create and switch to the new branch. The new branch points to the **same commit** as the current branch.

---

```bash
git switch main
git pull origin main
git switch -c feature/my-feature
```

This **creates a new branch** and makes it point to the same commit as `main`, so `feature/my-feature` starts with the **same code and history** as `main`. Any new commits you make exist only on this branch until you merge.

**📌 Summary:** `git switch -c new-branch` (when you're on some branch) → new branch with that branch's code and history.

---

### 2️⃣ New branch with no history (empty / orphan branch)

You want a branch that **does not share history** with any other branch — no files, no parent commit. Everything you add will be the first commit on that branch.

**⌨️ Command:**

```bash
git switch --orphan new-branch-name
```

**What happens:**

- Git creates a new branch name but **does not copy any commit**. There is no parent.
- Your **working tree still shows the files** from the branch you were on (e.g. `main`). They are untracked on the new branch until you add and commit.
- To get a truly "empty" branch: remove everything from the index, then make the first commit.

**📝 Example — new branch with no files (clean slate):**

```bash
git switch main
git switch --orphan empty-branch
git rm -rf .          # Remove all tracked files from index (and working tree)
# Or, to keep files on disk but start with no commits: git rm -rf --cached .
git commit -m "Initial commit (empty root)"
```

Now `empty-branch` has one commit and no history from `main`. Push it when ready:

```bash
git push -u origin empty-branch
```

**💡 When to use:** New GitHub Pages branch, a separate docs root, or any case where you want a branch with its own root commit and no shared history.

---

### 📋 Step-by-step: Create an empty branch, add code, commit, and push to GitHub

Follow these steps when you want a branch with no shared history, then add your own code and push.

**1️⃣ Create an orphan branch (no parent commit).**

```bash
git switch --orphan gh-pages
```

Your working tree still shows the files from the branch you were on, but they are untracked on this new branch. The branch has no commits yet.

**2️⃣ Clear the index and working tree (start empty).**

```bash
git rm -rf .
```

**3️⃣ Add your content and commit.**

Example — a simple GitHub Pages root:

```bash
echo "GitHub Pages site" > index.html
git add .
git commit -m "Initial gh-pages commit"
```

This is the root commit of `gh-pages`; it has no history from `main` or any other branch.

**4️⃣ Push the branch to GitHub.**

```bash
git push -u origin gh-pages
```

The `-u` flag sets upstream tracking. After this, you can use `git push` from this branch without extra arguments.

**5️⃣ (Optional) Add more commits and push.**

Make more changes, then:

```bash
git add .
git commit -m "Your message"
git push
```

**📌 Complete example (copy-paste):**

```bash
git switch --orphan gh-pages
git rm -rf .
echo "GitHub Pages site" > index.html
git add .
git commit -m "Initial gh-pages commit"
git push -u origin gh-pages
```

---

## 📝 Step-by-step workflow

The steps below assume **scenario 1**: you're creating a new branch that starts with the same code as an existing branch (e.g. `main` or `develop`). For an empty/orphan branch, use [the orphan steps above](#2-new-branch-with-no-history-empty--orphan-branch).

### 1️⃣ Ensure you're on the right base branch

Start from the branch you want to branch *from* (often `main` or `develop`).

```bash
git switch main
```

Or, if your team uses `develop`:

```bash
git switch develop
```

**💡 Why it matters:** Your new branch will be created from the current branch. Starting from an up-to-date base avoids merge conflicts later.

---

### 2️⃣ Update the base branch (recommended)

Pull the latest changes so your new branch is based on current code.

```bash
git pull origin main
```

(Use `develop` instead of `main` if that’s your base.)

**💡 Why it matters:** Reduces "your branch is behind" issues and merge conflicts when you push.

---

### 3️⃣ Create a new branch

Create and switch to the new branch in one step:

```bash
git switch -c your-branch-name
```

Or, in two steps:

```bash
git branch your-branch-name
git switch your-branch-name
```

**📌 What the commands do:**

| Command | Purpose |
|--------|---------|
| `git switch -c <name>` | Creates a new branch and switches to it. |
| `git branch <name>` | Creates a branch but does not switch to it. |
| `git switch <name>` | Switches to an existing branch. |

✔ Verify you're on the new branch:

```bash
git branch
```

The current branch has an asterisk (`*`) next to it.

---

### 4️⃣ Make your changes

Edit, add, or delete files as needed. When ready to save your work in Git, **stage** the changes.

**Stage specific files:**

```bash
git add path/to/file1 path/to/file2
```

**Stage all changed files:**

```bash
git add .
```

**📌 What it does:** `git add` moves changes from your working directory into the **staging area** (index). Only staged changes are included in the next commit.

✔ Check what is staged:

```bash
git status
```

---

### 5️⃣ Commit your changes

Create a commit with a clear message:

```bash
git commit -m "Your descriptive commit message"
```

**💡 Why it matters:** A good commit message helps your team (and future you) understand what changed and why. Commit messages are part of the project history.

---

### 6️⃣ Push the branch to GitHub

The first time you push this branch, set the upstream so future `git push` and `git pull` work without extra arguments:

```bash
git push -u origin your-branch-name
```

After the upstream is set, you can use:

```bash
git push
```

**📌 What the commands do:**

| Command | Purpose |
|--------|---------|
| `git push -u origin <branch>` | Pushes the branch to GitHub and sets it to track the remote branch. |
| `git push` | Pushes the current branch to its upstream (after `-u` has been used once). |

---

### 7️⃣ Open a pull request (optional but typical)

On GitHub:

1. Go to your repository.
2. You’ll often see a banner: **“your-branch-name had recent pushes”** with a **Compare & pull request** button.
3. Click it, add a title and description, then create the pull request.

This lets others review your changes before they’re merged into the base branch.

---

## 💡 Real-world examples

### 🌿 Branch names

| Scenario | Example branch name |
|----------|---------------------|
| New feature | `feature/user-login` or `feature/add-dark-mode` |
| Bug fix | `fix/login-timeout` or `bugfix/issue-42` |
| Documentation | `docs/api-readme` or `docs/update-setup-guide` |
| Experiment / spike | `spike/new-cache-layer` or `experiment/redis-migration` |

### ✏️ Commit messages

| Type | Example |
|------|---------|
| Feature | `Add user login with email and password` |
| Bug fix | `Fix timeout on login when server is slow` |
| Docs | `Update API section in README` |
| Refactor | `Extract auth logic into AuthService` |

---

## ✨ Best practices

### 🌿 Branch naming

- **Lowercase + hyphens** — `feature/my-feature`, not `Feature/MyFeature`.
- **Use a prefix** — `feature/`, `fix/`, `docs/`, `refactor/`, etc., to match your workflow.
- **Short but descriptive** — `fix/login-redirect` is better than `fix`.

### 📝 Commits

- **One logical change per commit** — Easier to review and revert if needed.
- **Write clear messages** — Start with a verb in present tense: “Add …”, “Fix …”, “Update …”.
- **Reference issues** when your team uses them: `Fix login timeout (fixes #42)`.

### 🔄 Workflow

- **Branch from the correct base** — Usually `main` or `develop`; follow your team’s convention.
- **Pull before you branch** — Keeps the base up to date.
- **Push often** — Backs up your work and makes collaboration easier.
- **Delete branches after merge** — Keeps the repo tidy (GitHub can do this when merging a PR).

---

## ❓ FAQ and troubleshooting

### 🔀 "I'm on the wrong branch. How do I switch?"

```bash
git switch correct-branch-name
```

If you have uncommitted changes, Git may refuse to switch. Either commit them, stash them (`git stash`), or discard them (only if you’re sure).

---

### ⚠️ "I get 'failed to push some refs' or 'updates were rejected'"

Your local branch is behind the remote. Someone else pushed to the same branch, or the base branch moved. Update and push:

```bash
git pull origin your-branch-name
# Resolve any merge conflicts if they appear
git push origin your-branch-name
```

If you’re told to integrate remote changes first, do the `git pull` (or `git pull --rebase` if your team uses rebase), then push again.

---

### 🔐 "I get 'permission denied' or 'Authentication failed'"

- **HTTPS:** Ensure your GitHub username and password/token are correct. GitHub no longer accepts account passwords for Git; use a [personal access token](https://github.com/settings/tokens).
- **SSH:** Ensure your SSH key is added to your GitHub account and the remote URL is SSH (e.g. `git@github.com:user/repo.git`).

---

### 🔀 "I created a branch but I'm still on the old one"

You created the branch but didn’t switch. Switch to it:

```bash
git switch your-branch-name
```

---

### 🤔 "What's the difference between a branch with existing code vs empty code?"

- **Same code as an existing branch:** Use `git switch -c new-branch` while on the branch you want to copy (e.g. `main`). The new branch starts with that branch's HEAD and history. See [New branch from an existing branch](#1-new-branch-from-an-existing-branch-same-code-as-head).
- **Empty branch (no shared history):** Use `git switch --orphan new-branch`. The new branch has no parent commit; you can then `git rm -rf .` and commit to get a clean root. See [New branch with no history](#2-new-branch-with-no-history-empty--orphan-branch).

---

### 😅 "I committed to main by mistake"

If you haven’t pushed:

1. Create the correct branch from current state (so it has your commit):
   ```bash
   git branch your-feature-branch
   ```
2. Reset `main` to match the remote:
   ```bash
   git switch main
   git reset --hard origin/main
   ```
3. Switch to your branch and continue:
   ```bash
   git switch your-feature-branch
   ```

If you already pushed to `main`, you may need to revert the commit or coordinate with your team. Prefer branching first to avoid this.

---

### 👀 "How do I see all branches (local and remote)?"

```bash
git branch -a
```

Local branches are listed; remote branches appear in red (e.g. `remotes/origin/feature-x`).

---

### 🗑️ "How do I delete a branch?"

**Locally:**

```bash
git branch -d branch-name
```

Use `-D` to force delete (e.g. if it’s not merged).

**On GitHub:**  
Delete via the repository’s Branches page, or the branch is often deleted when the pull request is merged (if “Delete branch” is chosen).

---

## 📋 Quick reference

| Goal | Command |
|------|---------|
| Create and switch to new branch | `git switch -c branch-name` |
| Switch to existing branch | `git switch branch-name` |
| Stage all changes | `git add .` |
| Commit | `git commit -m "Message"` |
| First push (set upstream) | `git push -u origin branch-name` |
| Later pushes | `git push` |
| Update from remote | `git pull origin branch-name` |
| List branches | `git branch` or `git branch -a` |

---

**✅ Done.** You can create branches locally, commit changes, and push them to GitHub with confidence. For getting a brand-new project onto GitHub, see [Push local project to GitHub (develop branch)](git-initialization-guide.md).
