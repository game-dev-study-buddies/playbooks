---
last_verified: null
platforms_verified: []
unverified:
  - all sections (written from upstream docs, not yet run end-to-end)
sources:
  - https://github.com/firebelley/godot-export (v7.0.0, released 2025-08-22)
  - https://itch.io/docs/butler/login.html
  - https://itch.io/docs/butler/pushing.html
  - https://github.com/godotengine/godot/releases
---

# Godot → itch.io CI/CD — Playbook + Decision Guide

Created: 2026-05-17

Companion to [`godot-project-setup.md`](godot-project-setup.md). The
setup playbook walks you through manual export + manual `butler
push`; this one replaces Steps 9 and 10d with GitHub Actions
automation, with a decision section up front so you can skip it
entirely if your project isn't there yet.

YAML examples are illustrative — expect at least one correction on
the first real run.

## When CI/CD is worth it

Honest gate. CI/CD for a small game has real maintenance cost
(token rotation, runner config, version-pin churn, build-time vs.
wait-time). For most pre-launch solo dev, it's not worth setting up.

**Skip CI/CD if any of these apply:**

- Solo dev, jam-pace work, single platform (HTML5 only)
- Fewer than ~10 releases per month
- "Did I forget to push?" hasn't bitten you yet
- You're still learning the manual flow (do that first — automating
  a process you don't understand makes failures opaque)

**Set up CI/CD when:**

- Multi-platform builds (Windows + macOS + Linux + Web)
- Multiple collaborators (anyone-can-tag-a-release semantics)
- You're heading to Steam (steamcmd integration belongs in the
  same pipeline)
- Manual export takes more than ~5 min per release
- You want a portfolio asset showing you can wire up a real
  release pipeline

The setup playbook's manual flow is fine through ~10–20 releases of
a solo project. This playbook is the next step when the manual flow
starts costing more than it saves.

---

## Options landscape

| Option | Setup | Maint. | Learn-value | Best for |
|---|---|---|---|---|
| Local `make publish` script | 0 min | 0 | Low | Solo, jam, manual smoke-test step matters |
| **firebelley/godot-export** + butler step | ~30 min | Low | Medium | Recommended for Godot solo/small-team |
| Hand-rolled GH Actions | 1–2 hr | Medium | High | Learning, portfolio cred, full control |
| Self-hosted runner + butler | 2+ hr | High | Medium | Apple Silicon native builds, large binaries |
| **GameCI** | N/A | — | — | **Unity only — does not support Godot** |

### Per-option notes

