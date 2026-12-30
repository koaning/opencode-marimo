# opencode-marimo

Some small utilities to give every OpenCode session its own live [marimo](https://marimo.io) notebook. It's somewhat inspired by what [Claude Science](https://www.anthropic.com/news/claude-science-ai-workbench) does, but *way* more open and customizable. 

![OpenCode chat on the left, the session's marimo notebook on the right](docs/images/session.png)

The agent pairs with the running kernel through the [marimo-pair](https://github.com/marimo-team/marimo-pair) skill,
so it runs cells and installs packages (sandboxed with uv) while you use the same notebook. We also bind notebooks to 
individual sessions, so you can rest easy that only one agent is working on a notebook at the same time. 

## Usage

- <kbd>Cmd</kbd>+<kbd>K</kbd> → **New marimo session**
- or click **marimo** in the session header, or type `/marimo` in any session

## Install

Requires OpenCode Desktop 2.2.5+ and [uv](https://docs.astral.sh/uv/). [marimo](https://docs.marimo.io/getting_started/installation/)
0.26+ is used when it's installed; otherwise notebooks run through `uvx marimo@latest`.

Add the plugin and the [marimo-pair](https://github.com/marimo-team/marimo-pair) skill catalog to
`~/.config/opencode/opencode.json` and restart OpenCode Desktop:

```jsonc
{
  "plugins": [{ "package": "opencode-marimo" }],
  "skills": ["https://raw.githubusercontent.com/marimo-team/marimo-pair/main/skills/"],
}
```

(Instead of `"skills"`, you can also install the skill locally with `npx skills add marimo-team/marimo-pair`.)

Pass `"options": { "command": "/path/to/marimo" }` if you want a specific marimo 0.26+ binary that isn't on a standard
path.

To run from a checkout instead, `bun install && bun run build` in the repo and point `"package"` at its path.

### Remote sessions (SSH)

Notebooks run on the machine that runs the session's OpenCode server, so a session on an SSH server gets its notebook
on that server, and the side pane reaches it through Desktop's own connection. The plugin has to be installed in both
places:

- **This machine**, as above: Desktop loads the plugin's interface from here.
- **The remote machine**: copy the plugin there (`rsync -a --exclude node_modules ./ host:opencode-marimo/`), add it
  and the `"skills"` URL above to that machine's `~/.config/opencode/opencode.json` (or copy
  `~/.agents/skills/marimo-pair`), and make sure it has uv. The server picks up the config change on its own.

Each server keeps its own notebooks and settings in `~/.local/state/opencode-marimo/state.json` on its machine.

## Settings

**Settings → marimo** (for notebooks on this machine; set a remote server's with `options`) (or <kbd>Cmd</kbd>+<kbd>K</kbd> → **marimo settings**) has a switch for
[marimo-studio](https://github.com/marimo-team/marimo-studio), which adds Notebook and Preview views for building
reports, slides and papers from the notebook's results. With it on, notebooks start through
`uvx --with marimo-studio marimo edit …`, and the session's agent is told to read Studio's instructions before it
builds views. Studio is experimental, so you can pin a version (`0.4.1` or `marimo-studio==0.4.1`) in the field under
the switch.

A notebook with no editor open shuts down after 30 minutes, which frees its kernel; open it from the session-header
menu to start it again. Change the minutes on the same page (this one applies right away; `0` keeps notebooks
running), or set `"idle"` in the plugin's `options`.

Changes apply the next time a notebook starts: stop it from the session-header menu and open it again. To turn Studio
on before you ever open Settings, add `"studio": true` (or a version) to the plugin's `options`.

Deleting a session releases its notebook and port, so another session can take it. Archiving a session stops its
notebook but keeps it bound.

## Develop

```sh
bun run dev        # rebuilds and reloads the GUI on save
bun run typecheck
```
