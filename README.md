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
| omp (oh-my-pi)  | `omp --resume <id>`        |

An agent that was cut off in the middle of its work is told to `continue`, so it picks up
where it stopped instead of waiting for you.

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
- whether each agent is in the middle of its turn
- which conversation each agent has open:
  - Claude Code: `~/.claude/sessions/<pid>.json`
  - Codex: the rollout file it has open, or `codex resume <id>` on its command line, or else the
    newest terminal thread in `~/.codex/sessions` written in its folder since it started
  - OpenCode: `--session <id>` on its command line, or else the newest session in
    `~/.local/share/opencode/opencode.db` updated in its folder since it started
  - Antigravity CLI: the lock file it holds, `~/.gemini/antigravity-cli/presence/<id>.lock`, or
    else `--conversation <id>` on its command line
  - omp: the session file it has open in `~/.omp/agent/sessions`, or else the session it noted
    for its terminal in `~/.omp/agent/terminal-sessions`, or `--resume <id>` on its command line

Once those terminals are gone (dead battery, reboot, logout), that snapshot moves into the
history, so the terminals you open afterwards can't overwrite it. `restore` reopens every saved
tab, rebuilds the zellij sessions from their layouts and resumes each agent wherever it was.
Anything still running is left alone, so running it twice is safe.

**Interrupted work goes on.** An agent that was in the middle of its turn when the snapshot was
taken, and whose conversation still stops there, is resumed with the prompt `continue`
(`claude --resume <id> continue`, and the same for the others; omp has its own way,
`omp --restore <id>`, which also brings back the subagents it was running). One that had
finished, or that you had stopped yourself, comes back as it was. `restore --dry-run` marks the ones that
will go on with `(continues)`, and `show` marks the ones at work now with `(working)`.

**What holds nothing is left out.** A shell sitting at its prompt, an agent you haven't said
anything to yet, and a zellij session with only those in it aren't saved; `show` and `save`
say how many were left out. Agents without a conversation and zellij sessions with nothing
running in them aren't reopened from older snapshots either. A tab that runs something else (a
dev server, an editor) is saved, and comes back as a shell in its folder.

The history keeps the last 20 snapshots from the terminals going down. It also gets a copy of
the live snapshot after every hour with something open (the last 10 are kept, marked
`(hourly)`), so there is one from the last hour of work to go back to, for instance after
closing tabs by mistake. `show` numbers them all, newest first. `restore` takes the one from
the terminals going down that isn't restored yet, and asks which if there are several;
`restore N` reopens any of them.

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
zellij 0.44, Claude Code 2.1, Codex 0.163, OpenCode 1.18, Antigravity CLI 1.5 and omp 19.8; all
are optional.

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
  written to it since isn't saved: it looks like an agent nothing was said to.
- Claude Code says itself whether it is in the middle of its turn. For Codex, OpenCode,
  Antigravity and omp that is read from their records, and only counts when they wrote to them
  in the last five minutes: one of them that sat on a long silent command isn't told to
  continue. Neither is any agent whose turn began after the last snapshot, so in the last minute.
- Antigravity means its terminal agent, `agy`: windows of the Antigravity IDE aren't reopened.
- omp sessions kept elsewhere than `~/.omp/agent/sessions` (a profile, `--session-dir`) aren't
  saved.
- The session files of all five agents are internals and may change between versions.

## License

MIT
