# External Editor (Godot ↔ VS Code)

Created: 2026-05-17

Operational playbook for using VS Code as the GDScript editor while
keeping Godot as the engine / scene IDE. Wrapper-script approach
(rather than the built-in "select VS Code" option) because the
wrapper opens the project folder as a workspace first, then jumps
to the file — without that, the godot-tools LSP doesn't activate
and you get a fancy notepad.

## Tradeoffs

- **Setup:** ~15–45 min including first-launch debugging.
- **Two apps to run side by side**, with cmd-tab between them.
- **LSP quality:** the godot-tools extension's GDScript language server is weaker than Godot's built-in script editor — the built-in *is* the engine and knows scenes / nodes / resources natively. VS Code knows what the LSP socket reports.
- **Text-editing parity:** vim mode, multi-cursor, find-in-files, themes, project-wide search, git, terminal, full extension ecosystem.
- **Team neutral:** Godot's external-editor config is per-user (stored in `editor_settings-*.tres` in user data dir, not in `project.godot`). Teammates can use Godot built-in, Vim, Rider, whatever — this setup doesn't affect them.

## macOS setup

### Prerequisites

- Godot installed (4.5+ recommended for auto-flag detection of common editors)
- VS Code installed
- VS Code registered as the default `vscode://` URI handler (default behavior on install — no action needed)

### Step 1 — Install the Godot Tools extension in VS Code

