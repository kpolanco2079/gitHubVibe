# Tutorial Transcript: 2 - Git and GitHub Setup (You Explain, I Do)

> Introduction: In this video, we set up Git and GitHub from zero in a brand-new project folder.
> Scope: account creation, Git install, identity config, first repo init, first push, and verification checks beginners can trust.

---

## On-Screen Title

"2. Git and GitHub Setup"

---

## You Explain / I Do Script

### [0:00 - 0:12] Explain

> We will start with no project, create one, connect it to GitHub, and verify the sync in a way that is repeatable for every beginner.

### [0:12 - 1:10] I Do - Create GitHub account (required first)

1. Open https://github.com/signup in the browser.
2. Enter your email, create a password, and choose a username.
3. Complete the verification step from GitHub.
4. Finish onboarding and confirm your profile page loads.
5. Open account settings and enable two-factor authentication.

Line-by-line notes:

1. You need a real GitHub account before terminal login can work.
2. Your username will be part of your public profile URL.
3. Verification proves account ownership.
4. 2FA is strongly recommended before you start pushing code.

**Side note (terminology):** Authentication proves identity. Authorization controls what actions that identity can perform.

Research terms

- github signup
- github account verification
- github two-factor authentication

Prompt examples (AI chat)

- "Walk me through creating a GitHub account step by step."
- "What should I verify right after GitHub signup?"
- "Explain 2FA setup on GitHub in beginner terms."

### [1:10 - 2:10] I Do

```bash
winget install --id Git.Git -e --source winget
git --version
git config --global user.name "Kenis Polanco"
git config --global user.email "kenis.polanco@gmail.com"
git config --global init.defaultBranch main
git config --global core.autocrlf true
git config --global --list
```

Line-by-line notes:

1. Install Git from a trusted Windows source.
2. Confirm Git is available in terminal.
3. Set your global author name for commits.
4. Set your global author email (preferably same as GitHub email).
5. Make `main` the default branch for new repositories.
6. Normalize line endings on Windows.
7. Verify all values are saved.

**Side note (terminology):** Global Git config applies machine-wide. Repository config applies only to one project and overrides global values.

Research terms

- git config global
- git user.name user.email
- git core.autocrlf windows

Prompt examples (AI chat)

- "Explain what `git config --global user.name` does."
- "How do I verify my Git global config is saved correctly?"
- "What does `core.autocrlf` do on Windows?"

### [2:10 - 3:40] I Do - Save and verify

```bash
winget install --id GitHub.cli -e --source winget
gh --version
gh auth login
mkdir my-first-project
cd my-first-project
git init
git branch -M main
echo "# My First Project" > README.md
git add .
git commit -m "Initial commit"
gh repo create my-first-project --public --source=. --remote=origin --push
git status -sb
git log --oneline --decorate -n 3
```

Verification checklist

1. Confirm `gh auth login` succeeds and returns to terminal without error.
2. Confirm `git init` creates a new repository in your folder.
3. Confirm first commit is created successfully.
4. Confirm repo creation command pushes to GitHub.
5. Confirm `git status -sb` shows `main...origin/main` with no ahead/behind marker.
6. Confirm latest commit SHA appears in both local log and GitHub repo page.

Console examples (DevTools Console)

```bash
# After initial commit, before push (example)
## main

# After create+push (example)
## main...origin/main

# Proof commands
git status -sb
git log --oneline --decorate -n 3
```

Console line-by-line notes

1. `## main` means the branch exists locally.
2. `## main...origin/main` with no markers means local and remote are aligned.
3. Decorated log confirms branch pointers and latest commit history.

Prompt examples (AI chat)

- "Check if my branch is synced with origin/main based on this status output."
- "What does `[ahead 1]` mean and how do I fix it?"
- "Give me a quick commit and push sanity-check checklist."

### [3:40 - 3:55] Explain

> If you can see `main...origin/main` clean and your README on GitHub, your beginner setup is complete and ready for daily commits.

---

## On-Screen Text Overlays (one per beat)

1. "Create and secure your GitHub account"
2. "Install Git and configure identity"
3. "Install GitHub CLI and authenticate"
4. "Create a brand-new local project"
5. "Initialize Git and make first commit"
6. "Create remote repo and push"
7. "Verify local and remote are synced"

---

## Key Concepts (one-liners)

- Git: local version control for your project history.
- GitHub: remote hosting for repositories and collaboration.
- Global config: machine-wide defaults for author identity.
- Repository initialization: turning a plain folder into a Git repo.
- Remote origin: linked GitHub repository for push and pull.
- Initial commit: first tracked snapshot in project history.
- Sync success: local `main` and `origin/main` point to the same state.
