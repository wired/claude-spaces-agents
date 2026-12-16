# claude-spaces-agents

A tmux picker for Claude Code background sessions (`claude --bg`, `claude agents`). Sibling of
[claude-spaces](https://github.com/wired/claude-spaces).

Claude keeps background sessions running on its own. This tool is a view of them: a side panel
listing the sessions of every project, one pane that shows whichever you pick, and one
terminal per session. Closing the view stops no session.

```
+------------------------------------+------------------------------+
|                                    |     spaces-agents v…         |
|  the session you picked            | project                      |
|  (claude attach), or the           | 1 Fix the login bug       5m |
|  welcome screen                    | 2 Refactor the parser      … |
|                                    | 3 Old one (failed)        1d |
+------------------------------------+                              |
|                                    | webapp                       |
|  that session's terminal           | 4 camera firmware         3h |
|                                    |                              |
|                                    | : menu  / search             |
|                                    | Q:detach  ?:help             |
|                                    |                              |
|                                    |                              |
+------------------------------------+------------------------------+
        client pane and terminal        picker (30 columns by default)
```

## Status

A prototype. It depends on agent view, which is a research preview in Claude Code, so Claude's
side of it may change. It has been run against Claude Code 2.1.325 and 2.1.345, and refuses to
start on anything older than 2.1.345, whose remote control has a flag it needs.

This is a hobby project and Claude wrote most of the code. Try it before trusting it with work
that matters.

What it does to your sessions:

- It reads the session list from `claude agents --json`, and the tail of each session's
  transcript for its last activity. It writes only to its own directories.
- Stop and Remove run `claude stop` and `claude rm`, after asking.
- A session you started from the picker and never typed into is removed when you move on to
  another one.
- Remote control (`:r`) runs `claude remote-control --no-create-session-in-dir
  --keep-environment` in the project, which makes the project reachable from claude.ai and the
  Claude app until you quit it.

## Install

```
make install                    # /usr/local/bin (may need sudo)
PREFIX=~/.local make install    # ~/.local/bin
make dev                        # symlink this checkout into ~/.local/bin
```

Requires bash 4.4+, tmux 3.0+, jq, and Claude Code 2.1.345 or newer.

## Quick start

```
claude-spaces-agents              # launch
claude-spaces-agents --restart    # close the view and start it again
claude-spaces-agents --reset      # close the view and clear its state
claude-spaces-agents --help
```

Run it from a project directory. Each project gets its own tmux server, and the list is the
same in every one of them: each project that has background sessions, with its sessions under
it, and each project whose remote control runs. Projects with a session active in the last few
minutes come first, by name; the rest follow, the most recently active first. The project you
are in is the row in bold. Selecting another project, or one of its sessions, switches to that
project's view.

## Keys

`claude-spaces-agents --help` lists them all. The main ones:

| Key | What it does |
|---|---|
| `Enter`, `Space` | show the session (`Enter` also moves focus to it) |
| prefix `c`, or `:c` | new background session in the project under the cursor |
| prefix `x`, or `:x` | stop the session under the cursor; its terminal ends with it |
| prefix `D`, or `:D` | remove the session under the cursor (stops its work) |
| `:X` | stop every open session from the cursor down, in its project; their terminals end too |
| `:S` | delete every stopped session from the cursor down, in its project; open ones stay |
| prefix `v`, or `:v` | agent view of the project under the cursor, where `/resume` brings back older conversations |
| prefix `r`, or `:r` | the project's remote control: start it, or show it when it runs |
| prefix `` ` `` | the session's terminal: open it, then switch focus |
| prefix `Tab`, `q`, `t` | terminal to the side, to the bottom, on and off |
| prefix `s`, or `:s` | close every project's view; sessions keep running, terminals do not |

In the picker these act on the row under the cursor, whatever its project. Stop and remove do
it from where you are. New session, agent view and remote control switch to that project
first. Pressed from the Claude pane, stop and remove act on the session you are looking at,
and the others on the project you are in. In a session, the left arrow on an empty prompt opens
agent view; the picker follows what you open there.

## Remote control

`:r` starts the project's `claude remote-control` and shows it where the sessions are shown,
focused, so you can use its keys. It runs in a tmux server of its own, so it keeps running
while you look at sessions, and when you close or restart the view, Shutdown included. The
project's row then reads `name ⇄` in every project's list, and `Enter` on that row shows it
again. `:r` while it runs only shows it.

Whenever it ends (Ctrl+C, a crash, an expired session, a network outage it gave up on), it
starts again by itself, after 10 s, its last lines left on screen with a countdown. The wait
doubles, up to 5 minutes, while it keeps ending within a minute. Meanwhile its project's `⇄` is
in the bell colour, `Enter` on the row shows it, and `:r` starts it at once.

So it takes two Ctrl+C to stop it, quick or with the countdown between. Nothing starts it again
then until you press `:r`. It runs with `--keep-environment`, so Ctrl+C does not archive its
sessions: when it starts again within about four hours, after a restart, or after a reboot
once you press `:r`, they answer again.

After a reboot, `claude-spaces-agents --restore-remote-controls` starts again every remote
control that was running when the machine went down, but not one you stopped. It needs no
terminal: run it at boot as your user, once the network is up. For example, a systemd unit
with `Type=oneshot`, `Wants=network-online.target` and `After=network-online.target`, `User=`
set to you, `Environment=PATH=` with the directory `claude` is in, and `KillMode=process`, so
that the remote controls it starts outlive it.

## Configuration

`~/.config/claude-spaces-agents/config`, created on first run with every key commented out. The
keys are those of claude-spaces, plus `poll_interval`: the seconds between refreshes of the
session list.

## Relation to claude-spaces

The script was forked from claude-spaces at commit `bd12ce2` (0.9.12-dev). The two can run on
the same project. [SPEC.md](SPEC.md) is the design: what changed from claude-spaces, why, and
what was measured against Claude Code.

## Tests

```
make test      # every test, about a minute
make breaks    # proves each test can fail, about ten minutes
```

The tests use a real tmux server and a fake `claude`; no real session is started. `run_breaks`
damages a copy of the script one small piece at a time and expects the tests named for that
piece to fail.

## License

MIT
