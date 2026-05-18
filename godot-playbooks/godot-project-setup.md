---
last_verified: 2026-05-17
platforms_verified: [macOS]
unverified:
  - Windows commands
  - Step 10c–10e (project page creation, butler push, browser verify)
---

# Godot Project Setup — Playbook

Created: 2026-05-16

Step-by-step checklist for spinning up a new Godot 4.x game project.
Split into two parts: **Part 1** gets you to a prototyping-ready
project with an initial commit. **Part 2** adds the HTML5 export
pipeline and itch.io upload — only needed when a build is ready to
share.

Dual-OS: macOS and Windows. Generic — use placeholders, not project-
specific values.

> **OS notation.** Each step that diverges between platforms has
> parallel **macOS** and **Windows** blocks. Steps with no OS block
> are cross-platform (Godot editor UI, itch.io web UI, etc.). Windows
> commands marked **(unverified)** are written from documentation,
> not from a live Windows run — verify on first use.

## Placeholders used below

- `<project-name>` — short kebab-case slug for the project (e.g.,
  `bounty-board`, `jam-attempt-1`).
- `<project-dir>` — absolute path to the project directory (created
  by the Project Manager in Step 1).
- `stable` — gdvm alias for the latest stable Godot release. Used
  as the default throughout. **For jams**, replace `stable` with
  the exact version the jam rules specify (e.g., `4.6.2-stable`,
  or bare `4.6.2`; gdvm normalizes the bare form). Jam submissions
  on the wrong version may fail validation.
- `<itch-username>` — your itch.io username (Part 2 only).
- `<owner>` — GitHub owner for the remote. Use an **org slug**
  (e.g., `game-dev-study-buddies`) to create the repo under that org,
  or **omit the `<owner>/` prefix entirely** to default to your
  personal account.

---

# Part 1 — Core project setup (prototyping-ready)

Three-phase flow: **commands → UI → commands**. The full CLI
sequence is collected below as a paste-ready reference; detailed
walkthrough + gotchas + step-by-step expected output follow in
Steps 1–5.

## Full command sequence

```bash
# === Step 1 (commands): bootstrap Godot + launch Project Manager ===
gdvm install stable     # latest stable; idempotent. For jams: replace with exact version (e.g. 4.6.2)
gdvm use stable         # sets default; required since no .gdvmrc yet
gdvm run                         # launches Project Manager

# === Step 1 (UI): Project Manager creates the project ===
#   - New Project
#   - Project Name = <project-name>
#   - Project Path = ~/dev/<project-name>
#   - Renderer = Compatibility               (required for HTML5; sticky)
#   - Version Control Metadata = Git         (writes minimal .gitignore + .gitattributes + .editorconfig)
#   - Create & Edit

# === Step 2 (commands): git init + Godot version pin ===
cd <project-dir>
git init
gdvm pin stable         # writes .gdvmrc

# === Step 3 (commands): Git LFS tracks (Godot's canonical list) ===
git lfs track "*.fbx" "*.gltf" "*.glb" "*.blend" "*.obj" "*.png" "*.svg" "*.jpg" "*.jpeg" "*.gif" "*.tga" "*.webp" "*.exr" "*.hdr" "*.dds" "*.mp3" "*.wav" "*.ogg" "*.ttf" "*.otf" "*.ico" "*.scn" "*.res" "*.material" "*.anim" "*.mesh" "*.lmbake"

# === Step 4 (commands): project structure + .gitkeep scaffolding ===
mkdir -p addons assets/art assets/audio scenes scripts
touch addons/.gitkeep assets/art/.gitkeep assets/audio/.gitkeep scenes/.gitkeep scripts/.gitkeep

# === Step 5 (commands): initial commit ===
git add .
git commit -m "scaffold: Godot 4.x project (prototyping baseline)"

# === Step 5 (optional): push to GitHub ===
gh repo create <owner>/<project-name> --private --source=. --push --description "<description>"
```

## Prerequisites

- **gdvm** (Godot Version Manager) — installs and pins Godot per
  project via a `.gdvmrc` file. Replaces a single global
  `/Applications/Godot.app` install and avoids the "I updated Godot
  and the jam project broke" problem.
  - **macOS / Linux:** `curl -sSL https://gdvm.io/install.sh | bash`
  - **Windows (PowerShell):** `powershell -NoProfile -Command "(iwr -useb 'https://gdvm.io/install.ps1.txt').Content | iex"`
  - Verify: `gdvm --version`
  - Official site (always-current install commands): https://gdvm.io/
- **Git** installed.
  - **macOS:** comes with Xcode Command Line Tools (`xcode-select --install`).
  - **Windows:** Git for Windows from https://git-scm.com/download/win. **(unverified)**
- **Git LFS** installed (one-time per machine).
  - **macOS:** `brew install git-lfs && git lfs install`
  - **Windows:** `choco install git-lfs` **(unverified)**, then `git lfs install`
