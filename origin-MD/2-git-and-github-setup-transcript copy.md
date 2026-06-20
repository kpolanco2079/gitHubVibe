# Tutorial Transcript: 2 - Git and GitHub Setup (You Explain, I Do)

> Introduction: In this video, we install Git, connect GitHub, and configure a clean default workflow for daily commits.
> Scope: Windows setup, identity config, auth check, first commit flow, and sync verification using ahead/behind status.

---

## On-Screen Title

"2. Git and GitHub Setup"

---

## You Explain / I Do Script

### [0:00 - 0:12] Explain

> We are setting up Git and GitHub once, then validating with deterministic checks so every future push is predictable.

### [0:12 - 1:05] I Do - Create GitHub account (required first)

1. Open https://github.com/signup in the browser.
2. Enter a valid email you can access now.
3. Create a strong password and store it in your password manager.
4. Choose a GitHub username you want visible on commits and profile URL.
5. Complete the email verification code when GitHub prompts.
6. Finish onboarding, then confirm you can open your profile page.
7. In GitHub settings, enable two-factor authentication for account security.

Line-by-line notes:

1. Signup must be completed before terminal authentication can succeed.
2. Use the same email you plan to use in git config when possible.
3. Username becomes part of your public GitHub identity.
4. Verification step proves account ownership and unlocks full access.
5. Two-factor auth reduces account takeover risk.

**Side note (terminology):** Authentication is proving who you are. Authorization is what that identity is allowed to do.

Research terms

- github signup verification
- github two-factor authentication setup
- github username best practices

### [1:05 - 2:00] I Do

```bash
winget install --id Git.Git -e --source winget
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global core.autocrlf true
git config --global --list
```

Line-by-line notes:

1. Install Git from the official Windows package source.
2. Confirm Git is available in PATH.
   - **How it works:** This command asks the shell to run the `git` executable with the `--version` flag, which prints the installed Git version string and exits. If the shell prints a version, Git was installed and the operating system can find it via the `PATH` environment variable. If it errors with "not recognized," either Git is not installed or the current terminal session hasn't picked up the updated `PATH` yet.
   - **In `2-git-and-github-setup-transcript.md`:**

   ```bash
   git --version                                # intent: prove Git executable is installed and resolvable on PATH
   where.exe git                                # intent: show which git.exe the shell will run (Windows)
   ```

   - **Used like this on `portfolio-cleanroom-workspace`:**

   ```bash
   cd C:\program__exe\vibe-coding-upwards\portfolio-cleanroom-workspace
   git --version                                # confirm Git is callable inside the project folder
   git status -sb                               # only meaningful once git --version succeeds
   ```

   - **Why (this choice)?** Running `git --version` is the cheapest, side-effect-free way to verify a fresh install before any config or repo command. It fails fast if `PATH` is broken, which prevents confusing downstream errors like "git is not recognized" during `git config` or `git status`.
   - **Side note (terminology):** `PATH` is an ordered list of directories the shell searches when you type a command name. "On PATH" means at least one directory in that list contains a matching executable.
   - **Side note (shell session):** A new Git install only becomes visible to terminals opened *after* the installer updates `PATH`. If `git --version` fails immediately after install, close and reopen the terminal before debugging further.
   - **Phrasing on camera (`git --version`):**

   | Phrasing | Verdict |
   | --- | --- |
   | "We're invoking the `git` executable with the `--version` flag to print the installed version string." | ✅ Spec-accurate |
   | "This is our install verification step — proves Git is resolvable on PATH before any config runs." | ✅ Design-system / role-based language |
   | "Think of this as tapping Git on the shoulder to make sure it answers." | ✅ Viewer-friendly metaphor / intent-driven language |
   | "This installs Git." | ⚠️ Incorrect: installation happened in the previous `winget` line; this only reads the version. |
   | "This connects Git to GitHub." | ⚠️ Misleading: no network call, no auth — purely a local executable check. |

   > Note: A successful `git --version` only proves the Git binary is reachable. It does not validate `user.name`, `user.email`, credentials, or any repository state — those are separate verification steps below.