**firebelley/godot-export** ([repo](https://github.com/firebelley/godot-export))
— GitHub Action that installs Godot + export templates and runs
the export for every preset in your `export_presets.cfg`. Active
maintenance (35 releases, latest v7.0.0 from Aug 2025). Handles
the editor + templates plumbing for you; you still write the
`butler push` step. Right call for most Godot solo/small-team
flows.

**Hand-rolled GH Actions** — Pure YAML, no third-party action.
Download Godot binary + templates via `curl`, run headless export,
install butler via broth URL, push. ~2× the YAML but you understand
every step. Worth doing once for the learning value; switch to
firebelley afterwards if maintenance burden gets annoying.

**GameCI** ([game.ci](https://game.ci)) — Unity-focused, no Godot
support as of 2026-05-17. If you're on Unity, their `unity-builder`
+ `steam-deploy` actions are the de-facto choice. Ignore for Godot
work.

**Self-hosted runner** — Worth considering if (a) you need native
macOS/Apple Silicon builds (GH Actions' macOS runners are Intel for
the free tier and slow), or (b) your build output is large enough
that GH Actions storage egress costs matter. Not the first move.

**Local `make publish`** — The setup playbook's Step 9 + Step 10d
wrapped in a one-line Makefile target. Still the right call until
the moment you actually want automation. Don't skip past this just
because CI/CD sounds more "professional."

---

## Shared prereqs

These apply to both Playbook A and B.

### 1. GitHub repo

The setup playbook's optional Step 5 push gets you here. If the
project is local-only, push it first:

```bash
gh repo create <owner>/<project-name> --private --source=. --push
```

### 2. Manual flow validated first

Complete Steps 6–9 of [`godot-project-setup.md`](godot-project-setup.md)
locally before automating. The CI/CD pipeline is just the manual
steps wrapped in YAML — debugging "did the export work in CI?" is
brutal if you've never seen the export work locally.

### 3. butler API key as a GitHub secret

This is the credential CI will use for `butler push`. Generate
once, store as a repo secret, never paste anywhere else.

1. Visit https://itch.io/user/settings/api-keys
2. Either:
   - Use the existing key with source `wharf` (auto-generated when
     you ran `butler login` locally), or
   - **Generate a new key dedicated to CI** (recommended — separate
     blast radius if it leaks)
3. Copy the key value.
4. In GitHub: **Repo → Settings → Secrets and variables → Actions
   → New repository secret**
   - Name: `BUTLER_API_KEY`
   - Value: paste the key
5. Click **Add secret**.

> **Gotcha — burned keys.** Per [upstream docs](https://itch.io/docs/butler/login.html):
> "if [your API key] appears in a public build log, consider it
> burned and revoke it immediately from the API keys page." GitHub
> Actions secrets are auto-redacted from logs, but `echo
> $BUTLER_API_KEY` in a step will still leak via certain output
> patterns. Don't print it.

### 4. Decide on a Godot version pin

The `.gdvmrc` file (Step 2 of setup playbook) pins the local Godot
version, but CI runners don't read it. You'll hard-code the version
in the workflow YAML and bump it manually when you upgrade Godot
locally. For the playbook examples below, assume Godot **4.6.2-stable**.

Release artifact URLs (GitHub releases is the primary distribution
as of 2026):

- Editor (Linux headless): `https://github.com/godotengine/godot/releases/download/4.6.2-stable/Godot_v4.6.2-stable_linux.x86_64.zip`
- Export templates: `https://github.com/godotengine/godot/releases/download/4.6.2-stable/Godot_v4.6.2-stable_export_templates.tpz`

Older Godot docs and the firebelley README reference `downloads.tuxfamily.org`
mirrors; both work but GitHub releases is canonical now.

---

## Playbook A — firebelley/godot-export + butler push

**Recommended for most Godot projects.** Handles the Godot binary
+ templates plumbing; you write the `butler push` step.

### Create the workflow file

Path: `.github/workflows/itch-publish.yml`. Trigger on git tag push
(`v*`) + manual dispatch.

```yaml
name: Build and publish to itch.io

on:
  push:
    tags:
      - "v*"
  workflow_dispatch: {}

jobs:
  publish:
    name: Export Web build and push to itch.io
    runs-on: ubuntu-latest
    env:
      BUTLER_API_KEY: ${{ secrets.BUTLER_API_KEY }}
      ITCH_USER: <itch-username>
      ITCH_GAME: <slug>
    steps:
      - uses: actions/checkout@v4

      - name: Export Godot project
        uses: firebelley/godot-export@v7.0.0
        with:
          godot_executable_download_url: https://github.com/godotengine/godot/releases/download/4.6.2-stable/Godot_v4.6.2-stable_linux.x86_64.zip
          godot_export_templates_download_url: https://github.com/godotengine/godot/releases/download/4.6.2-stable/Godot_v4.6.2-stable_export_templates.tpz
          relative_project_path: ./
          archive_output: false
          cache: true

      - name: Install butler
        run: |
          mkdir -p $HOME/bin
          curl -L -o /tmp/butler.zip https://broth.itch.zone/butler/linux-amd64/LATEST/archive/default
          unzip /tmp/butler.zip -d $HOME/bin/
          chmod +x $HOME/bin/butler
          echo "$HOME/bin" >> $GITHUB_PATH

      - name: Verify butler
        run: butler version

      - name: Push web build to itch.io
        run: butler push ./export/web ${ITCH_USER}/${ITCH_GAME}:html5
```

Substitute `<itch-username>` and `<slug>` with the values from
Step 10c of the setup playbook (the project page must exist on
itch.io before the first push — see the "no API alternative"
gotcha there).

### Trigger a release

```bash
git tag v0.1.0
git push origin v0.1.0
```

Or trigger manually: **Actions tab → Build and publish to itch.io
→ Run workflow**.

### What to expect

- **First run**: ~3–5 min. Most of that is downloading the Godot
  binary + export templates (~400 MB combined).
- **Subsequent runs with `cache: true`**: ~1–2 min. The firebelley
  action caches the Godot install across runs.
- **butler push**: ~5–30 sec depending on build size and broth
  patching efficiency.

### Verify

Reload the itch.io project page (still in Draft is fine). The new
build should appear under Uploads. Click play to confirm it loads.

---

## Playbook B — Hand-rolled GitHub Actions

Pure YAML, no third-party Godot action. More YAML, but every step
is visible. Worth doing once for the learning value.

```yaml
name: Build and publish to itch.io (hand-rolled)

on:
  push:
    tags:
      - "v*"
  workflow_dispatch: {}

env:
  GODOT_VERSION: 4.6.2-stable
  GODOT_PLATFORM: linux.x86_64

jobs:
  publish:
    runs-on: ubuntu-latest
    env:
      BUTLER_API_KEY: ${{ secrets.BUTLER_API_KEY }}
      ITCH_USER: <itch-username>
      ITCH_GAME: <slug>
    steps:
      - uses: actions/checkout@v4

      - name: Install Godot headless
        run: |
          mkdir -p $HOME/godot
          curl -L -o /tmp/godot.zip \
            https://github.com/godotengine/godot/releases/download/${GODOT_VERSION}/Godot_v${GODOT_VERSION}_${GODOT_PLATFORM}.zip
          unzip /tmp/godot.zip -d $HOME/godot/
          mv $HOME/godot/Godot_v${GODOT_VERSION}_${GODOT_PLATFORM} $HOME/godot/godot
          chmod +x $HOME/godot/godot
          echo "$HOME/godot" >> $GITHUB_PATH

      - name: Install export templates
        run: |
          mkdir -p $HOME/.local/share/godot/export_templates
          curl -L -o /tmp/templates.tpz \
            https://github.com/godotengine/godot/releases/download/${GODOT_VERSION}/Godot_v${GODOT_VERSION}_export_templates.tpz
          unzip /tmp/templates.tpz -d $HOME/.local/share/godot/export_templates/
          # Templates extract to "templates/"; rename to match Godot's expected version dir
          mv $HOME/.local/share/godot/export_templates/templates \
             $HOME/.local/share/godot/export_templates/${GODOT_VERSION/-/.}

      - name: Pre-create export output dir
        run: mkdir -p export/web

      - name: Export Web build
        run: |
          godot --headless --export-release "Web" export/web/index.html
          ls -la export/web/

      - name: Install butler
        run: |
          mkdir -p $HOME/bin
          curl -L -o /tmp/butler.zip https://broth.itch.zone/butler/linux-amd64/LATEST/archive/default
          unzip /tmp/butler.zip -d $HOME/bin/
          chmod +x $HOME/bin/butler
          echo "$HOME/bin" >> $GITHUB_PATH

      - name: Push web build to itch.io
        run: butler push ./export/web ${ITCH_USER}/${ITCH_GAME}:html5
```

> **Gotcha — export template directory naming.** Godot expects the
> templates at `~/.local/share/godot/export_templates/<version>.<status>/`
> (e.g. `4.6.2.stable`), but the `.tpz` extracts to a generic
> `templates/` folder. The `mv` step above renames it. The exact
> directory format Godot expects has churned across releases —
> verify with a local `ls ~/Library/Application Support/Godot/export_templates/`
> (on macOS) to see what your locally-installed editor uses, and
> match that pattern in CI.

> **Gotcha — `export/web/` must exist before export.** Same as the
> manual flow (Step 7 of setup playbook): Godot won't auto-create
> the parent directory.

---

## Future — Steam

When you ship to Steam, the same pipeline shape applies, just swap
butler for `steamcmd` (or use a wrapper action).

**Canonical option:** [`game-ci/steam-deploy`](https://github.com/game-ci/steam-deploy)
GitHub Action. Handles `steamcmd` install + auth + upload. Auth
requires a Steam Guard MFA seed stored as a secret — first-time
setup is mildly annoying (you generate a `ssfn*` file from
steamcmd, store it as a secret, the action mounts it).

**Workflow shape** (don't copy-paste; placeholder for future use):

```yaml
- uses: game-ci/steam-deploy@v3
  with:
    username: ${{ secrets.STEAM_USERNAME }}
    configVdf: ${{ secrets.STEAM_CONFIG_VDF }}  # ssfn auth blob
    appId: ${{ secrets.STEAM_APP_ID }}
    buildDescription: "v${{ github.ref_name }}"
    rootPath: ./export/windows
    depot1Path: .
    releaseBranch: prerelease
```

Steam pre-reqs (none of which are CI work, but block the pipeline):

- **Steamworks Partner account** ($100 one-time per app)
- **App ID** issued by Steam after submission
- **Depot configuration** in Steamworks (defines what files go in
  the build)
- **Release branch** (`prerelease` is the safe default; promote to
  `default` to ship)

Not relevant until you actually have a Steam page approved.

---

## Troubleshooting / known gotchas

Same logging conventions as the setup playbook — add here as new
gotchas surface across future runs.

- **"401 Unauthorized" on butler push** — `BUTLER_API_KEY` secret
  missing or wrong. Verify the secret name matches exactly
  (case-sensitive) and that you copied the full key from the API
  settings page (no whitespace).
- **"No export template found at expected path"** — version pin
  drift. The `.gdvmrc` (local) and `GODOT_VERSION` env (CI) must
  match exactly, and the templates `.tpz` URL must match too. Bump
  all three together when upgrading Godot.
- **"Permission denied" on `godot --headless`** — `chmod +x` step
  missed or the Godot binary path is wrong. Common cause:
  filename mismatch (Godot ships as `Godot_v<version>_linux.x86_64`
  with no extension; the workflow renames it to `godot`).
- **Workflow runs but no upload appears on itch.io** — channel
  name typo (e.g. `:htm5` instead of `:html5`). butler creates a
  new channel rather than failing on typos; check the page's
  Uploads list and delete the orphan channel.
- **`actions/checkout@v4` doesn't fetch tags** — if your workflow
  needs the git tag value, add `fetch-depth: 0` and
  `fetch-tags: true`. Not needed for `${{ github.ref_name }}`
  (that's available from the trigger context).
- **Cache invalidation** — if `cache: true` (Playbook A) keeps
  serving stale Godot binaries after a version bump, the cache
  key may not include the version. Force-bust with a manual
  cache-key tweak or temporarily set `cache: false`.

---

## Related

- [`godot-project-setup.md`](godot-project-setup.md) — manual setup
  + export + butler push (do this first)
- [firebelley/godot-export](https://github.com/firebelley/godot-export)
  — recommended Godot CI action
- [butler push docs](https://itch.io/docs/butler/pushing.html)
- [butler CI auth docs](https://itch.io/docs/butler/login.html)
- [game-ci/steam-deploy](https://github.com/game-ci/steam-deploy) —
  Steam future-proofing
- [GameCI](https://game.ci) — Unity-only; included for completeness
- [GitHub Actions docs — environment secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
- [Godot CLI tutorial](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)
  — headless mode reference
- [Godot release artifacts](https://github.com/godotengine/godot/releases)
  — version-pin URL source