- **External editor** — Cursor or VS Code, with the **godot-tools**
  extension for GDScript syntax, LSP autocomplete, and debugger
  integration. Install from the extension marketplace
  (https://marketplace.visualstudio.com/items?itemName=geequlim.godot-tools).

### Wire Godot to the external editor

After Godot is installed and the project is open (Step 1):

1. **Editor → Editor Settings → Text Editor → External**.
2. **Use External Editor** = checked.
3. **Exec Path** = absolute path to your editor binary.
   - **Cursor (macOS):** `/Applications/Cursor.app/Contents/MacOS/Cursor`
   - **VS Code (macOS):** `/Applications/Visual Studio Code.app/Contents/MacOS/Electron` (or use `which code` if the `code` CLI is on PATH)
   - **Windows:** **(unverified)** — typically under `%LOCALAPPDATA%\Programs\`
4. **Exec Flags** = `{project} --goto {file}:{line}:{col}`

Then in Cursor/VS Code, open the project folder once and ensure
godot-tools picks up the running Godot editor (it auto-detects the
GDScript LSP on port 6005).

> **Gotcha — LSP port collision.** Only one Godot editor can serve
> the LSP at a time. If autocomplete in Cursor stops working, check
> that Godot is still open and that no other Godot project is also
> running.

---

## Step 1 — Create the Godot project via the Project Manager

Install the target Godot version, set it as the gdvm default
(needed before `gdvm run` since there's no `.gdvmrc` yet), and
launch the Project Manager:

```bash
gdvm install stable   # e.g. 4.6.2 — idempotent
gdvm use stable       # sets default; required for the next command
gdvm run                       # launches Project Manager
```

**In the Project Manager:**

1. Click **New Project**.
2. **Project Name** = `<project-name>` (or any human-readable name).
3. **Project Path** = where you want the project (e.g.
   `~/dev/<project-name>`). The dialog creates the directory if it
   doesn't exist.
4. **Renderer** = **Compatibility**. **Critical** — required for
   HTML5/web export (per the [web export docs](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html):
   "Forward+/Mobile are not supported on the web platform"). The
   choice is sticky; changing later prompts a full asset re-import.
5. **Version Control Metadata** = **Git**. Godot writes a
   `# Godot 4+ specific ignores` block to `.gitignore` (includes
   `.godot/` and `/android/`), a `.gitattributes` enforcing LF line
   endings, and a `.editorconfig`. For jam scope this is
   sufficient; for projects with native exports & signing, add
   `export_credentials.cfg` to `.gitignore` so credentials never
   get committed.
6. Click **Create & Edit**.

**Expected:** Godot creates `<project-dir>` and writes
`project.godot`, `icon.svg`, `icon.svg.import`, `.gitignore`
(Godot 4.6.x: ~46 B with the `Godot 4+ specific ignores` header +
`.godot/` + `/android/`), `.gitattributes` (~80 B), `.editorconfig`
(~33 B), and the `.godot/` cache directory. The editor opens to a
blank scene tree.

> **Gotcha — desktop-only target.** If you're not targeting the web
> at all, Forward+ is the better default for fidelity. This playbook
> assumes HTML5 is on the table (Part 2 covers the export pipeline).

