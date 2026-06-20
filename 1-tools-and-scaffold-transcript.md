# Tutorial Transcript: 1 — Tools & Scaffold (You Explain, I Do)

> Introduction: In this short video, we scaffold our project directly inside the existing working directory (`C:\program__exe\github-install\`) so the tutorial transcripts and the code we build live side-by-side in one repo.
> Flow: tools first, then HTML, then SCSS, then JS.

> **Project structure decision:** We are NOT creating a nested project subfolder. The numeric-prefixed transcripts (`1-…md`, `2-…md`) act as in-repo documentation; the project source goes under `src/` at the same level. Build artifacts (`node_modules/`, `.parcel-cache/`, `dist/`) will be ignored by Git in the next transcript.

---

## On-Screen Title

**"1. Tools and Scaffold"**

---

## You Explain / I Do Script

### [0:00 - 0:08] Explain

> We are not creating a separate nested project folder. The tutorial transcripts already live in `github-install/`, so we treat that directory as our project root and install everything alongside the lesson files.

### [0:08 - 0:22] I Do — Move into the project root

```bash
cd C:\program__exe\github-install\
dir
```

---

> 📖 Expand It — `cd C:\program__exe\github-install\` then `dir`

- `cd C:\program__exe\github-install\` followed by `dir`
  - **How it works:** `cd` reassigns the shell's *current working directory* to the absolute path you give it; every command after that runs as if you opened a new terminal already inside that folder. `dir` then prints the contents of that directory so you can visually confirm you landed in the right place before running any destructive or generative commands (like `npm init`).
  - **In `1-tools-and-scaffold-transcript.md`:**

    ```bash
    cd C:\program__exe\github-install\   # set the shell's working directory to the project root
    dir                                   # list contents to verify the transcript .md files are present
    ```

  - **Used like this on the terminal session:** Every subsequent beat in this transcript (`npm init -y`, `npm install ...`, `mkdir src`) assumes the prompt shows `PS C:\program__exe\github-install>`. If `dir` doesn't list `1-tools-and-scaffold-transcript.md`, you're in the wrong folder and every later command will scaffold into the wrong place.
  - **Why (this choice)?** Anchoring the working directory with an *absolute path* (drive letter + full path) is deterministic — it works no matter which folder the terminal opened in. A relative `cd ..\github-install` would silently fail or land in the wrong parent if the terminal started somewhere unexpected. Following the `cd` immediately with `dir` is a one-second sanity check that costs nothing and prevents whole categories of "why is `package.json` in my Downloads folder?" mistakes.
  - **Side note (terminology):** `dir` in PowerShell is an *alias* for the `Get-ChildItem` cmdlet, not a separate Windows program. In `cmd.exe`, `dir` is a true built-in. Both produce a directory listing, but their output formats differ slightly.
  - **Side note (path syntax):** The trailing backslash on `github-install\` is optional — PowerShell normalizes it. We include it on camera to make it obvious that the target is a *folder*, not a file.
  - **Side note (placement):** This beat must run *before* `npm init -y`. If you forget the `cd`, `npm init` will create `package.json` in whatever folder the terminal opened in (often `C:\Users\<you>` or the VS Code workspace root), and your scaffold will fragment across two locations.
  - **Phrasing on camera (`cd` + `dir`):**
  - Phrasing Verdict, Matrix Best Practices Table

    | Phrasing | Verdict |
    |---|---|
    | "Change the current working directory to the project root, then list its contents." | ✅ Spec-accurate (POSIX/PowerShell terms) |
    | "Move the shell into the project folder, then print what's inside." | ✅ Design-system / role-based |
    | "Park the terminal in our project, then peek to confirm we're in the right place." | ✅ Viewer-friendly metaphor |
    | "Open the folder in the terminal." | ⚠️ Loose — `cd` doesn't *open* anything; it just changes a variable the shell tracks. |
    | "Navigate to the directory." | ⚠️ Common but vague — viewers may think it opens File Explorer. |

  > Note: `cd` and `dir` are *shell* concepts, not OS-level file operations. Nothing on disk changes — only the shell's internal `$PWD` pointer is updated and re-read.

  - **Side note (terminology snapshot):**
  - Anatomy Breakdown, Terminology Reference Table/tabular

    **Shell (PowerShell / cmd)**

    | Token | Correct name | Wrong/loose names to avoid |
    |---|---|---|
    | `cd` | **Built-in command** (PowerShell alias for the `Set-Location` cmdlet; built-in in `cmd.exe`) | "cd function" ⚠️, "navigation tool" ⚠️ |
    | `C:` | **Drive letter** (Windows volume designator) | "root" ⚠️ — root is `C:\`, not `C:` |
    | `\` (between segments) | **Path separator** (Windows-style backslash) | "slash" ⚠️ |
    | `program__exe`, `github-install` | **Path segments** (directory names) | "subfolders" ⚠️ (technically correct but imprecise on camera) |
    | `C:\program__exe\github-install\` | **Absolute path** (fully qualified path starting from a drive letter) | "full link" ⚠️, "URL" ⚠️ |
    | trailing `\` | **Trailing path separator** — optional marker indicating the target is a directory | — |
    | (space between `cd` and path) | **Argument separator** (command-line token boundary) | — |
    | `C:\program__exe\github-install\` (as passed to `cd`) | **Command argument** (positional argument to the `cd` command) | "parameter" ⚠️ — *parameter* is the definition-site name; *argument* is the call-site name |
    | `dir` | **Built-in command** in `cmd.exe`; **alias** for `Get-ChildItem` **cmdlet** in PowerShell | "dir function" ⚠️, "list tool" ⚠️ |
    | newline between `cd ...` and `dir` | **Command terminator** (statement separator in shell grammar) | "line break" ⚠️ (correct in editor terms, wrong in shell-grammar terms) |

Expected: you should see the existing `1-tools-and-scaffold-transcript.md` and `2-git-and-github-setup-transcript.md` files. We are now standing in the project root.

**Side note (terminology):** *Project root* is the top-level folder where `package.json` will live. By choosing `github-install/` as our root, the transcripts become in-repo documentation rather than sibling files.

**Side note (alternative):** If you ever prefer a strict separation between teaching docs and code, run `mkdir portfolio_rebuild && cd portfolio_rebuild` instead and run every remaining command from there. We are skipping that nesting on purpose to keep the beginner flow flat.

Research terms

- `project root directory` — main folder where project files and config are stored.
- `working directory in terminal` — current folder where terminal commands execute.
- `source folder convention` — standard `src`-based project organization pattern.
- `monorepo vs flat repo` — keeping docs and code at the same level vs nested.

### [0:22 - 0:40] I Do — Initialize project and scripts

```bash
npm init -y
npm pkg set name="github-install" private=true
npm pkg set scripts.start="parcel index.html --open"
npm pkg set scripts.build="parcel build index.html"
```

---

> 📖 Expand It — `npm init -y`

- `npm init -y`
  - **How it works:** `npm init` is the **npm CLI** subcommand that scaffolds a new `package.json` file in the current working directory. The `-y` flag (short for `--yes`) accepts every default answer instead of running the interactive Q&A prompt (name, version, description, entry point, license, etc.). The result is a minimal valid `package.json` written next to the folder you ran the command in.
  - **In `1-tools-and-scaffold-transcript.md`:**

    ```bash
    npm init -y   # write a default package.json into the current working directory, no prompts
    ```

    Generated file (abbreviated):

    ```json
    {
      "name": "github-install",
      "version": "1.0.0",
      "main": "index.js",
      "scripts": { "test": "echo \"Error: no test specified\" && exit 1" },
      "keywords": [],
      "author": "",
      "license": "ISC"
    }
    ```

  - **Used like this on the terminal session:** The very next three beats (`npm pkg set name=...`, `npm pkg set scripts.start=...`, `npm pkg set scripts.build=...`) all *mutate* the file that `npm init -y` just created. After those four commands, every subsequent `npm install` reads `package.json` to know where to record dependencies under `"dependencies"` or `"devDependencies"`.
  - **Why (this choice)?** The interactive `npm init` prompt is fine for an exploratory project, but on camera it produces 10+ keystrokes of dead air per beat. `-y` collapses that into a single command so the viewer sees instant output, and we then overwrite the fields we actually care about (`name`, `scripts.start`, `scripts.build`) with deterministic `npm pkg set` calls. This pattern — *seed with defaults, then surgically set fields* — is also more script-friendly than piping answers into the interactive prompt.
  - **Side note (terminology):** `npm init -y` writes `package.json` only. It does NOT create `node_modules/` or `package-lock.json`. Those appear on the first `npm install`.
  - **Side note (defaults):** The default `"name"` field is derived from the folder name (`github-install`). That's why we still run `npm pkg set name=...` immediately after — to lock it explicitly so renaming the folder later doesn't silently change the package identity.
  - **Side note (placement):** This beat must run *inside* the folder you intend to be the project root (verified by the previous `cd` + `dir` beat). Running `npm init -y` from the wrong directory creates an orphan `package.json` that npm will happily use forever.
  - **Phrasing on camera (`npm init -y`):**
  - Phrasing Verdict, Matrix Best Practices Table

    | Phrasing | Verdict |
    |---|---|
    | "Run the npm `init` subcommand with the `--yes` flag to generate a default `package.json`." | ✅ Spec-accurate (npm CLI docs term) |
    | "Initialize this folder as an npm package using all defaults." | ✅ Design-system / role-based |
    | "Stamp a starter `package.json` into the folder so npm knows this is a project." | ✅ Viewer-friendly metaphor |
    | "Install npm." | ⚠️ Wrong — `npm` is already installed with Node; this command only creates a manifest file. |
    | "Create the project." | ⚠️ Vague — no folders, code, or dependencies are created; only `package.json`. |

  > Note: `npm init -y` is *manifest creation*, not *installation*. No network call happens, no packages are downloaded. Confusing this with `npm install` is the most common beginner mistake on this beat.

  - **Side note (terminology snapshot):**
  - Anatomy Breakdown, Terminology Reference Table/tabular

    **Shell / npm CLI**

    | Token | Correct name | Wrong/loose names to avoid |
    |---|---|---|
    | `npm` | **CLI executable** (the Node Package Manager command-line tool, distributed with Node.js) | "npm tool" ⚠️ (acceptable but imprecise), "package manager app" ⚠️ |
    | `init` | **Subcommand** (positional argument that selects which npm operation to run) | "command" ⚠️ — `npm` is the command; `init` is the subcommand |
    | `-y` | **Short option** / **short flag** (single-dash, single-letter form of `--yes`) | "argument" ⚠️ — flags and positional arguments are distinct token classes |
    | `--yes` | **Long option** / **long flag** (the canonical form `-y` expands to) | "switch" ⚠️ (Windows term, not npm spec term) |
    | (space between `init` and `-y`) | **Argument separator** (command-line token boundary) | — |
    | `package.json` (implicit output) | **Package manifest** (the file npm reads for project metadata and scripts) | "config file" ⚠️ (too generic — `.prettierrc` is also a config file) |
    | folder name → default `"name"` field | **Package name inference** (npm derives a default `name` from the basename of `$PWD`) | — |
    | exit code `0` (after success) | **Process exit status** (POSIX convention: `0` = success, non-zero = failure) | "return value" ⚠️ — that's a JS term, not a process-level term |

**Side note (terminology):** A script in `package.json` is a named command alias; `npm run start` executes the value of `scripts.start`.

*   **Why use it:** It creates clean, short aliases for complex build pipelines or development servers so you (and other developers on your project) don't have to re-type long terminal strings.

#### 2. `npx` (Package Executable Runner)
Introduced with npm 5.2+, `npx` is a tool designed to **execute** CLI binaries directly. It checks your local `node_modules/.bin/` folder first, and if it doesn't find the tool there, it fetches it from the npm registry, runs it, and throws it away.

*   **Example 1 (Local execution):** Instead of typing `./node_modules/.bin/parcel index.html`, you can just type `npx parcel index.html`.
*   **Example 2 (One-off execution):** If you want to spin up a quick local file server without installing anything permanent, you can run `npx http-server`. It downloads it into a temporary cache, boots up, and leaves no footprint on your machine afterward.
*   **Why use it:** Great for boilerplate generators (like `npx create-react-app`) or testing tools you don't want permanently installed globally or locally.

---

### npm run vs npx

| Feature | `npm run` | `npx` |
| :--- | :--- | :--- |
| **Primary Job** | Runs aliases defined in `package.json` | Executes an npm package binary directly |
| **Requires `package.json`?** | **Yes** (fails if the script key doesn't exist) | **No** (can run anywhere in any folder) |
| **Handles missing packages?**| No, it will fail if the script calls an uninstalled tool | **Yes**, it will temporarily download it to run |

Research terms

- `npm scripts package.json` — command aliases defined in the scripts object.
- `npm run vs npx` — difference between running scripts and package binaries.
- `package.json fields explained` — purpose of name, private, scripts, dependencies.

### [0:40 - 0:56] I Do — Install runtime packages

```bash
npm install gsap swiper three
```

### [0:56 - 1:14] I Do — Install dev/build packages

```bash
npm install -D parcel @parcel/transformer-sass @parcel/packager-raw-url @parcel/transformer-webmanifest @swc/core @swc/helpers @swc/wasm baseline-browser-mapping
```

### [1:14 - 1:34] I Do — Configure Prettier (required formatting baseline)

```bash
npm install -D prettier
```

Create `.prettierrc`:

```json
{
  "semi": true,
  "singleQuote": false,
  "printWidth": 100,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

Create `.prettierignore`:

```txt
.parcel-cache
dist
node_modules
*.html
```

> Note: We add `*.html` so Prettier leaves the rendered transcript export (`2-git-and-github-setup-transcript.html`) untouched.

Create `.vscode/settings.json`:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

**Side note (terminology):** Prettier is an opinionated formatter. It standardizes style automatically so your team and future self avoid format drift.

Research terms

- `opinionated code formatter` — formatter with fixed style rules and minimal bike-shedding.
- `format on save vscode` — automatic formatting when files are saved.
- `prettierignore explained` — patterns that Prettier should skip.

### [1:34 - 1:56] I Do — Create starter folders/files

```bash
mkdir src
mkdir src\assets
mkdir src\assets\js
mkdir src\assets\styles
mkdir src\assets\images
mkdir src\assets\favicons
mkdir src\assets\fonts
mkdir src\assets\icons
```

Create `index.html` (at the project root, next to the transcript `.md` files):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>github-install scaffold</title>
    <script type="module" src="./src/assets/js/boot.js"></script>
  </head>
  <body>
    <main id="app">github-install scaffold is live</main>
  </body>
</html>
```

Create `src/assets/js/boot.js`:

```js
import "./app.js";
```

Create `src/assets/js/app.js`:

```js
import "../styles/reset.scss";
console.log("app loaded");
```

Create `src/assets/styles/reset.scss`:

```scss
$bg: #0e1116;

body {
  margin: 0;
  background: $bg;
  color: #fff;
  font-family: system-ui, sans-serif;
}
```

### [1:56 - 2:10] I Do — Run scaffold

```bash
npm run start
```

Expected: Parcel opens the browser and shows "github-install scaffold is live".

**Verification — what the root should now contain:**

```text
github-install/
├── 1-tools-and-scaffold-transcript.md
├── 2-git-and-github-setup-transcript.md
├── 2-git-and-github-setup-transcript.html
├── .prettierrc
├── .prettierignore
├── .vscode/
│   └── settings.json
├── package.json
├── package-lock.json
├── node_modules/        # generated, will be git-ignored
├── .parcel-cache/       # generated, will be git-ignored
├── dist/                # generated, will be git-ignored
├── index.html
└── src/
    └── assets/
        ├── js/
        │   ├── boot.js
        │   └── app.js
        ├── styles/
        │   └── reset.scss
        ├── images/
        ├── favicons/
        ├── fonts/
        └── icons/
```

---

## On-Screen Text Overlays (one per beat)

1. "Use existing folder: `github-install` as project root"
2. "Initialize `package.json`"
3. "Add Parcel scripts"
4. "Install runtime deps"
5. "Install dev deps"
6. "Install and configure Prettier"
7. "Enable format on save in VS Code"
8. "Create src/assets structure"
9. "Create `index.html`, `boot.js`, `app.js`, `reset.scss`"
10. "Run `npm run start`"

---

## Key Concepts (one-liners)

- **Scaffold** — initial folder/file skeleton for a project.
- **Runtime dependencies** — packages used by app code in the browser.
- **Dev dependencies** — packages used for build tooling.
- **Prettier** — formatter that enforces consistent code style automatically.
- **Parcel** — bundler/dev server used in this project.
- **Sass transformer** — enables `.scss` compilation in Parcel.

---

## Learnable Terms

- **Project root** — top-level folder for the app and its configuration files.
- **Scaffolding** — creating the initial folder and file structure.
- **Runtime dependency** — package required by app code in production/runtime.
- **Dev dependency** — package used for tooling during development/build.
- **Bundler** — tool that processes and outputs optimized frontend assets.
- **Entry file** — starting file loaded first to bootstrap app behavior.
- **Build pipeline** — sequence of tools that transform source into deployable output.

---

## Recording Tips

- Keep terminal zoomed in for readability.
- Pause narration during install wait time.
- Show project tree quickly after folder creation.
- End with browser confirmation that scaffold is running.

---

## Prompt examples (AI chat)

- "Review my scaffold commands and tell me if any step is missing for beginners."
- "Convert this scaffold flow into a shorter 60-second version for recap."
- "Give me a verification checklist for npm, Parcel, and Prettier setup."
