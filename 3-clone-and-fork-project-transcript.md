# Tutorial Transcript: 3 — Clone and Fork the Project (You Explain, I Do)

> Introduction: In this video, viewers learn the two ways to get this project onto their own machine — **clone** (read-only follow-along) and **fork** (own copy they can push back to). We end with the install/run beats so they can confirm the scaffold works.
> Scope: GitHub repo discovery, clone vs fork decision, HTTPS vs SSH clone, fork + clone-your-fork flow, post-clone install, run verification.

---

## On-Screen Title

**"3. Clone and Fork the Project"**

---

## Flow Scope

- **Start point:** Viewer has Git + GitHub CLI installed (from transcript 2) and the project is published on GitHub.
- **End point:** Viewer has a working local copy that runs `npm run start` successfully, with `origin` correctly pointed at either the source repo (clone path) or their own fork (fork path).
- **Intentionally excluded:** Branching strategy, pull request workflow, conflict resolution. Those belong in a later transcript.

---

## Phase Map

- **Phase 1:** Decide — clone vs fork.
- **Phase 2:** Clone path (just follow along, no changes pushed back).
- **Phase 3:** Fork path (own copy, can push changes and open PRs).
- **Phase 4:** Post-download install (`npm install`, run scaffold).
- **Phase 5:** Verification checkpoints (remote URL, branch sync, scaffold loads in browser).
- **Phase 6:** Correction artifacts (only if errors appear during the take).

---

## You Explain / I Do Script

### [0:00 - 0:15] Explain — Clone vs Fork

> Cloning copies a repository to your machine but keeps `origin` pointed at someone else's GitHub repo — great for following along. Forking first creates your own copy on GitHub, then you clone that — required if you want to push changes back.

**Side note (terminology):** A *clone* is a local working copy. A *fork* is a server-side copy on GitHub under your username. You usually clone a fork, not the original.

Research terms

- `git clone vs git fork`
- `github fork explained`
- `upstream vs origin remotes`

---

### [0:15 - 0:35] I Do — Find the repo on GitHub

1. Open the project's GitHub URL in the browser (example: `https://github.com/<owner>/github-install`).
2. Confirm the repo page loads and the `README.md` is visible.
3. Note the green **`< > Code`** button (for clone) and the **`Fork`** button (top right).

**Verification cue:** Repo name, default branch (`main`), and latest commit SHA are all visible on the page.

---

### [0:35 - 1:30] I Do — Path A: Clone (follow-along only)

```bash
cd C:\program__exe\
git clone https://github.com/<owner>/github-install.git
cd github-install
git remote -v
git status -sb
```

Line-by-line notes

1. Move into the parent folder where the project should land.
2. `git clone` downloads the full history and creates a `github-install/` folder for you.
3. Enter the new folder.
4. `git remote -v` confirms `origin` points at the source repo.
5. `git status -sb` should show `## main...origin/main` with no ahead/behind markers.

**Side note (terminology):** HTTPS clone URLs work everywhere with password/token auth. SSH clone URLs (`git@github.com:...`) require an SSH key but skip password prompts on push.

Research terms

- `git clone https vs ssh`
- `git remote -v explained`
- `github personal access token clone`

Prompt examples (AI chat)

- "I cloned a repo but `git remote -v` shows no entries — what went wrong?"
- "Should I clone over HTTPS or SSH as a beginner on Windows?"

---

### [1:30 - 2:40] I Do — Path B: Fork, then clone your fork

1. On the source repo page, click **Fork** → **Create fork** under your username.
2. Wait for GitHub to finish copying. You will land on `https://github.com/<your-user>/github-install`.
3. Click the green **`< > Code`** button on **your fork** and copy the URL.

```bash
cd C:\program__exe\
gh repo fork <owner>/github-install --clone=true
cd github-install
git remote -v
```

Expected `git remote -v` output (note both `origin` and `upstream`):

```text
origin    https://github.com/<your-user>/github-install.git (fetch)
origin    https://github.com/<your-user>/github-install.git (push)
upstream  https://github.com/<owner>/github-install.git (fetch)
upstream  https://github.com/<owner>/github-install.git (push)
```

Line-by-line notes

1. `gh repo fork` creates the fork on GitHub *and* clones it locally in one command when `--clone=true`.
2. `origin` is your fork — the remote you push to.
3. `upstream` is the original repo — the remote you pull updates from.

**Side note (terminology):** This is the **origin / upstream** convention. `origin` = "mine," `upstream` = "source of truth." Pull from upstream, push to origin.

Research terms

- `gh repo fork command`
- `git remote add upstream`
- `keep fork in sync with upstream`

