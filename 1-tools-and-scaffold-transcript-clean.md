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

**Side note (terminology):** A script in `package.json` is a named command alias; `npm run start` executes the value of `scripts.start`.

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