3. Set commit author name used in history.
   - **How it works:** This command writes your display name into Git's global configuration file, so new commits use that identity by default. It affects author metadata, not your GitHub password or account login. Think of it as your commit signature label.
   - **In `2-git-and-github-setup-transcript.md`:**

   ```bash
   git config --global user.name "Your Name"   # intent: set machine-wide commit author display name
   git config --global --list                    # intent: verify the value was saved correctly
   ```

   - **Used like this on `portfolio-cleanroom-workspace`:**

   ```bash
   cd C:\program__exe\vibe-coding-upwards\portfolio-cleanroom-workspace
   git add .
   git commit -m "Add Git/GitHub setup transcript"
   git log --oneline --decorate -n 1
   ```

   - **Why (this choice)?** Setting `user.name` globally once is faster and more consistent than repeating identity setup in every repo. It reduces accidental author mismatch and keeps commit history readable across all projects on your machine.
   - **Side note (terminology):** `author` is who originally made the change. `committer` is who actually created the commit object. In most solo workflows they are the same person.
   - **Phrasing on camera (`user.name`):**

   | Phrasing | Verdict |
   | --- | --- |
   | "This sets Git's global `user.name` config key for commit author metadata." | ✅ Spec-accurate |
   | "We're defining the default author label this workstation stamps on commits." | ✅ Design-system / role-based language |
   | "Think of this as putting your name tag on every commit from this machine." | ✅ Viewer-friendly metaphor / intent-driven language |
   | "This links Git directly to your GitHub account login." | ⚠️ Misleading: login/auth is separate from commit metadata |
   | "This changes the repository branch owner." | ⚠️ Incorrect concept: branch ownership is unrelated |

   > Note: `git config --global user.name` does not authenticate you to GitHub; `gh auth login` or credential setup handles authentication.
4. Set commit author email that should match GitHub.
5. Make new repos default to the main branch name.
6. Keep pull behavior merge-based for beginner-friendly conflict flow.
7. Normalize line endings for Windows workstations.
8. Print all global config values for proof.

**Side note (terminology):** Global config applies to your whole machine. Local config applies only inside one repository and overrides global when both exist.

Research terms

- git global vs local config
- git core.autocrlf windows
- git pull merge vs rebase

### [2:00 - 3:20] I Do - Save and verify

```bash
winget install --id GitHub.cli -e --source winget
gh --version
gh auth login
cd C:\program__exe\vibe-coding-upwards\portfolio-cleanroom-workspace
git status -sb
git log --oneline --decorate -n 5
git add .
git commit -m "Add Git/GitHub setup transcript"
git status -sb
git push -u origin main
git status -sb
git log --oneline --decorate -n 5
```

Verification checklist

1. Confirm gh installs and opens GitHub auth flow.
2. Confirm repository path is correct before staging.
3. Confirm commit succeeds with a new SHA.
4. Confirm push completes without rejection.
5. Confirm no ahead/behind marker remains after push.
6. Confirm HEAD and origin/main point to the same commit.

Console examples (DevTools Console)

```bash
# Before push (example)
## main...origin/main [ahead 3]

# After push (example)
## main...origin/main

# Fast branch + commit proof
git status -sb
git log --oneline --decorate -n 5
```

Console line-by-line notes

1. Ahead marker means local commits exist but are not on remote yet.
2. Empty ahead/behind marker means local and remote are aligned.
3. Decorated log proves whether HEAD and origin/main share the same SHA.

### [3:20 - 3:35] Explain

> If status shows main...origin/main with no markers, your sync is done and your GitHub history is now the source of truth.

---

## On-Screen Text Overlays (one per beat)

1. "Create GitHub account first"
2. "Install Git and verify version"
3. "Set identity and default branch"
4. "Install GitHub CLI and login"
5. "Stage and commit safely"
6. "Push to origin/main"
7. "Verify ahead/behind is clean"

---

## Key Concepts (one-liners)

- Git: local version history system.
- GitHub: remote host for sharing and backup.
- Account verification: proving ownership of your GitHub email/account.
- Global config: machine-wide Git defaults.
- Commit SHA: unique ID for an exact snapshot.
- Ahead/behind status: local vs remote commit difference.
- Sync success: local and origin/main point to the same commit.

---

## Prompt examples (AI chat)

- "Read this transcript and point out where beginners usually fail the first push."
- "Generate a troubleshooting flow for ahead/behind markers in git status -sb."
- "Turn this lesson into a quick command-only practice drill."