> **Gotcha — VC Metadata sometimes silently fails.** [Upstream
> issue #93026](https://github.com/godotengine/godot/issues/93026)
> reports the **Version Control Metadata = Git** option producing
> nothing in some Godot 4.x versions / flows (especially via
> **Import** rather than **New Project**). If after **Create &
> Edit** the project dir lacks `.gitignore` / `.gitattributes`,
> write them yourself:
>
> ```bash
> curl -fsSL https://raw.githubusercontent.com/github/gitignore/main/Godot.gitignore -o .gitignore
> cat > .gitattributes <<'EOF'
> * text=auto eol=lf
> EOF
> ```

> **Gotcha — `gdvm run` vs `gdvm run -- -e` after the project exists.**
> Once `project.godot` exists (post-PM creation in Step 1, or any
> time after), `gdvm run` tries to **run** the project, not open
> the editor. With no main scene set (this playbook skips the stub),
> it errors with `Can't run project: no main scene defined in the
> project.` **To re-open the editor, pass `-e`:**
>
> ```bash
> gdvm run -- -e        # editor (equivalent to `godot -e` via the gdvm shim)
> gdvm run           # runs the game (only works once a main scene is set)
> ```
>
> This is Godot's default behavior, not a gdvm quirk — `godot` with
> no `-e` flag always defaults to run-mode when `project.godot` is
> present.

> **Gotcha — launching without `gdvm run`.** Double-clicking
> `/Applications/Godot.app` (if you have a standalone install
> alongside gdvm) ignores `.gdvmrc` (added in Step 2) and may open
> the wrong version. Always launch via `gdvm run -- -e` from inside
> the project directory.

---

## Step 2 — Initialize git and pin the Godot version

`cd` into the project dir Godot just created, init the git repo,
and pin the Godot version. Both are CLI concerns Godot doesn't
handle.

```bash
cd <project-dir>
git init
gdvm pin stable   # writes .gdvmrc
```

**Expected:** empty git repo initialized on `main` (or `master`
depending on git defaults); `.gdvmrc` created with the normalized
version string (e.g. `4.6.2-stable`). From now on, `gdvm run` from
inside this directory launches the pinned Godot version.

> **Gotcha — jams need an exact version, not `stable`.** Godot Wild
> Jam and most other jams specify a Godot version in the rules. The
> default `stable` will drift as new Godot releases land; replace
> `stable` with the exact version (e.g. `4.6.2-stable` or `4.6.2`)
> in **both** Step 1's `gdvm install`/`gdvm use` and Step 2's
> `gdvm pin`. Otherwise a future re-clone could pick up a different
> Godot version than what the jam graded.

> **Gotcha — `.gdvmrc` is committed, not ignored.** It's the version
> lock for the project. Do not add it to `.gitignore`.

---

## Step 3 — Set up Git LFS for this project

**Assumes GitHub as the remote.** Other hosts (GitLab, Bitbucket,
self-hosted) work the same on the client side; only the storage
quotas and LFS endpoint differ. Git LFS itself is installed
per-machine (see Prerequisites).

**GitHub LFS quota (read first):** GitHub free plans cap LFS at
**1 GB storage + 1 GB bandwidth per month**. A solo HTML5 jam
project stays well under this. Multi-MB model sources, video, or
high-fidelity audio can blow through the bandwidth in a few pushes
— size your tracks accordingly. Quota and overages are billed to
the repo owner. See https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-git-large-file-storage.

Per the Godot VCS docs: "When using Git LFS you will want to ensure
it is setup before you commit any files." Migrating an existing repo
to LFS after the fact is painful — set up tracks now, before the
first commit. Game projects accumulate large binaries (audio
sources, model sources, PSDs) faster than expected, and bloated git
history is harder to fix than LFS bandwidth is to manage.

Use the track list from the [Godot VCS docs](https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html#git-lfs)
as the canonical baseline — they recommend tracking essentially all
common game asset formats, including small ones, since any asset
*could* grow. Single command, paste-ready:

```bash
git lfs track "*.fbx" "*.gltf" "*.glb" "*.blend" "*.obj" "*.png" "*.svg" "*.jpg" "*.jpeg" "*.gif" "*.tga" "*.webp" "*.exr" "*.hdr" "*.dds" "*.mp3" "*.wav" "*.ogg" "*.ttf" "*.otf" "*.ico" "*.scn" "*.res" "*.material" "*.anim" "*.mesh" "*.lmbake"
```

**What each pattern is:**

| Extension | Format | Notes |
|---|---|---|
| `.fbx` | Autodesk FBX | 3D model interchange |
| `.gltf` / `.glb` | Khronos glTF / binary glTF | Open 3D standard, web-friendly |
| `.blend` | Blender source | Editable 3D source file |
| `.obj` | Wavefront OBJ | Simple text-based 3D format |
| `.png` | PNG | Lossless image (sprites, UI) |
| `.svg` | SVG | Vector image (Godot's default `icon.svg`) |
| `.jpg` / `.jpeg` | JPEG | Lossy photographic image |
| `.gif` | GIF | Animated or static image |
| `.tga` | Targa | Common game texture format |
| `.webp` | WebP | Modern lossy/lossless image |
| `.exr` | OpenEXR | HDR image |
| `.hdr` | Radiance HDR | HDR environment map |
| `.dds` | DirectDraw Surface | DirectX-native compressed texture |
| `.mp3` | MP3 | Lossy compressed audio |
| `.wav` | WAV | Uncompressed audio |
| `.ogg` | Ogg Vorbis | Lossy compressed audio (Godot's preferred format) |
| `.ttf` | TrueType font | |
| `.otf` | OpenType font | |
| `.ico` | Windows icon | |
| `.scn` | Godot binary scene | Binary alternative to `.tscn` |
| `.res` | Godot binary resource | Binary alternative to `.tres` |
| `.material` | Godot binary material | |
| `.anim` | Godot binary animation | |
| `.mesh` | Godot binary mesh | |
| `.lmbake` | Godot lightmap bake | Baked global illumination data |

**Common additions** (not in Godot's default list, but often
useful) — only add the ones your project will use:

```bash
git lfs track "*.psd" "*.ai" "*.aif" "*.flac" "*.mp4" "*.mov" "*.webm"
```

| Extension | Format | Notes |
|---|---|---|
| `.psd` | Adobe Photoshop source | Editable layered image |
| `.ai` | Adobe Illustrator source | Editable vector source |
| `.aif` | AIFF | Uncompressed audio (Apple) |
| `.flac` | FLAC | Lossless compressed audio |
| `.mp4` | MPEG-4 video | |
| `.mov` | QuickTime video | |
| `.webm` | WebM video | |

**Verify which paths are LFS-tracked:**

```bash
git lfs track            # show the active patterns
git lfs ls-files         # list files matched against those patterns (empty until you commit assets)
```

**Pushing to GitHub:** `git push` uploads LFS objects automatically
— no separate `git lfs push`. On the GitHub side, LFS is enabled by
default for any repo with LFS-tracked content; nothing to configure
in repo settings. Check usage at
`https://github.com/<user>/<repo>/settings` → Storage.

> **Gotcha — `git lfs track` edits `.gitattributes`.** The patterns
> are appended to the existing `.gitattributes` (PM-written from
> Step 1). Confirm with `cat .gitattributes` that the LFS lines are
> present and don't conflict with anything you added by hand.

> **Gotcha — LFS pointers, not the binary, end up in git history.**
> A clone without `git-lfs` installed gets the pointer files but
> not the actual binaries (Godot will complain about missing
> assets). Collaborators need `brew install git-lfs && git lfs install`
> on their machine.

---

## Step 4 — Project structure conventions

Create the standard folder layout from the shell, with `.gitkeep`
sentinels so the empty scaffolding directories are tracked by git
from the start (cleaner project layout, no mkdir confusion on a
fresh clone). Godot's FileSystem dock will pick the folders up on
next focus.

```bash
mkdir -p addons assets/art assets/audio scenes scripts
touch addons/.gitkeep assets/art/.gitkeep assets/audio/.gitkeep scenes/.gitkeep scripts/.gitkeep
```

Resulting structure (alongside the PM-written files):

```
<project-dir>/
├── addons/         (for future plugins)
├── assets/
│   ├── art/        (sprites, textures, fonts)
│   └── audio/      (music, sfx)
├── scenes/         (.tscn files)
├── scripts/        (.gd files — only if you prefer scripts separate from scenes)
└── icon.svg        (PM-written; replace later)
```

(An `export/` directory is added in Part 2 if/when you set up the
HTML5 export pipeline.)

When you save your first scene into `scenes/` (or drop assets into
`assets/`), you can `git rm` the matching `.gitkeep` — but leaving
it is harmless.

---

## Step 5 — Initial git commit (Part 1)

Verify the gitignore is doing its job, then commit the prototyping
baseline.

```bash
git status
```

**Expected — should appear:**

- `.gitignore`
- `.gitattributes`
- `.editorconfig`
- `.gdvmrc`
- `project.godot`
- `icon.svg`
- `icon.svg.import`
- `addons/.gitkeep`
- `assets/art/.gitkeep`
- `assets/audio/.gitkeep`
- `scenes/.gitkeep`
- `scripts/.gitkeep`

**Expected — should NOT appear:**

- `.godot/`

```bash
git add .
git commit -m "scaffold: Godot 4.x project (prototyping baseline)"
```

**Optional — push to GitHub:**

The repo is local-only at this point. Skip this step entirely if you
don't want a GitHub remote (work locally, or push to a different
host later by hand).

**Prerequisites for this optional substep** — only needed if you're
running this command:

- A **GitHub account** (and, if pushing to an org, write/create-repo
  permission on that org).
- The **`gh` CLI** installed and authenticated (`gh auth status`
  should show "Logged in"). Install: `brew install gh` on macOS;
  `winget install --id GitHub.cli` on Windows **(unverified)**.
  Auth: `gh auth login`.

To create a private GitHub remote and push:

```bash
gh repo create <owner>/<project-name> \
  --private \
  --source=. \
  --push \
  --description "<description>"
```

- Drop the `<owner>/` prefix to target your personal account (e.g.,
  `gh repo create <project-name> --private --source=. --push`).
- `--description` is optional but worth setting now — the value
  shows up on the repo's About card and saves a round-trip through
  the web UI. Skip the flag if you'd rather leave the description
  blank.
- `--push` pushes the current branch (which `git init` left as
  `main`); there's no `--branch` flag and you don't need one.
- `--source=.` infers the local repo from the cwd, so run this from
  inside `<project-dir>`.

Or skip GitHub entirely and work locally. The remote isn't a
prerequisite for anything else in this playbook.

> **Gotcha — "Unable to add remote 'origin'".** If a local `origin`
> remote already exists (e.g., from a prior failed `gh repo create`
> run, or a different `git remote add`), `gh repo create` still
> creates the GitHub repo but **refuses to wire the local remote**,
> leaving you with a fresh GitHub repo and no way to push to it from
> this clone. Fix: remove the stale remote and point it at the new
> repo, then push:
>
> ```bash
> git remote remove origin    # or: git remote set-url origin <new-url>
> git remote add origin git@github.com:<owner>/<project-name>.git
> git push -u origin main
> ```
>
> If the orphaned GitHub repo from the earlier run is also unwanted,
> delete it with `gh repo delete <old-owner>/<project-name> --yes`
> (irreversible).

> **Gotcha — `*.import` files.** Godot generates a `.import` sidecar
> for every asset (e.g., `icon.svg.import`). These **should be
> committed** — they contain the import settings (compression,
> filtering, etc.) and are deterministic given the source asset.
> The actual imported binaries live in `.godot/imported/` which is
> gitignored.

> **Gotcha — `.DS_Store` (or other OS noise) appears in `git
> status`.** The PM-written `.gitignore` doesn't filter OS files by
> design — that belongs in a global gitignore on your machine
> (`git config --global core.excludesfile ~/.gitignore_global`).
> Set that up once and OS noise stops appearing in every Godot
> project's status. Don't add OS patterns to the project
> `.gitignore`.

**You can stop here.** Iterate on the project with F5 in the editor.
Return to Part 2 when a build is ready to share externally.

---

# Part 2 — HTML5 export & itch.io publishing

Adds the export pipeline and pushes the first build to itch.io. None
of these steps are needed for in-editor prototyping — only run them
when there's something worth sharing.

## Full command sequence

More editor-UI heavy than Part 1; CLI bits are scattered between
the UI steps.

```bash
# === Step 6 (UI): Editor → Manage Export Templates → Download ===

# === Step 7 (commands): add export/web/ directory + gitignore ===
cd <project-dir>
mkdir -p export/web                # pre-create web/ — Godot doesn't auto-create
touch export/.gdignore
echo "" >> .gitignore
echo "# Build output (this playbook's convention)" >> .gitignore
echo "export/" >> .gitignore

# === Step 8 (UI): Project → Export → Add → Web preset → Close ===
#   - Export Path = export/web/index.html
#   - Extensions Support = unchecked (unless using GDExtension)
git add export_presets.cfg
git commit -m "feat: add HTML5 web export preset"

# === Step 9 (UI): Project → Export → select Web → Export Project ===
#   - Save to: <project-dir>/export/web/index.html
#   - Or CLI alternative (after first in-editor export):
gdvm run -- --headless --export-release "Web" export/web/index.html

# Local smoke test:
cd <project-dir>/export/web
python3 -m http.server 8000
# Open http://localhost:8000

# === Step 10 (commands + UI): butler + itch.io ===
# Install butler — automation-friendly broth URL (no sign-in required)
# Source: https://github.com/itchio/butler
# Install docs: https://itch.io/docs/butler/installing.html#on-macos
# Channels listed at: https://broth.itch.zone/butler
mkdir -p ~/bin
curl -L -o /tmp/butler.zip https://broth.itch.zone/butler/darwin-universal/LATEST/archive/default
unzip /tmp/butler.zip -d ~/bin/
chmod +x ~/bin/butler
# Add ~/bin to PATH per upstream docs (use ~/.bash_profile on bash, ~/.zshrc on zsh)
echo 'export PATH="$PATH:$HOME/bin"' >> ~/.zshrc
source ~/.zshrc
butler version
butler login                     # opens browser; paste API key back

# Then on itch.io web UI: Upload new project → HTML kind →
# SharedArrayBuffer support = checked → Save (as Draft)

butler push <project-dir>/export/web <itch-username>/<slug>:html5
```

## Additional prerequisites

- **itch.io account** (for upload step).
- **Python 3** for the local HTML5 smoke test.
  - **macOS:** preinstalled.
  - **Windows:** `python.org` installer, "Add to PATH" checked. **(unverified)**
- **butler** — itch.io's CLI. Installed in Step 10.
- **HTML5 export templates** — downloaded in Step 6.

---

## Step 6 — Download HTML5 export templates

Godot ships the editor; export templates (the engine binaries for
each target platform) are downloaded separately and version-matched.

**In the editor:**

1. **Editor → Manage Export Templates**. (Upstream doc covering
   templates + presets + CLI export flags:
   https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html#doc-exporting-projects)
2. The dialog **opens in offline mode by default** — toggle to
   **online mode** at the top of the dialog before the Download
   button becomes usable.
3. **Pick a mirror** — "Official Releases Mirror" is the sane
   default. The alternates are CDN mirrors which can be stale or
   region-slow.
4. The dialog shows the current Godot version. Click **Download and
   Install** for the matching version.
5. Wait for download (~few hundred MB). The dialog closes when done.

**Templates install location** (for reference; not edited directly):

- **macOS:** `~/Library/Application Support/Godot/export_templates/<version>.<status>/`
- **Windows:** `%APPDATA%\Godot\export_templates\<version>.<status>\` **(unverified)**

> **Gotcha — version mismatch.** If you `gdvm pin` a different Godot
> version later, the templates also need re-downloading. Same dialog,
> same procedure. gdvm switches the editor; it does **not** switch
> export templates.

> **Gotcha — offline / corp network.** If the in-editor downloader
> fails, the `.tpz` template archive can be downloaded from the
> Godot website and installed manually via the same dialog →
> **Install from File**.

---

## Step 7 — Add the `export/` directory

Create the build-output directory **and the `web/` subdirectory** —
Godot's export step does **not** auto-create the parent directory
for the output file, so pre-creating it now avoids a "Target folder
does not exist or is inaccessible" failure in Step 9. Also add a
sentinel so Godot doesn't try to import the build artifacts back
into the project.

**macOS:**

```bash
cd <project-dir>
mkdir -p export/web
touch export/.gdignore
```

**Windows (PowerShell):** **(unverified)**

```powershell
cd <project-dir>
mkdir export\web
ni export\.gdignore -ItemType File
```

**Add `export/` to `.gitignore`** so the build output isn't tracked
(the PM-written `.gitignore` covers `.godot/` + `/android/` but not
the `export/` directory itself):

```bash
echo "" >> .gitignore
echo "# Build output (this playbook's convention)" >> .gitignore
echo "export/" >> .gitignore
```

> **Gotcha — `.gdignore` is empty on purpose.** Its presence is the
> signal; the content doesn't matter. (`.gdignore` is Godot's
> import-skip marker; `.gitignore` is what keeps git from tracking
> the build output. Both are needed.)

> **Gotcha — `.gdignore` also hides `export/` from Godot's own
> file pickers.** The directory is invisible in both the preset's
> Export Path Browse dialog (Step 8) and the Export Project Save
> dialog (Step 9). The fix in both cases is to **type the path
> directly** in the filename text field rather than navigating to
> it — Godot resolves the typed path correctly regardless of
> whether the picker shows the directory.

---

## Step 8 — Configure the HTML5 (Web) export preset

**In the editor:**

1. **Project → Export…**.
2. Click **Add…** → **Web**.
3. In the right panel:
   - **Export Path** = `export/web/index.html` — **type this
     literally** into the text field. Don't click Browse: `.gdignore`
     hides the `export/` directory from Godot's picker. No `res://`
     prefix; path is resolved relative to `project.godot`.
   - **Options → Variant → Extensions Support** = unchecked unless
     you need GDExtension (rare for jam scope).
   - **Options → HTML → Custom HTML Shell** = leave blank (use
     default).
   - **Options → Progressive Web App** = optional; leave off for
     first run. itch.io's SharedArrayBuffer checkbox (Step 10c)
     handles COOP/COEP; PWA mode is the rescue only for non-itch.io
     hosts that can't set those headers.
   - **VRAM Compression → For Desktop** + **For Mobile** = both
     checked, per the [upstream web export doc](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html)
     for broadest browser compat.
   - **Thread Support** = leave at default (off in Godot 4.3+).
     Off means the build doesn't actually require SharedArrayBuffer
     — but enabling itch.io's SharedArrayBuffer checkbox is still
     safe and lets you flip Thread Support on later without
     re-uploading.
4. Click **Close**. Godot writes `export_presets.cfg` to the project
   root.

**Commit `export_presets.cfg`** (despite being for the `export/`
build, the *presets* file is at the repo root and should be tracked
— it's the export configuration, not the build output).

```bash
git add export_presets.cfg
git commit -m "feat: add HTML5 web export preset"
```

> **Gotcha — SharedArrayBuffer / COOP / COEP.** Godot's HTML5 export
> uses threads, which require the page to send
> `Cross-Origin-Opener-Policy: same-origin` and
> `Cross-Origin-Embedder-Policy: require-corp` headers. **itch.io
> handles this via a "SharedArrayBuffer support" checkbox** on the
> project page (Step 10). Local file-served `index.html` will fail
> to start; use a real HTTP server (Step 9).

> **Gotcha — `export_presets.cfg` contains paths.** They're relative
> to the project root, so it's portable across machines/OSes.

---

## Step 9 — First export and local smoke test

**In the editor:**

1. **Project → Export…** → select the Web preset.
2. Click **Export Project** (bottom of the dialog).
3. In the Save a File dialog, **type the path directly** into the
   File: field — `.gdignore` hides `export/` from the picker. Use
   the same literal path as the preset:
   `export/web/index.html`. **Don't paste from a code block** —
   rendered fences can introduce a leading space that Godot reads
   as part of the path (yielding a `" export/web"` "does not exist"
   error that looks like a missing-directory issue).

**Expected on success** — `~/dev/<project-dir>/export/web/`
contains (Godot 4.6.2-stable run, 2026-05-17):

| File | Required |
|---|---|
| `index.html` | ✓ entry point |
| `index.js` | ✓ engine startup |
| `index.wasm` | ✓ engine binary |
| `index.pck` | ✓ packaged game data |
| `index.audio.worklet.js` | ✓ Web Audio worklet |
| `index.audio.position.worklet.js` | ✓ positional-audio worklet (4.x) |
| `index.png` | boot splash |
| `index.icon.png` | favicon |
| `index.apple-touch-icon.png` | iOS home-screen icon |

**Local smoke test (serve over HTTP, not file://):**

**macOS:**

```bash
cd <project-dir>/export/web
python3 -m http.server 8000
```

**Windows (PowerShell):** **(unverified)**

```powershell
cd <project-dir>\export\web
python -m http.server 8000
```

Open http://localhost:8000 in a browser. Confirm the build loads.

> **Tip — skip the editor for re-exports.** After the first
> in-editor export, subsequent rebuilds can run from the CLI:
> ```bash
> gdvm run -- --headless --export-release "Web" export/web/index.html
> ```
> The preset name (`"Web"`) must match the one configured in
> Step 8. Paths are relative to the directory containing
> `project.godot`. See the CLI cheatsheet at the end of this doc.
> Upstream flag reference (`--export-release` / `--export-debug` /
> `--export-pack`):
> https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html#doc-exporting-projects
> (`--headless` itself is documented separately in the
> [Godot CLI tutorial](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html).)

> **Gotcha — `python3 -m http.server` does NOT send COOP/COEP
> headers.** The basic server is fine for a smoke test (Godot's
> threading falls back gracefully), but if you see threading
> warnings in the browser console, the issue isn't your build —
> it's the dev server. itch.io's SharedArrayBuffer checkbox fixes
> this in production.

> **Gotcha — browser cache.** After a re-export, hard-reload
> (Cmd-Shift-R / Ctrl-Shift-R) so the browser picks up the new
> `.wasm` and `.pck`.

---

## Step 10 — Install butler and upload to itch.io

**butler** is itch.io's official CLI for uploading builds. Faster
and more reliable than the web upload form, and the only sane way
to push updates during a jam.

### 10a. Install butler

Upstream references:

- **Source repo:** https://github.com/itchio/butler
- **Install docs:** https://itch.io/docs/butler/installing.html#on-macos
- **API / command docs:** https://itchio.github.io/butler/

**macOS — automation-friendly install via broth (recommended for
this playbook):** itch.io publishes butler at fixed `broth.itch.zone`
URLs explicitly designed for CI / scripted installs ("the broth
URLs are fixed and can be safely embedded directly in your
scripts"). No sign-in required. Use the **`darwin-universal`** fat
binary so the same command works on Intel and Apple Silicon.

Follows the canonical sequence at
https://itch.io/docs/butler/installing.html (Downloading →
Installing → Automation-friendly way → Appendix: Finding butler).

1. **Download + extract + mark executable** (upstream docs:
   extract to `~/bin`, `chmod +x ~/bin/butler`):
   ```bash
   mkdir -p ~/bin
   curl -L -o /tmp/butler.zip https://broth.itch.zone/butler/darwin-universal/LATEST/archive/default
   unzip /tmp/butler.zip -d ~/bin/
   chmod +x ~/bin/butler
   ```
2. **Add `~/bin` to PATH.** Upstream docs target bash and say:
   *"Edit `~/.bash_profile`, append `export PATH="$PATH:$HOME/bin"`,
   create the file if missing, then close and restart the terminal."*
   - Modern macOS defaults to **zsh** (since Catalina, 2019). On
     zsh, use `~/.zshrc` instead of `~/.bash_profile`:
     ```bash
     echo 'export PATH="$PATH:$HOME/bin"' >> ~/.zshrc
     source ~/.zshrc
     ```
   - If you're still on bash, use the upstream-documented file:
     ```bash
     echo 'export PATH="$PATH:$HOME/bin"' >> ~/.bash_profile
     source ~/.bash_profile
     ```
   - Skip this step entirely if `echo $PATH | tr ':' '\n' | grep -qx "$HOME/bin"`
     returns true (`~/bin` already on PATH).
3. **Verify:**
   ```bash
   butler version
   ```
   Expected output (per upstream docs):
   `v15.24.0, built on Dec 12 2024 @ 17:12:35, ref <git-sha>`
   (version + date vary).

URL pattern: `https://broth.itch.zone/butler/<channel>/LATEST/archive/default`.
Available stable channels (per the broth index at
https://broth.itch.zone/butler): `darwin-amd64`, `darwin-arm64`,
`darwin-universal`, `linux-amd64`, `linux-arm64`, `windows-amd64`.
The `-arm64` / `-amd64` slims are smaller (~half the size of
`-universal`) if disk footprint matters; for a tool used briefly
during uploads, the universal binary is the safer default.

**macOS — direct download via browser (alternative):**

1. Download the macOS zip from https://itchio.itch.io/butler (sign-in
   to itch.io required; pick the `darwin-amd64` zip on Intel,
   `darwin-arm64` on Apple Silicon, or `darwin-universal` for
   either).
2. Extract and move the binary to `~/bin`:
   ```bash
   mkdir -p ~/bin
   unzip ~/Downloads/butler-darwin-*.zip -d ~/bin/
   chmod +x ~/bin/butler
   ```
3. Add `~/bin` to your PATH (same as step 2 of the broth method
   above):
   ```bash
   echo 'export PATH="$PATH:$HOME/bin"' >> ~/.zshrc
   source ~/.zshrc
   ```
   (Or `~/.bash_profile` for bash; matches upstream docs.)
4. Verify: `butler version`.

**Already have the itch.io desktop app installed?** It bundles
butler at
`~/Library/Application Support/itch/broth/butler/versions/<version>/butler`.
You can symlink that into `~/bin` instead of downloading separately.

**Homebrew tap (alternative, not referenced in upstream docs):** A
community tap `itchio/butler/butler` exists if you prefer a
one-liner — `brew install itchio/butler/butler`. Upstream butler
docs don't mention it, so prefer the direct download above as the
default.

**Windows:** **(unverified)**

Download the zip from https://itchio.itch.io/butler (`windows-amd64`),
extract to `C:\butler\`, and add `C:\butler\` to your PATH. Verify:

```powershell
butler version
```

### 10b. Log in

```bash
butler login
```

This opens a browser; copy the displayed API key back into the
terminal. Stored locally in:

- **macOS:** `~/Library/Application Support/itch/butler_creds`
  (butler 15.27.0 writes here, not the previously-documented
  `~/.config/itch/butler_creds` XDG path)
- **Windows:** `%APPDATA%\itch\butler_creds` **(unverified)**

### 10c. Create the itch.io project page (web UI, cross-platform)

> **No CLI / API shortcut exists for this step.** The itch.io
> [server-side API](https://itch.io/docs/api/serverside) is
> read-only for game data — endpoints like `/profile/games`,
> `/games/<id>/download_keys`, and `/games/<id>/purchases` list and
> inspect existing projects, but **there is no `POST /games`
> endpoint to create one**. butler `push` only uploads to projects
> that already exist. The web-UI page creation below is unavoidable
> for the first push *per project*; every subsequent build is
> CLI-only via `butler push`.

1. https://itch.io → top-right → **Upload new project**.
2. **Title** — placeholder is fine for a draft.
3. **Project URL** — slug; this becomes `<itch-username>/<slug>`.
4. **Classification** = Games.
5. **Kind of project** = HTML.
6. **Pricing** = No payments / pay-what-you-want / paid — your call.
7. **Uploads** — leave empty for now; butler pushes in 10d.
8. **This file will be played in the browser** = checked on the
   uploaded build (after butler push).
9. **SharedArrayBuffer support** = checked (under the embed
   options). Required for Godot 4 HTML5 threading.
10. **Embed options** — set viewport (e.g., 1280×720), fullscreen
    button on.
11. **Visibility & access** = **Draft** for now (Public when ready).
12. **Save**.

### 10d. Push the build via butler

```bash
butler push <project-dir>/export/web <itch-username>/<slug>:html5
```

The `:html5` is a channel name — pick a stable name and reuse it for
future updates of the same target.

### 10e. Verify in browser

Reload the itch.io project page (still in Draft is fine; the page
preview shows the build to the page owner). Click play.

> **Gotcha — channel naming.** Use `:html5`, `:windows`, `:macos`,
> `:linux` — itch.io infers platform tags from these. A typo creates
> a new channel rather than failing; check the page's Uploads list.

> **Gotcha — page must be Public for non-owners.** Draft pages are
> viewable only by the project owner. Share with testers via the
> **Restricted** visibility + access codes if you need feedback
> before going Public.

---

## Troubleshooting / gotchas log

Add here as new gotchas surface across future projects.

- **Template version mismatch on export** — "No export template
  found at expected path" → Step 6, re-download templates matching
  the editor version (and remember that `gdvm pin`-ing a new version
  needs a fresh template download).
- **Wrong Godot version launches** — `gdvm run` reads `.gdvmrc` from
  the current directory. If the wrong version opens, `cd` into
  `<project-dir>` first, or check `cat .gdvmrc` to confirm the
  pinned version is what you expect.
- **Editor opens to Project Manager instead of the project** — cwd
  is wrong, or `project.godot` is missing/malformed. Verify with
  `ls project.godot` and re-run `gdvm run -- -e` from `<project-dir>`.
  Worst case, pass `--path` explicitly:
  `gdvm run -- -e --path <project-dir>/project.godot`.
- **"Can't run project: no main scene defined in the project."** —
  you ran `gdvm run` (without `-e`) on a project that has no main
  scene set. `gdvm run` tries to *run* the project; use `gdvm run -- -e`
  (or `godot -e` via the gdvm shim) to open the editor instead.
- **`butler push` says "no changes"** — butler diffs against the
  previous push. Force a re-push by bumping `export_presets.cfg`
  (or just trust butler; it's usually right).
- **HTML5 build is silent in browser** — autoplay policies. Most
  browsers require a user gesture (click) before audio starts.
  Godot's default HTML shell handles this with a play button
  overlay.
- **"Failed to load resource: cross-origin"** — COOP/COEP not set.
  itch.io SharedArrayBuffer checkbox (Step 10). For local dev, use
  a server that sets the headers (e.g., a small Node script or the
  `http-server` npm package with the `--cors` flags), not
  `python3 -m http.server`.
- **`.gitignore` rules not applied to already-tracked files** —
  gitignore is for *untracked* files. If something slipped in
  before being ignored, `git rm --cached <path>` to untrack, then
  commit.

## Per-OS quick reference

| Task | macOS | Windows |
|---|---|---|
| Install gdvm | `curl -sSL https://gdvm.io/install.sh \| bash` | `powershell -NoProfile -Command "(iwr -useb 'https://gdvm.io/install.ps1.txt').Content \| iex"` |
| Install Godot version | `gdvm install stable` | `gdvm install stable` *(unverified)* |
| Pin project version | `gdvm pin stable` (writes `.gdvmrc`) | same *(unverified)* |
| Launch Godot | `gdvm run` (from project dir) | `gdvm run` *(unverified)* |
| Project dir | `~/dev/<name>` | `$HOME\dev\<name>` *(unverified)* |
| Templates path | `~/Library/Application Support/Godot/export_templates/` | `%APPDATA%\Godot\export_templates\` *(unverified)* |
| butler install | `curl -L -o /tmp/butler.zip https://broth.itch.zone/butler/darwin-universal/LATEST/archive/default` → unzip to `~/bin` (canonical source: https://github.com/itchio/butler) | Same pattern, swap `darwin-universal` for `windows-amd64` *(unverified)* |
| butler creds | `~/Library/Application Support/itch/butler_creds` | `%APPDATA%\itch\butler_creds` *(unverified)* |
| Local HTTP serve | `python3 -m http.server 8000` | `python -m http.server 8000` *(unverified)* |

## Godot CLI cheatsheet

Most workflows live in the editor, but the CLI is the right call for
automation (re-exporting from a script, CI, headless tests). Run
through `gdvm run` so the pinned version is used; everything after
`gdvm run` is passed straight to Godot.

| Use case | Command |
|---|---|
| Launch the editor for this project | `gdvm run -- -e` (from project dir) — `--` is required to pass `-e` through to godot |
| Run the game (no editor) | `gdvm run` (from project dir, after a main scene is set) |
| Run a specific scene | `gdvm run -- scenes/Main.tscn` |
| Headless (no window, no audio) | `gdvm run -- --headless …` |
| Export release build | `gdvm run -- --headless --export-release "<PresetName>" <output-path>` |
| Export debug build | `gdvm run -- --headless --export-debug "<PresetName>" <output-path>` |
| Run a GDScript as a tool | `gdvm run -- -s <script.gd>` (script must extend `SceneTree` / `MainLoop`) |
| Syntax-check a script | `gdvm run -- --check-only -s <script.gd>` |
| Verbose / quiet | (append to passthrough: `… -- --verbose` / `… --quiet`) |
| Quit after first iteration (CI) | (append: `… -- --quit` / `--quit-after N`) |

> **Gotcha — preset names are exact strings.** `"Web"` is the
> default for the HTML5 preset added in Step 8. If you renamed it,
> use that exact string (case-sensitive).

> **Gotcha — export paths are relative to `project.godot`,** not the
> current working directory. `export/web/index.html` is interpreted
> from the project root.

Full reference: https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html

## Related

- `godot-itch-ci-cd.md` — CI/CD companion to this playbook. Replaces
  the manual Steps 9 + 10d with GitHub Actions (`firebelley/godot-export`
  + butler) once the manual flow is fluent.
- `../game-mechanics-and-genres.md` — design palette (verbs × genres ×
  settings) for picking a project concept.
- `../game-dev-patterns.md` — runtime architecture / engineering
  patterns once the project exists.
- `../incremental-games.md` — case studies in solo-dev scope for the
  incremental genre.
- Godot Engine docs: https://docs.godotengine.org/en/stable/
- Godot CLI tutorial: https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- Godot project organization (folder layout, naming): https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html
- Godot VCS best practices (gitignore / gitattributes / LFS): https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html
- Canonical Godot.gitignore (github/gitignore): https://github.com/github/gitignore/blob/main/Godot.gitignore
- gdvm (Godot Version Manager): https://github.com/adalinesimonian/gdvm
- itch.io butler docs: https://itch.io/docs/butler/
- butler source repo: https://github.com/itchio/butler
- butler API / command docs: https://itchio.github.io/butler/
- Godot exporting projects (presets, templates, CLI export flags):
  https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html#doc-exporting-projects
- Godot HTML5 export reference:
  https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html