Search VS Code Marketplace for **"Godot Tools"** (publisher: `geequlim`; source: [github.com/godotengine/godot-vscode-plugin](https://github.com/godotengine/godot-vscode-plugin)). This is the GDScript LSP client. Without it, the wrapper script just opens a text file with no completions — i.e. the integration is pointless. **Install this first.**

The extension's LSP requires the Godot editor to be **running with the project open** — the language server is hosted by the Godot editor on a local port (default 6005). Start Godot first, then VS Code.

### Step 2 — Write the wrapper script

Save as `~/bin/godot-vscode-open.sh` (or anywhere on disk — path is referenced from Godot's config, doesn't need to be on PATH):

```bash
#!/bin/bash

FILE_PATH="$1"
LINE="$2"
COLUMN="$3"

# Get the Godot project directory
PROJECT_DIR=$(dirname "$FILE_PATH")

# Traverse up to find project.godot
while [[ "$PROJECT_DIR" != "/" ]]; do
    if [[ -f "$PROJECT_DIR/project.godot" ]]; then
        break
    fi
    PROJECT_DIR=$(dirname "$PROJECT_DIR")
done

# Open folder first, then goto file
open "vscode://file/${PROJECT_DIR}/" && sleep 0.2 && open "vscode://file/${FILE_PATH}:${LINE}:${COLUMN}"
```

Then make it executable:

```bash
chmod +x ~/bin/godot-vscode-open.sh
```

**What the script does** (in plain English):

1. Receives file path + line + column as `$1 $2 $3` — these come from Godot's placeholder substitution.
2. Walks up parent directories looking for `project.godot` (the marker file that identifies a Godot project root). Same pattern git uses with `.git`, npm with `package.json`.
3. Tells VS Code via the `vscode://` URI scheme to open the project root as a workspace folder.
4. Sleeps 200ms (race-condition workaround — VS Code's folder-open is async; jumping to the file too fast can land it without workspace context, killing the LSP).
5. Tells VS Code to open the specific file at the cursor position.

### Step 3 — Configure Godot

In Godot: **Editor → Editor Settings → Text Editor → External**

- **Use External Editor:** ☑️ check the box
- **Exec Path:** `/Users/<you>/bin/godot-vscode-open.sh` (absolute path, no `~`)
- **Exec Flags:** `{file} {line} {col}`

Save. Restart Godot if it doesn't pick up the change.

### Step 4 — Verify

1. Open any Godot project.
2. Double-click a `.gd` script in the FileSystem dock.
3. **Expected:** VS Code opens the project folder + jumps to the script at line 1.
4. Trigger a runtime error (e.g. add `print(undefined_var)` and run the scene). Click the error in Godot's debugger.
5. **Expected:** VS Code jumps to the exact line of the error.
6. **Expected:** godot-tools extension shows completions when you type `_ready` or similar — confirming the LSP is connected.

## Using Cursor instead of VS Code

Cursor is a VS Code fork with AI features (Tab completions, Composer,
Chat) baked in. Same extension ecosystem, same UX, different URI
scheme.

### What changes

Only the URI scheme. Everything else — wrapper structure, godot-tools
extension, Godot config — is identical.

Swap `vscode://` for `cursor://` in the wrapper:

```bash
open "cursor://file/${PROJECT_DIR}/" && sleep 0.2 && open "cursor://file/${FILE_PATH}:${LINE}:${COLUMN}"
```

The `chmod +x`, the Godot Editor Settings, the godot-tools extension
install (Cursor ships with the VS Code Marketplace — search for
`godot-tools` the same way) all apply unchanged.

### Notes

- Cursor's defaults are AI-forward (Tab completions on, suggestions
  in-editor, agent-driven multi-file edits available). Per-language
  and per-workspace settings let you scope or disable AI features
  if you want a quieter editing surface for `.gd` files.
- VS Code with godot-tools + an explicit Copilot toggle is the more
  conservative default — AI is opt-in per action rather than
  on-by-default.
- Both work identically with Godot's external-editor flow once the
  URI scheme is swapped.

## Common gotchas

### "Nothing happens when I click a script"

- Check that the wrapper script is `chmod +x`'d.
- Try running it manually from terminal: `~/bin/godot-vscode-open.sh /absolute/path/to/script.gd 1 1` — should open VS Code. If not, debug the script first.
- Check Godot's external-editor toggle is actually on.

### "VS Code opens the file but no completions / red squiggles"

- godot-tools extension not installed, or installed but the LSP didn't start.
- The LSP needs Godot to be **running** — it's hosted by the Godot editor on a local port. Open Godot, then VS Code; reverse order may fail.
- LSP port can be checked: Godot **Editor → Editor Settings → Network → Language Server** (default port 6005).

### "Race condition — file opens before the workspace"

- The `sleep 0.2` is the fudge. On a cold VS Code (not running yet), 0.2s isn't enough.
- Workaround: open VS Code manually before starting work for the day. Or bump the sleep to `0.5` (slower per click but more reliable).

### "Walks all the way to `/` if file is not in a Godot project"

- Bug in the script — silent failure mode that tries to open `/` as a workspace.
- Optional guard:

  ```bash
  if [[ "$PROJECT_DIR" == "/" ]]; then
      echo "No project.godot found above $FILE_PATH" >&2
      exit 1
  fi
  ```

  Insert after the `while` loop. Harmless when working in a Godot project; useful when accidentally pointed at a non-project file.

## Optional improvements

### Replace `sleep` with AppleScript observation

The `sleep 0.2` is a fragile race-condition workaround. A more robust pattern: use AppleScript to detect when VS Code has actually opened the folder, then jump to the file. More complex, more reliable.

Skip unless the `sleep 0.2` is biting you regularly. Personal-use tolerable; would not survive code review.

### Bind a keybind in VS Code to "reveal in Godot"

Inverse direction — given a script open in VS Code, jump back to the Godot scene that uses it. Not built into the godot-tools extension by default; can be approximated with a keybind that runs an `open -a Godot` command. Marginal value; only set up if you find yourself wanting it.

## Resources

- **Godot — Using an external text editor (official docs)**
  https://docs.godotengine.org/en/stable/tutorials/editor/external_editor.html
  *The canonical reference for the External Editor settings + placeholder substitution table (`{project}`, `{file}`, `{line}`, `{col}`).*
- **Godot Tools — VS Code extension (official Godot org repo)**
  https://github.com/godotengine/godot-vscode-plugin
  *Source repo for the Godot Tools extension (Marketplace publisher: `geequlim`). Provides the GDScript LSP client, scene-aware completions, syntax highlighting, and debugger integration. README covers full feature list, settings, and troubleshooting.*

## Notes on other platforms

This playbook is **macOS only**. The wrapper script uses `open` (macOS-specific) and the `vscode://` URI handler (cross-platform but invoked via `open` here).

Linux equivalent would use `xdg-open` instead of `open`; Windows would use `start` or PowerShell. The structure (walk-up to find `project.godot`, open folder then file) ports cleanly — the OS-specific bits are just the launcher command.

Linux / Windows sections to be added when contributors verify those setups.

</content>
</invoke>