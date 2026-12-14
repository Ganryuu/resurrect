# resurrect

Sometimes my battery dies, or I close a terminal window by mistake, and I lose my whole
setup: the windows, how they were organized, and the agents running in them. `resurrect`
gets it all back with one command:

```sh
resurrect restore
```

Every terminal tab and zellij session reopens, with each coding agent back on the conversation
it had open:

| Agent           | Reopened with              |
|-----------------|----------------------------|
| Claude Code     | `claude --resume <id>`     |
| Codex           | `codex resume <id>`        |
| OpenCode        | `opencode --session <id>`  |
| Antigravity CLI | `agy --conversation <id>`  |

One Python file, no dependencies.

## Install

```sh
pipx install term-resurrect      # or: uv tool install term-resurrect
resurrect autosave on
```

Or without a package manager, as it is a single file:

```sh
curl -fsSL https://raw.githubusercontent.com/ganryuu/resurrect/main/resurrect -o ~/.local/bin/resurrect
chmod +x ~/.local/bin/resurrect
resurrect autosave on
```

## Use

```
resurrect restore [N] [--dry-run]   reopen what was open and isn't now
resurrect save                      snapshot now
resurrect show [N]                  the live snapshot and the history, or all of snapshot N
resurrect autosave on|off           snapshot every minute (systemd user timer)
```

## How it works

Every minute it records:

- each terminal tab or window: its folder, and whether it runs an agent or a zellij client
- each zellij session's layout (`zellij action dump-layout`), with each agent pane tied to its conversation
- which conversation each agent has open:
  - Claude Code: `~/.claude/sessions/<pid>.json`
  - Codex: the rollout file it has open, or `codex resume <id>` on its command line, or else the
    newest terminal thread in `~/.codex/sessions` written in its folder since it started
  - OpenCode: `--session <id>` on its command line, or else the newest session in
    `~/.local/share/opencode/opencode.db` updated in its folder since it started
  - Antigravity CLI: the lock file it holds, `~/.gemini/antigravity-cli/presence/<id>.lock`, or
    else `--conversation <id>` on its command line

Once those terminals are gone (dead battery, reboot, logout), that snapshot moves into the
history, so the terminals you open afterwards can't overwrite it. `restore` reopens every saved
tab, rebuilds the zellij sessions from their layouts and resumes each agent wherever it was. An
agent that hadn't started a conversation comes back fresh.
Anything still running is left alone, so running it twice is safe.

The history keeps the last 20 snapshots, one for each time the terminals went down; `show`
numbers them, newest first. `restore` takes the one not restored yet and asks which if there
are several; `restore N` reopens any of them. A terminal that only ever held empty shells in
your home folder leaves nothing behind.

State lives in `~/.local/state/resurrect/`.

## Terminals

| Terminal                                       | Tabs reopen as         | Tested                           |
|------------------------------------------------|------------------------|----------------------------------|
| gnome-terminal                                 | tabs in one new window | yes                              |
| alacritty, xterm                               | a window each          | yes                              |
| kitty, wezterm, ghostty, foot, konsole, ptyxis | a window each          | no: written from their manuals   |

`restore` uses the terminal the snapshot was taken in. If that one isn't installed anymore it
uses the terminal you run it from, and else any of these that it finds.

## Requirements

Linux with systemd, Python 3.8+, one of the terminals above and `ss` (iproute2). Tested with
zellij 0.44, Claude Code 2.1, Codex 0.163, OpenCode 1.18 and Antigravity CLI 1.5; all are
optional.

## Limits

- In gnome-terminal all tabs reopen in one window: it doesn't expose which tab was in which
  window. In the other terminals every tab reopens as a window, also where the terminal has tabs.
- Shell tabs come back in their folder but don't re-run what was running in them. Other
  commands in zellij panes wait for Enter, as zellij does after a crash.
- Two agent panes of the same kind in the same folder and the same zellij tab are matched in
  screen order, so they can swap places.
- Codex (with its background server) and OpenCode don't say which conversation a terminal shows,
  so it's inferred from what was written in that folder since it started. Two of them open in
  the same folder can swap conversations, and one that resumed a conversation and hasn't
  written to it since comes back fresh.
- Antigravity means its terminal agent, `agy`: windows of the Antigravity IDE aren't reopened.
- The session files of all four agents are internals and may change between versions.

## License

MIT