Prompt examples (AI chat)

- "Walk me through forking a repo with GitHub CLI step by step."
- "What's the difference between `origin` and `upstream` after a fork?"
- "How do I pull the latest changes from upstream into my fork?"

---

### [2:40 - 3:20] I Do — Install dependencies after clone/fork

> Whether you cloned or forked, the next steps are identical.

```bash
node --version
npm --version
npm install
npm run start
```

Line-by-line notes

1. Confirm Node and npm are installed (Parcel needs them).
2. `npm install` reads `package.json` and downloads `node_modules/` — this folder is git-ignored so it never travels with the repo.
3. `npm run start` launches Parcel and opens the browser.

**Verification cue:** Browser tab opens at `http://localhost:1234` (or similar) and shows **"github-install scaffold is live"** — matching the result from transcript 1.

**Side note (terminology):** `node_modules/` is regenerated, not shared. That is why `.gitignore` excludes it and `npm install` recreates it on every fresh clone.

Research terms

- `npm install after git clone`
- `why node_modules is gitignored`
- `package-lock.json purpose`

---

### [3:20 - 3:40] Explain — Wrap-up

> If your browser shows the scaffold message and `git status -sb` is clean, your local copy is fully wired. Cloners can now follow every future transcript. Forkers can also commit and push their own changes back to their fork.

---

## Verification Checklist

1. Confirm the repo page loads on GitHub before any terminal step.
2. Confirm the folder `github-install/` was created in the expected parent directory.
3. Confirm `git remote -v` output matches the path you chose (clone = `origin` only; fork = `origin` + `upstream`).
4. Confirm `git status -sb` shows `## main...origin/main` with no ahead/behind markers.
5. Confirm `npm install` completes without `ERR!` lines.
6. Confirm `npm run start` opens the browser and the scaffold message is visible.

---

## Console examples (terminal)

```bash
# Healthy clone state
## main...origin/main

# Healthy fork state (both remotes present)
origin    https://github.com/<your-user>/github-install.git (fetch)
upstream  https://github.com/<owner>/github-install.git (fetch)
```

Console line-by-line notes

1. `## main...origin/main` confirms local `main` tracks the correct remote branch.
2. Two distinct remote URLs confirm the fork path is wired with both `origin` and `upstream`.

---

## On-Screen Text Overlays (one per beat)

1. "Clone vs Fork — pick your path"
2. "Find the repo on GitHub"
3. "Path A: `git clone <url>`"
4. "Path B: Fork → then clone your fork"
5. "Confirm `origin` (and `upstream` if forked)"
6. "`npm install` rebuilds `node_modules/`"
7. "`npm run start` — scaffold loads in browser"
8. "`git status -sb` should be clean"

---

## Key Concepts (one-liners)

- **Clone** — local copy of a remote repository, `origin` points to the source.
- **Fork** — server-side copy on GitHub under your username.
- **Origin** — the remote you push to (your fork, or the source if cloning directly).
- **Upstream** — convention name for the original repo when you forked.
- **HTTPS vs SSH** — two authentication transports for the same Git operations.
- **`npm install`** — rebuilds `node_modules/` from `package.json` after every fresh clone.
- **Clean status** — `## main...origin/main` with no markers means local and remote agree.

---

## Learnable Terms

- **Repository** — versioned project folder tracked by Git.
- **Remote** — named URL pointer to a hosted copy of a repo.
- **Working copy** — the files on disk you actively edit.
- **Tracking branch** — local branch tied to a remote branch for push/pull defaults.
- **Lockfile (`package-lock.json`)** — exact dependency versions pinned for reproducible installs.
- **Read-only follow-along** — workflow where you clone but never push back.
- **Contributor workflow** — fork → clone fork → branch → push → pull request.

---

## Recording Tips

- Show the GitHub page in the browser before opening the terminal — viewers need to see the source of the URL they are about to paste.
- Record both paths in one take but cut Path B into a separate chapter marker for the YouTube timeline.
- Zoom the terminal for `git remote -v` output — the two-line vs four-line difference is the visual proof.
- End on the browser tab showing the scaffold message so the viewer sees a confirmed working state.

---

## Prompt examples (AI chat)

- "Explain when I should fork vs just clone this repo."
- "I cloned the repo but `npm run start` fails — give me a checklist."
- "My fork is behind upstream by 5 commits. How do I sync it safely?"

---

## Correction Slot (fill only if errors occur during the take)

> If a beat fails on camera, generate a Full + Short Error-to-Solution capture and append it here with a bug-keyword filename for searchability.
