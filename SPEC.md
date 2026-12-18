# claude-spaces-agents

A tmux picker for Claude Code **background sessions** ("agents"). Sibling of claude-spaces.

Status: prototype. Implemented in `claude-spaces-agents`, tested by `run_tests` and
`run_breaks` (§ Testing). Developed against Claude Code 2.1.325, where agent view is a
research preview ("The interface and keyboard shortcuts may change").

The script was forked from claude-spaces (`github.com/wired/claude-spaces`) at commit `bd12ce2`
(0.9.12-dev). Wherever this spec says "as in claude-spaces" or "unchanged from claude-spaces",
that commit is the reference.

## The shift

In claude-spaces a tmux pane keeps each Claude alive, so the picker owns processes: one window per
session, fillers, `panes/<num>`, bell hooks.

With `claude --bg`, Claude's supervisor owns the processes. claude-spaces-agents owns only a
**view**: a picker pane, one client pane, and per-session terminal panes. Killing the tmux server
loses no session. It does kill the terminals and whatever runs in them.

## Decisions

| Decision | Why |
|---|---|
| Separate script `claude-spaces-agents`, forked from claude-spaces | The change replaces the core layers (pane lifecycle, discovery, bells), not the edges. A mode flag would branch all of them and double the test matrix. It also keeps a research-preview dependency out of claude-spaces. |
| Its own repository | The two tools have separate versions, and tags belong to a repository, not to a script. In one repository every claude-spaces release tarball would also carry this script. Functions keep the `cs_` prefix and variables `CS_`, so fixes port between the two scripts by hand. || Agents-only list | Source of truth is `claude agents --json --all`, background entries only. Interactive sessions are not listed. No transcript scan, no name resolution, no hidden list. Older conversations are reached with `/resume` in agent view. |
| One tmux server per project | Same as claude-spaces: launcher, server naming and state layout carry over, new sessions start in `$PWD`, and two terminals on two projects stay independent. A single global server would mirror every attached terminal. Shutdown is the one command that reaches every server (§ Actions). |
| One client pane per server | The pane runs `claude attach <id>`; switching respawns it. No per-session Claude windows and no picker fillers. |
| `←` stays enabled | It cannot be disabled for an attached client without disabling the feature. The picker follows what the client shows instead. |
| Claude's default worktree isolation is supported | Sessions under `<project>/.claude/worktrees/` belong to `<project>`. Removal goes through `claude rm`, which deletes the worktree when safe. With isolation on, a session that finishes commits, pushes its own branch and opens a draft pull request without asking. `worktree.bgIsolation: none` turns isolation off. |

## Claude interface

Only the CLI, with one exception: the picker reads record types and timestamps from the tail of
a session's transcript, for its last-activity time (§ Last activity). Never read
`~/.claude/jobs/`, `~/.claude/sessions/` or `~/.claude/daemon/`: the docs say the job files "are
not a stable interface" and recommend `claude agents --json`.

| Command | Use |
|---|---|
| `claude agents --json --all` | The session list (documented polling interface) |
| `claude --bg` (no prompt) | New session. Prints `backgrounded · <id>` and starts `blocked`, waiting for its first prompt |
| `claude attach <id>` | Show a session in the client pane; also restarts a stopped one |
| `claude stop <id>` | Stop; the row and conversation are kept. An idle session stays `done`, without a process |
| `claude rm <id>` | Remove the row and its worktree, when safe. Stops a working session at once, without asking |
| `claude agents` | Agent view, for `/resume` |
| `claude remote-control --no-create-session-in-dir --keep-environment` | A project's remote control (§ Remote control) |

Fields of each `--json` entry:

| Field | Present | Meaning |
|---|---|---|
| `cwd`, `kind`, `startedAt` | always | directory, `interactive` or `background`, start time (ms) |
| `id` | background | short ID for `attach`, `stop`, `rm` |
| `state` | background | `working`, `blocked`, `done`, `failed`, `stopped` |
| `pid`, `status` | process alive | `busy`, `waiting`, `idle` |
| `waitingFor` | `status: waiting` | `permission prompt`, `input needed`, `sandbox request`, `worker request`, `dialog open` |
| `sessionId`, `name` | when set | full UUID; display name |

- Only `kind: background` entries are used. Interactive sessions are ignored everywhere.
- A session is identified by its `id`, and all picker state is keyed by it. `sessionId` is used
  only to find the transcript.
- `id` is eight hex digits, the start of `sessionId`.
- `pid` and `status` are absent when the session has no process. `status` can also be missing for
  a moment while a process starts.
- A session waiting for its first prompt, whether new or a fresh fork, is `blocked` with
  `status: idle` and no `waitingFor`. One waiting on the user is `blocked` with `status: waiting`.
- `name` starts as the prompt text and becomes a generated title during the first turn. A session
  with no prompt yet has its `id` as `name`. A fork keeps its source's name, so duplicate names
  are normal. `name` can also be missing; the row then shows the `id`.
- `startedAt` is when the session's process started. It changes when a stopped session is woken.
- Values from the JSON are not trusted. `id` and `sessionId` are validated against strict
  patterns before use, and every value placed in a command is quoted. `name` never reaches a
  command, and control characters are stripped from it before it is printed.

### Last activity

`--json` has no last-activity time. The picker reads it from the session's transcript. The file
is found by session ID, `~/.claude/projects/*/<sessionId>.jsonl`, and its path is remembered per
`id`. The directory name is not computed: Claude's rule for it is not documented, and a worktree
session's transcript may live somewhere else.

- **Last activity** is the timestamp of the last record of type `user` or `assistant`, or of type
  `system` with subtype `turn_duration`, in the final 256 KB of the file. `turn_duration` marks
  the end of a turn, so for a finished session this is when it finished.
- **The file's mtime is not the time.** Claude appends housekeeping records when a session's
  process stops, when it restarts, and when a client attaches after a while. Most carry no
  timestamp; `away_summary` carries one but is not activity.
- The mtime only says when to read again: the tail is parsed once per change of mtime.
- When no matching record is found in the final 256 KB, the picker reads once more with a larger
  window. If there is still none, the mtime is the fallback, for the age column and the order
  only. Finished, unseen is never raised from an mtime (§ Attention). The list never fails over
  a transcript.
- A session with no transcript uses `startedAt` for order and shows no age. Without a timestamp
  it is never flagged as Finished, unseen (§ Attention). That is the normal state of a session
  with no prompt yet.
- Measured: 5 ms on a 4.8 MB transcript whose longest line was 142 KB.

This reads an internal format, which the docs say changes between versions. claude-spaces
already depends on the same format for session names.

### Environment

`CLAUDE_CODE_DISABLE_AGENT_VIEW=1` disables `claude agents`, `--bg`, `attach` and the supervisor
(`'attach' is disabled by CLAUDE_CODE_DISABLE_AGENT_VIEW.`). `0` and `false` leave them on.

claude-spaces-agents exports `CLAUDE_CODE_DISABLE_AGENT_VIEW=0` at the top of the script, before the
preflight. The launcher, the picker, the tmux server it starts and every pane inherit it, even
when the tool was started from a shell that had `1`.

The picker's own `CS_PICKER` and `CS_STATE_DIR` never reach Claude: every `claude` call from the
picker runs without them, and so does the remote control (§ Things that are easy to break).

Companion change in claude-spaces (not part of this tool): set `=1` on the two commands that launch
Claude, so `←` and `/background` cannot move a session out from under its pane. It must be set on
those commands only, never in the claude-spaces server environment.

### Lifetimes are Claude's

- A session idle and unattached for about an hour has its process stopped. Attaching starts a
  fresh one and shows `Session is starting` meanwhile. Only the shown session is attached, so this
  applies to every other session.
- A reboot stops all sessions. They show as `failed`, or `stopped` after 48 hours.
- Conversations are kept in every case.

## Topology

One window: `[client (+ terminal) | picker]`. The picker is `PICKER_WIDTH` wide on the configured
side. A terminal that is not in the main window is parked in a hidden `csa:term` window, pinned to
the size it has when shown (§ Terminals).

The client pane is created once and lives as long as the server. Its ID is stored in
`client_pane`. If it is found dead at startup or on a scan, the picker recreates it with the
welcome screen. It runs one of:

| Content | Command | Pane title |
|---|---|---|
| Welcome | help screen, then `sleep` | the welcome marker |
| Session | `claude attach <id>` | the switching marker; the session's `name` once it is opened from agent view; `✳` and the name when the session was attached in the middle of a tool call |
| Agent view | `claude agents` | the agent-view marker, then `claude agents` or `N awaiting input · claude agents` |
| Remote control | `tmux attach` to the project's remote-control server | the remote-control marker, for as long as it is shown |

**Every respawn of the client pane goes through one helper, which sets a marker title in the same
chain.** That covers switches, the welcome screen, agent view and remote control. There are four
markers: the switching marker before a session, the welcome marker before the welcome screen,
the agent-view marker before agent view, and the remote-control marker before remote control
(§ Following the client).

Every command is run from the project root and wrapped so the pane never dies:

```
cd <project> && claude attach <id>
rc=$?
<set the pane title to the welcome marker>
((rc)) && exec <sleep>          # leave the client's message on screen
exec <welcome script>
```

- The title is reset first, because tmux keeps a title after the program that set it has exited.
- A client that exits cleanly falls through to the welcome screen.
- A client that fails leaves its message on screen in place of the welcome text, until the next
  switch. Examples: `No job matching …`,
  `Can't open — this session is running in another terminal`.

The project root matters: `/resume` in agent view lists "past sessions of the repository you
opened agent view from".

## Displayed and shown

Two values, kept apart:

| Value | Meaning | Changes |
|---|---|---|
| `displayed` | `id` of the session whose terminal layout the main window has. Empty on the welcome screen. Stored in the state dir. | when the picker switches, adopts a session, or the session goes away |
| `shown` | what the client pane shows right now: a session, or nothing. Not stored. | when the picker switches, and on every scan from the pane title |

- The Focused and Active highlight follows `shown`.
- A switch sets `shown` to the same session as `displayed`. The title cannot do it: after a
  switch it is the switching marker, which leaves `shown` unchanged. A session attached in the
  middle of a tool call replaces the marker with its own title, which names that same session
  (§ Following the client).
- At startup, which includes a reload, `shown` starts as `displayed` when the title is the
  switching marker. Otherwise it is taken from the title.
- Terminal keys act on `displayed`, also while the client is in agent view. They do nothing when
  `displayed` is empty.
- **The displayed session goes away** on exactly two triggers: its client exits (the title
  becomes the welcome marker), or its `id` leaves the list. A `stopped` state alone is not a
  trigger. The picker then parks its terminal, clears `displayed` and focuses itself. When the
  trigger is the picker's own stop or remove, the terminal is killed instead of parked.
- Agent view is not an exit. Its marker and its own titles leave `displayed` and the terminal
  alone, whether the user got there with `←` or the picker opened it.
- On a client exit the picker does not respawn the client pane. The wrapper has already replaced
  the client, and a respawn would wipe a failed client's message.
- For its own stop or remove of the displayed session, the picker respawns the welcome screen
  first, so no message from the dying client is left on screen.

## Switching

Every switch is one chained `_tmux` call that starts by setting the client pane's title to the
switching marker. Which chain depends on the terminals of the outgoing session (`displayed`) and
the incoming session S. `displayed` and `shown` are set to S after the chain succeeds.

**Neither has a visible terminal** (the common case):

```
_tmux select-pane -t "$CLIENT" -T "$SWITCHING" \;
      respawn-pane -k -t "$CLIENT" "<client command for S>"
```

**Both have one, with the same orientation and size.** The incoming terminal's parking window is
pinned to that size, so the two exchange places without a resize:

```
_tmux select-pane -t "$CLIENT" -T "$SWITCHING" \;
      swap-pane -d -s "$IN_TERM" -t "$OUT_TERM" \;
      respawn-pane -k -t "$CLIENT" "<client command for S>"
```

**Anything else.** The client pane's geometry has to change, so nothing may be attached while it
does:

```
_tmux select-pane -t "$CLIENT" -T "$SWITCHING" \;
      respawn-pane -k -t "$CLIENT" "$PLACEHOLDER" \;           # 1. nothing attached
      swap-pane -d -s "$OUT_TERM" -t "$SLOT" \;                 # 2. outgoing terminal into its slot
      kill-pane -t "$SLOT" \;                                   #    its cell closes
      join-pane -d -s "$IN_TERM" -t "$CLIENT" -l … \;          #    incoming terminal out of its slot
      resize-pane -t "$PICKER" -x "$PICKER_WIDTH" \;            #    the picker keeps its width
      respawn-pane -k -t "$CLIENT" "<client command for S>"     # 3. attach at the final size
```

`$SLOT` is a pinned parking window created just before the chain (§ Terminals). The lines for a
terminal that does not exist are left out. `select-pane -T` only sets the title; it does not move
focus.

The incoming terminal comes back at the size it was parked at, as long as the client area is
still the one it was parked from (§ Parking).

**A switch never changes geometry while a client is attached, and never resizes a terminal.** A
client forwards its size to the session, and a size change makes Claude repaint. Because terminal
state is per session, a session is always attached at the size it was last attached at. Each
switch still costs one client start and one first paint: 180 to 220 ms against live sessions.

Measured on an isolated tmux server, with processes that log every SIGWINCH:

| Switch | Outgoing terminal | Incoming terminal | New client |
|---|---|---|---|
| bottom terminal → side terminal | 0 | 0 | 0 |
| side terminal → bottom terminal | 0 | 0 | 0 |
| bottom → bottom, same size | 0 | 0 | 0 |

When a chain cannot run or fails:

- Before the chain, every pane it names is checked alive. A terminal whose shell has exited is
  forgotten, with its state (§ Terminals): the chain is built as if that session had none. A
  dead client pane is created again first.
- If the chain fails, tmux skips the rest and can leave the placeholder in the client pane. The
  picker then kills `$SLOT` if it still exists, respawns the welcome screen, which parks
  whatever terminal is left in the main window, leaves `displayed` empty, and sweeps leftover
  slots.

Resizing the outer terminal is the exception to the rule. The shown session repaints once, every
other session repaints once at its next attach, and a parked terminal is resized once at its next
show.

Selecting the session that is already shown only focuses the client pane.

## Following the client

`←` on an empty prompt takes the client to agent view, where the user can open any session. The
picker did not cause that switch, so it reads the result.

tmux keeps a pane title across `respawn-pane` and after the program that set it has exited. A
stale title would make the picker adopt the session it has just left. So every respawn of the
client pane sets a marker in the same chain, and the wrapper sets the welcome marker when a
client exits (§ Topology).

The picker turns tmux's `allow-set-title` on at startup. The user's tmux.conf is sourced, and
with that option off tmux would record no title from Claude at all.

The picker already runs `list-panes -a` once per scan cycle. It adds `#{pane_title}` for the
client pane and sets `shown`:

| Title | `shown` |
|---|---|
| the switching marker | unchanged: a switch is in progress |
| the welcome marker | nothing: the welcome screen, or a client that exited |
| the agent-view marker | nothing: agent view is starting |
| `claude agents`, or ends with ` · claude agents` | nothing: agent view |
| the remote-control marker | nothing: this project's remote control. Its own title stays in its server |
| equals the `name` of exactly one listed session | that session |
| `✳`, `◐` or `◑` and a space, then the `name` of exactly one listed session | that session |
| anything else, or several matches | unchanged |

What sets the title, as measured:

- `claude attach <id>` itself sets no title. After a switch to a session that is not in a tool
  call the marker stays, and `shown` keeps what the picker set.
- Opening a session from inside agent view sets the title to its `name` at once. A session with
  no prompt yet gets `current session`.
- A session that is in the middle of a tool call when a client becomes its only viewer sets its
  own title: `✳` and its name. After a switch it comes about 0.2 s later and replaces the
  marker. After an open from agent view it replaces the bare name within 0.1 s, so a scan once
  a second does not see the bare name.
- An idle session sets no title of its own. Neither does one that already has another viewer,
  nor one reopened from agent view by the client that came from it. After a switch, a session
  that is streaming text or has only a background shell sets none either; those two were not
  measured from agent view.
- The text behind the glyph is the session's own title. It was its `name` in every session
  measured. `◐` and `◑` are the frames Claude's code has for a working session outside a
  terminal multiplexer. They were not seen under tmux.
- Agent view sets `claude agents` or `N awaiting input · claude agents`.
- Other strings pass through, such as a terminal capability query that tmux records as a title.
  An unknown title must never be given a meaning.

When `shown` becomes another session of this project, the picker adopts it: `displayed` becomes
that session and the terminals are exchanged in place. That costs the new session one resize,
which is unavoidable because the attach already happened.

A session of another project can be opened this way too. Its row is highlighted under its own
project; `displayed` and the terminal stay as they are.

This is a heuristic. Names are not unique (a fork keeps its source's name), a session with no
prompt yet cannot be followed, and the behaviour is undocumented. If it proves unreliable, the
fallback is no following: the highlight can be stale after `←` until the next switch made from
the picker.

## Session list

One unscoped `claude agents --json --all` call feeds the whole list. Only `kind: background`
entries are listed. `--cwd` is not used for filtering: it is a prefix match, so nested projects
would list each other's sessions.

**Project of an entry**: its `cwd`, with a trailing `/.claude/worktrees/<name>…` removed.

### Projects

The list is the same in every project's picker. It holds every project that has listed
sessions, every project whose remote control runs (§ Remote control), and the picker's own
project even when it has neither. Each is a project row, then its
sessions, with an empty row between two projects. The picker's own project has no place of its
own, and no line sets the others apart.

This is not how claude-spaces does it: there the picker's own project comes first. With one
terminal window and hops between projects, that order changed at every hop.

- **Order.** A project is recent when one of its sessions that has not ended was active within
  `recent_threshold` minutes, closed or not. Recent projects come first, by name without regard
  to case, then by path. The rest follow by their most recent activity, then by name, then by
  path. Recent projects are not sorted by activity: two projects with a working session each
  would change places at every poll.
- **The picker's own project** is the row in bold. It is the project a prefix key pressed from
  another pane acts on (§ Actions). While it has no session it is listed as recent, which is
  where its first session will put it. So the list is never empty.
- **A project with nothing but a remote control** is not recent, and has no activity: it comes
  after every other project. That holds in its own picker too, where the rule above would make
  it recent, because it is listed in every picker and must sort the same in each.
- **Names** are disambiguated as in claude-spaces, and a custom project name wins.
- **Nothing a picker has of its own decides the order**: not `$PWD`, not the cursor. The rows
  come from Claude's list, the transcripts and the shared `seen/` files. `shown` is the one
  exception, and a short one: it makes a row not dim, so a session shown here whose new process
  is not listed yet sorts as not dim in this picker only, until the next poll.

- **The cursor never rests on the empty row between two projects.** When the row under it goes
  away and the empty row is what takes its place, the cursor goes up to the row before: the
  last session left in that project, or its project row.

There is no inactive section. To work in a folder that has no sessions, run
`claude-spaces-agents` there.

### Session rows

A session row is styled the same in every project. The first matching row wins:

| Row | Source | Style |
|---|---|---|
| Focused | `shown`, client pane focused | `> ` prefix, bold green |
| Active | `shown`, picker focused | bold green |
| Needs input | `state: blocked` | bell |
| Finished, unseen | `done` or `failed`, and unseen (§ Attention) | bell |
| Working | `state: working` | white, with `…` in the age column |
| Idle | `state: done`, with a process | white |
| No process | any other state, with no `status` | dim; `failed` and `stopped` also get the state as a suffix |

Every row is selectable.

The process is what tells a closed session from an open one. `claude stop` on an idle session
leaves its state `done` and only takes the process away (§ Verified), so a row styled by state
alone does not change when its session is stopped. Claude putting an idle session to sleep after
an hour looks the same, and is the same thing. The list is drawn again when a process comes or
goes, even though the state is the same.

Order and the age column go by last activity (§ Last activity), within each project. Closed
sessions, the dim rows, come after every row that is not dim, most recent first: the threshold
plays no part in their place. The rows that are not dim are ordered as in claude-spaces:
sessions active within `recent_threshold` minutes come first, by name. The rest follow, most
recent first; ended sessions always sort there. `startedAt` is not used for order: it is the
process start and moves when a session is woken.

This is not how claude-spaces does it: there a session that is not running shares both blocks
with the running ones, and only comes after them among the recent. Here that put a session
stopped a moment ago above an open one that had been idle for a while.

A session row takes a jump number (§ Actions). With `show_index` off it is indented under its
project instead.

### Attention

Replaces bell detection. No Stop hook and no `alert-bell` hook are needed. The `client-focus-in`
and `client-focus-out` hooks stay: they tell the picker whether the terminal window has focus.

- **Needs input**: `blocked`, for as long as it lasts.
- **Finished, unseen**: the state is `done` or `failed`, and the session's last activity
  (§ Last activity) is newer than the last time it was shown. Only a timestamp read from a
  record counts. The mtime fallback never raises the flag.
- "Last shown" is the mtime of an empty file, `seen/<id>`, in the data dir. The picker touches it
  on every scan in which the session is `shown` and the terminal window has focus, and once more
  when the session stops being shown or the picker detaches the terminal.
- With no client attached to the picker's server the file is never touched: a picker in the
  background still has a `shown` session, and nobody is looking at it. A hop that asks for
  something else does not touch it for the session that was shown before either. A hop to the
  project row does, because that session is then on screen.
- A session with no `seen` file has never been shown here. It has nothing to compare against and
  is not flagged, however it finished. Flagging those painted every finished session red on a
  first run, and the only way to clear one was to attach to it, which wakes a stopped session.
- Nothing depends on a picker having watched the transition. A session that was shown once and
  finished while the view was closed is flagged when the view comes back. So are sessions of
  other projects, and turns that were started from outside this tool.
- `seen/` is shared by all pickers. A file is only ever touched or removed, never rewritten, so
  two pickers cannot lose each other's update.
- The directory is swept. A file is removed when its `id` has been absent from 5 consecutive
  successful polls, whether or not a picker ever saw that session in the list.

### Other projects

Selecting another project's row or one of its sessions hops to that project's server. The picker
writes `switch_target` with the project path and what to do there, then detaches. What to do is
a session's `id`, or `new`, `agents` or `rc` for a command (§ Actions). For a project row it
is `rc-show` when that project's remote control is listed as running, and nothing otherwise.
When `switch_target` cannot be written, the picker stays, and its footer says
`could not switch: the state dir cannot be written`.

The view that is left keeps running, and its cursor goes back to the session it shows. With
nothing shown it goes to its own project's first session, or to that project's row when it has
none: its own project need not be at the top of the list.

The launcher changes directory, initializes the target's state, and only then writes
`pending_load`. Writing it earlier would lose it: state initialization wipes the directory of a
server that is not running. The target's picker reads it at startup or on its next scan. A
picker that does not know a value drops it: `new` is not an `id`. At startup it is done last,
after the picker has taken the focus for a view with nothing shown: what it shows keeps the
focus, a session, agent view or a remote control alike. One that cannot be removed, in a
state dir that cannot be written, is done once, and not again when it can be removed later.

Enter on the picker's own project row hops nowhere. It shows the project's remote control when
one runs, and does nothing otherwise.

## Actions

Everything not listed is unchanged from claude-spaces (navigation, search, pane movement,
terminal keys, rename project, detach, reload, config).

| Action | Key (proposed) | What it does |
|---|---|---|
| Show | `Enter`, `Space` | switch to the session; `Enter` also focuses it |
| New session | `:c`, prefix `c` | in the cursor's project: `claude --bg` there, wait for its `id` to be listed, switch to it |
| Agent view | `:v`, prefix `v` | in the cursor's project: run `claude agents` in the client pane; `/resume` brings back older conversations |
| Remote control | `:r`, prefix `r` | in the cursor's project: start its remote control when none runs, and show it in the client pane, focused (§ Remote control) |
| Stop | `:x`, prefix `x` | confirm, `claude stop <id>` on the cursor's session; its terminal is killed once it has stopped |
| Remove | `:D`, prefix `D` | confirm, saying that work in progress is stopped; `claude rm <id>` on the cursor's session; on success its terminal is killed |
| Stop this and below | `:X` | confirm, `claude stop <id>` on every open session from the cursor's row to the end of its project |
| Delete this and below | `:S` | confirm, `claude rm <id>` on every closed session in the same range; open ones are left alone |
| Shutdown | `:s`, prefix `s` | confirm, saying that terminals die when any view has one; kill every project's tmux server; sessions keep running |

- **Prefix `a` is not taken.** As in claude-spaces it types a literal grave, for users whose
  tmux prefix is the grave.
- **From the picker, the cursor decides.** New session, agent view, remote control, rename
  project, stop and remove act on the row under the cursor, whatever its project. A command
  opened from the menu counts as from the picker.
  - Stop and remove need nothing from the project: Claude takes the `id`. They run from where
    the user is, and the view does not change. A project row has nothing to stop.
  - New session, agent view and remote control need the project's own picker: its directory,
    its client pane for the trust dialog, its `new_session`. On a row of another project the
    picker hops there and leaves the command in `switch_target` (§ Other projects). That
    project's picker runs it.
  - Detach and the terminal keys belong to the attached view. They have no row to act on.
- **A prefix key from another pane means what is being looked at.** Pressed with the prefix
  while the picker is not focused, stop and remove act on `shown`, not on the row the cursor was
  left on. `shown` can be another project's session, opened from agent view. New session,
  agent view and remote control act on the picker's own project. With nothing shown, stop and
  remove act on the cursor row. The list is drawn again before the question, so the row asked
  about is the one highlighted.
- **Another project's session, stopped or removed from here.** That project's picker is not
  told. It finds out as it does when a session is ended from outside, and goes to the welcome
  screen if it was showing the session. The terminal is in that project's server and is killed
  there at once, by its pane ID from that project's `term/<id>`. Its picker forgets the rest on
  its next scan, as when a shell exits. Pane IDs start over in every server, so the state
  directory is used only when its `picker_pid` is what runs in its `picker_pane` in that server
  now.
- **This and below.** `:X` and `:S` act on the cursor's row and the rows after it, up to the last
  session of that project, whatever the project. They are in the menu of a session row only: the
  first session of a project is the whole project. They have no prefix key.
  - Closed means no process, whatever the colour of the row: a session in the bell colour, not
    looked at since it finished or waiting for an answer, is closed when it has none. This is
    stricter than the rule for a dim row, because it decides what is deleted. A session with a
    `pid` and no `status` yet is starting, and is open. So is one that is `working` with neither.
    The shown session is always open: it is attached, so when it has no process yet one is
    starting.
  - `:X` takes the open sessions, at work or not, and the question says how many are working.
    `:S` takes only the closed ones, so work in progress is never deleted.
  - The question is asked over the list, not over the menu: the menu covers the list, and the
    list can change under it. The rows it is about are marked with `×` and drawn in the colour of
    the shutdown question. Only those are acted on. The list scrolls to bring them into view, as
    far as the cursor's row stays in it. When more are marked than fit, the number in the
    question covers the rest.
  - Before each `claude rm` the list and the client pane's title are read again. A session that
    is open by then, or is not listed, is skipped. So is every session while the list cannot be
    read.
  - The top bar counts while it runs. The note after it is read from the list, not from the
    commands: `removed 2, skipped 1, kept 1: D says why`. A kept session is one `claude rm`
    refused; `D` on it shows Claude's reason.
  - The question does not mention terminals, and neither does the one of Stop. The terminals of
    the sessions that were ended are killed, as with Stop and Remove. One whose session is only
    missing from the list is left to the sweep (§ Terminals).
- **Shutdown closes every view.** With one list for every project the servers are plumbing, and
  which projects have one is not shown. Shutdown ends them all: every tmux server whose socket
  is named `csa-*` in tmux's socket directory, and every directory under the state root that
  holds `project_path`. Nothing else under the state root is removed. The picker's own server
  goes last, because the picker dies with it. Every terminal window attached to a view returns
  to its shell. `--reset` still closes one project's view. Only Shutdown ends another
  project's server. Stop and Remove reach it too, for one terminal. A remote control's server
  (`csr-*`) is not a view, and Shutdown leaves it running (§ Remote control).
- **Command output is shown.** A command's message goes to the picker's footer, on success as
  well as on failure. A known failure is `kept <id>` with a reason from `claude rm`. The one
  message that is not shown is `Workspace not trusted` from `claude --bg` (below).
- **Where it is shown.** A note is a failing poll, or else the last command's message. It has
  rows of its own under the key hints: centered, in the bell colour, with an empty row above.
  A command's message goes away at the next key; a poll error stays until a poll succeeds. The
  version is not in the footer: it is the top bar.
  - A note longer than the pane's width is split into two rows. The break is the last space
    that keeps the first row within the width, or the width itself when there is no such
    space. The second row is cut to the width. There is no third row.
  - A list that fills the pane gives up two rows while a note is shown, and three when the
    note has two rows, so the note always has its rows and the empty one, down to the last row
    of the pane.
  - With no sessions the list still has the picker's own project row, so there is a footer, and
    a failing poll is a note like any other. Only a search can leave no rows. It says
    `No matches.` under the search bar, and nothing else.
  - The search view shows no note.
- **Jump numbers** go to session rows, of every project, as in claude-spaces. There are ten.
  Rows that are not dim get theirs first, whatever their project; dim rows fill what is left, in
  list order. The numbers themselves run in display order, `1` to `9`, then `0`. A number on
  another project's session hops there, as `Enter` on its row does. The list is the same in
  every picker, so a number means the same session in each. Project rows take none.
- **`Workspace not trusted`.** `claude --bg` has no terminal and cannot ask about a directory
  never opened before: it fails and starts nothing. The picker opens agent view in the client
  pane, which shows Claude's trust dialog. The dialog says what the message would, so the
  message is not shown. It is shown only when agent view could not be opened. The action is
  then repeated by hand.
- **Waiting for a new `id`.** After a new session the picker refreshes until the new `id` is
  listed, for at most 5 seconds. Then it switches to it or reports the failure. The `id` is
  taken from the first line of the command's output, `backgrounded · <id>`. If that line is
  missing, it is the entry for `$PWD` that was not in the list before the command.
- **Untouched new sessions.** The picker keeps the `id` of the last session it created in
  `new_session`. If the user switches to another session while that one is still waiting for its
  first prompt, the picker removes it with `claude rm`. Because `claude rm` stops work without
  asking, the check is made immediately before the `rm`, on a fresh poll that bypasses the
  cache: the session must be `blocked` with `status: idle`, and it must have no transcript. If
  either fails, it is left alone.
- **`claude rm` is never forced.** The picker does not pass `--discard-unpushed` or
  `--force-remove-worktree`. Those are run by hand.
- **Removed**: rename session (use `/rename` in the session; the name comes from Claude), fork
  (fork from inside the session; the fork shows up in the list like any other), hide, hide
  older, show hidden.

## Remote control

A project can have one `claude remote-control`, which makes it reachable from claude.ai and the
Claude app. The picker starts it and shows it. Whenever it ends, it starts again by itself
after a wait. It takes two Ctrl+C to stop it, quick or with the wait between.

- **Its own tmux server.** It runs in a tmux server named after the project as the view's is,
  with the prefix `csr`: `csr-<tail>-<checksum>`, one tmux session `rc`. So it outlives the view:
  detach, reload, a hop, `--reset`, and Shutdown, which ends only `csa-*` servers. The next view
  of the project finds it by name. A reboot ends it; `--restore-remote-controls` starts it
  again (below).
- **Started** with `-f /dev/null` (no user tmux.conf), `prefix` and `prefix2` off, no status
  bar, `escape-time 0`, the binding that counts Ctrl+C (below), from the project root, and the
  server option `@csa_rc_path` set to the project path. It runs `claude remote-control
  --no-create-session-in-dir --keep-environment`: no session of its own at start; claude.ai and
  the app start them. Every run registers with the environment the run before it kept for the
  folder, so the sessions it served answer again when it starts again after a restart, or after
  a reboot once `:r` starts it, within about four hours of its end (Claude's limit, from its
  docs; not measured) (§ Verified). It runs it in a loop (below), given to tmux
  as several arguments (`bash -c …`), so it runs without the user's shell, whatever that is.
- **Without the picker's variables.** The picker runs with `CS_PICKER=1` and `CS_STATE_DIR`,
  and a tmux server takes the environment of the process that starts it. A remote session that
  ran this script with them would act as this project's picker. They are unset for the start,
  and so are `TMUX` and `TMUX_PANE`.
- **Shown** by respawning the client pane, with the remote-control marker, to
  `env -u TMUX tmux -L csr-… attach -t rc`. Every key reaches it: its server has no prefix, and
  the view's prefix is taken first by the view. `displayed` and `shown` go empty, and the
  displayed session's terminal is parked, as on the welcome screen. Only the remote control
  redraws. The picker keeps `RC_SHOWN` from the client pane's title: the remote control's own
  title stays in its server.
- **One per project.** `:r` starts it when it does not run, then shows it, focused, also in a
  view that a hop has just started; while it runs `:r` only shows it, and while it is shown only
  focuses it. Claude refuses a second one in the same folder (§ Verified), and the loop would
  start a refused one again forever, so this is the picker's check, made on the server.
- **Every end starts it again.** Ctrl+C in it, a crash, `Remote Control session expired.`,
  `Server unreachable for … minutes, giving up.`, `the server refused to reconnect this
  computer`, a failure at start such as no login, a kill. The loop does not tell them apart:
  it leaves claude's last lines on screen, then
  `remote control ended (status N). Ctrl+C leaves it stopped.`, then a short line redrawn each
  second, `starting again in 10 s` (a long one would wrap in a narrow pane and leave a copy at
  every redraw), and then runs it again. Ctrl+C neither archives its sessions nor removes its
  environment (`--keep-environment`): the next run serves them again. Stopped for good, they
  stay listed on claude.ai, and answer again once `:r` starts it within those four hours.
- **Two Ctrl+C stop it.** claude reads its keys raw: Ctrl+C reaches it as a key, never as a
  signal to the loop's shell, and while it shuts down it can take a second one too, or leave it
  queued for the next run. So its tmux server counts them: a root binding,
  `bind -n C-c set -gF @csa_rc_cc '#{e|+:#{@csa_rc_cc},1}' \; send-keys C-c`, counts and passes
  the key on, and the loop sets the count to 0 before each run. A run that ends with two counted
  stops the loop. After a run, the loop resets the terminal (`stty sane`): one that died raw
  would leave Ctrl+C a plain key. A Ctrl+C in the wait then reaches the loop's shell as SIGINT,
  and its trap ends the loop; the trap is there because a `tmux` command the loop runs at that
  moment would take the signal and exit 0. The trap is cleared before the next run, so one
  Ctrl+C never stops it. When the loop ends, its tmux server ends with its only pane, the
  nested client exits 0, and the client pane's wrapper goes to the welcome screen. The picker
  then takes the focus, as after a session's client exits. Nothing starts it again but `:r`.
- **The wait** is 10 s, and doubles, up to 5 min, while each run ends within a minute of
  starting. After a run that lasted longer it is 10 s again. A lost login would otherwise start
  claude every 10 s for as long as nobody looks. `CS_RC_WAIT`, in the environment the server
  starts with, sets the 10 s, and the minute is six of it: the tests make it 1 s.
- **While it waits** the server option `@csa_rc_down` is set. The project is still listed, and
  its ` ⇄` is in the bell colour in every picker. Enter on this project's row shows it, with its
  message and the countdown. `:r` starts it at once: it clears the option and respawns the pane
  in the same server. Ending the server and starting a new one would race: `kill-server`
  returns before the server has gone, and a new client could reach the dying one.
- **Found on every poll.** Every socket named `csr-*` in tmux's socket directory is asked
  `#{?@csa_rc_down,1,0}#{@csa_rc_path}`. A project is listed only when the server answers and
  its name is the one its path gives. A socket outlives its server: asking it fails, and it is
  skipped. It is not removed, which could race a server that is starting.
- **Recorded on every poll.** `remote_controls` in the data dir has a line per project whose
  remote control ran: the boot it was seen in, then its path. The boot is
  `/proc/sys/kernel/random/boot_id` (`kern.boottime` on macOS; with neither, nothing is
  recorded). `:r` and every poll give each one running a line of this boot. A line of this boot
  whose remote control no longer runs was stopped, and goes. A line of an earlier boot stays
  until that remote control runs again. The file is written only when that changes, to a
  temporary file then renamed: every picker keeps it, and they agree because they see the same
  servers. A poll runs only while someone is attached, or a picker follows the cache (§
  Polling): a remote control stopped just before a reboot, with no poll since, comes back.
- **Restored after a reboot.** `claude-spaces-agents --restore-remote-controls` needs no
  terminal and makes no view. Each project with a line of an earlier boot, whose folder is
  there and whose remote control does not run, gets it started as `:r` starts it. A folder that
  is gone is forgotten. Each line of a remote control it started, or found running, is given
  this boot; one that did not start keeps its boot, and the run exits 1, so a later run tries
  again. Of the preflight it runs only the Claude Code floor: `claude agents --json` could start
  Claude's supervisor. A host runs it at boot as the user, once the network is up, with the
  same tmux socket directory as the user's shells, and lets the servers it starts outlive it
  (a systemd unit: `KillMode=process`). A remote control it starts has its environment, not the
  user's shell's, for as long as it runs: the run sets `PATH` so that `claude` is found. A run
  whose network refuses fails at once and the loop retries (§ Verified). Started within about
  four hours, the remote controls rejoin their kept environments, and their sessions answer
  again. A picker finds them like any other.
- **In the list.** A project with a remote control has ` ⇄` after its name, in every picker,
  and is listed even with no session (§ Projects). While this project's remote control is
  shown, its row has the Focused or Active look of a shown session: the Active colour, and the
  mark that points at it while the client pane has the focus. The cursor goes to that row. The
  footer on this project's row says `Enter:remote control` while it has one.
- **Enter or Space on a project row.** This project's: shows its remote control when it has
  one, running or waiting, otherwise nothing. Another project's: hops there, with `rc-show` when
  it is listed with one. That project's picker shows it, and starts nothing (§ Other projects).
- **Its sessions are not listed.** `claude agents --json` lists them as `kind: interactive`,
  with no `id`, and a `<dir>-NN` name that is not the one claude.ai shows. Nothing in an entry
  ties it to a remote control but its parent process, which is undocumented. The remote
  control's own screen lists them.

## Terminals

One terminal per session, keyed by `id` instead of pane ID. The claude-spaces terminal code
carries over, with the client pane as the split target:

- Each session remembers whether its terminal is visible and its orientation, `bottom` or `side`.
- The preferred size is `terminal_width`/`terminal_height`, or for a percentage the saved share.
  It fits when Claude keeps at least `min_claude_width`/`min_claude_height`.
- On every resize of the outer terminal the shown terminal is re-fitted. A percentage size that
  does not fit is squeezed. A fixed size that does not fit is hidden, unless it was opened
  without room (`.keep`), in which case it is squeezed too.
- The floor is 10 columns or 3 rows. A squeezed size is never saved as the preference.

Further rules:

- A terminal is created with `split-window` in the session's `cwd`, so a worktree session gets a
  shell in its worktree.
- Only the displayed session's terminal is in the main window. Terminal keys act on `displayed`
  (§ Displayed and shown).
- A terminal is killed after the picker's own `claude stop` or `claude rm` has ended its session,
  from any project's picker, or when its `id` has been missing from 5 consecutive successful
  polls. A failed poll never kills anything: a terminal can hold a running process.
- A session was ended when the list says so: it is gone after a remove, and listed and closed
  (§ Actions, This and below) after a stop. One that is missing after a stop proves nothing.
  After a stop the list is read again for about two seconds at most, as the process may be listed
  for a moment after the command returns (§ Verified). When Claude refused, the terminal stays.
- A stopped session that is opened again comes without a terminal.
- A session that Claude puts to sleep keeps its terminal: nobody asked for that, and it happens to
  every session that was not looked at for an hour. So does one stopped outside the picker: it
  looks the same in the list.
- Closing the shell closes the terminal. On the next scan its state is forgotten, and the
  terminal key opens a new one. Nothing brings a dead terminal back on its own.
- The welcome screen has no terminal. When it is shown, or a client exits, the terminal in the
  main window is parked, and comes back with its session.

### Parking

Parking never resizes a terminal. It sits in a hidden `csa:term` window pinned to the terminal's
own size, and it only moves between cells of that size.

Park:

```
SLOT=$(_tmux new-window -d -P -F '#{pane_id}' "$PLACEHOLDER")
_tmux resize-window -t "$SLOT" -x "$W" -y "$H"            # pin the window to the terminal's size
_tmux swap-pane -d -s "$TERM_PANE" -t "$SLOT" \; kill-pane -t "$SLOT"
```

Unpark, with `-v` or `-h` for the orientation:

```
_tmux join-pane -d -s "$TERM_PANE" -t "$CLIENT" -l <size>
```

- Coming out of a window of its own size, the terminal sees no resize.
- `break-pane` must not be used to park. It puts the pane in a full-size window, and following
  it with `resize-window`, even in the same chain, still resizes the terminal.
- A parked terminal does not follow the outer terminal. After the outer terminal is resized, it
  keeps its old size and is resized once at its next show. The pin is not what does this: tmux
  leaves a hidden window alone until it is selected, pinned or not (observed with the pin taken
  out). The pin is what makes the park itself free of a resize.
- **The size on unpark.** Whenever a terminal is about to leave the main window, the picker
  records the client area it sat in (`term/<id>.area`: the client pane's size without the
  terminal). If the area is still that one at the next show, and the orientation is the same,
  the terminal gets the size it has, to the cell. Computing it again from the saved share can
  land a cell off, and would also undo a size the user dragged. If the area changed, the size is
  stale and is computed from the setting or the saved share.
- A fixed-size terminal that a resize hides was squeezed by tmux first. Its record is dropped,
  so reopening it computes the size again, and marks it `.keep` when there is no room.
- Placeholders are tagged with the pane option `@csa_placeholder`. At startup and after a failed
  switch the picker kills any window whose only pane is a tagged placeholder, so a slot left
  behind by a failed chain does not stay forever.
- Hiding or showing the terminal of the displayed session changes the client pane's size while a
  client is attached. That is the user's action and costs the session one resize. The terminal
  itself is still not resized.

Measured the same way as the switches, for bottom and side terminals:

| Operation | `break-pane` and `join-pane` | Pinned slot |
|---|---|---|
| Park | 1 SIGWINCH | 0 |
| Unpark | 1 SIGWINCH | 0 |
| Outer terminal resized while parked | not applicable | 0 |

## Launch and state

The launcher follows the claude-spaces design. Each project gets its own tmux server, named from
`$PWD`. The launcher creates it if missing and attaches. When the picker leaves a `switch_target`
and detaches, the launcher changes to that directory and loops (§ Other projects).

State lives in `${XDG_RUNTIME_DIR}/claude-spaces-agents/<sanitized-cwd>/`, or under
`/tmp/claude-spaces-agents-${UID}/` when `XDG_RUNTIME_DIR` is unset.

Sanitizing turns `/` and `_` into `-`, so two projects can get the same name (`/a/b_c` and
`/a/b-c`). The directory belongs to the one its `project_path` names. The other one gets
`<sanitized-cwd>-<checksum of the path>`, and stays there for as long as that directory exists,
also when the first one is gone. Every lookup goes through `cs_state_dir_of`. The launcher takes a
directory by linking `project_path` into it, which fails when there is one: two projects opened at
the same moment cannot get the same.

- Server names use the prefix `csa`, state root and config use `claude-spaces-agents`, so both
  tools can run on the same project. The prefix must never start with `cs-`: claude-spaces finds
  its own servers by globbing sockets named `cs-*`, and would take these for its own.
- Preflight runs only when the launcher is about to create a server, not on a re-attach, and
  after the export in § Environment: `claude --version` is at least 2.1.345, the first version
  tried whose remote control has `--keep-environment` (§ Remote control), and `claude agents
  --json` exits 0. Otherwise print Claude's own message and exit.
- Compatibility gate: a constant in the script is stamped into `compat_version` at launch,
  exactly when there is no live picker, so only by the launch that is about to build the
  topology. A picker that finds a different value writes `restart_required` and kills the server,
  and the launcher explains once it has the terminal back. Nothing is migrated. A restart costs
  no session, but it kills the terminals.
- The gate also closes on a view whose picker has another project's state directory. Views of two
  projects with the same sanitized path shared one until 0.2.0-dev at `852d23d`. The launcher sees
  it by the server's `CS_FOCUS_IN`, the picker by `project_path`.
- `--reset` kills the server and wipes the state dir. Sessions are untouched; terminals die with
  the server.

| File | Contents |
|---|---|
| `picker_pane` | pane ID of the picker |
| `client_pane` | pane ID of the client pane |
| `displayed` | `id` of the session whose terminal layout the main window has |
| `new_session` | `id` of the last session created here, until it gets its first prompt |
| `term/<id>` | terminal pane ID |
| `term/<id>.shown` | presence = terminal should be visible |
| `term/<id>.orient` | `bottom` or `side` |
| `term/<id>.height`, `.width` | saved percentage share |
| `term/<id>.keep` | presence = fixed-size terminal opened without room |
| `term/<id>.area` | client pane size without the terminal, `WxH`, when the terminal was last in the main window |
| `compat_version` | gate constant this server's topology was built with |
| `restart_required` | marker: the picker found an incompatible server and killed it |
| `project_path` | real filesystem path of the project |
| `switch_target` | project path to hop to, and optionally what to do there: the `id` to show, or `new`, `agents`, `rc` or `rc-show` |
| `pending_load` | what a hop asked for: an `id` to show, or `new`, `agents`, `rc` or `rc-show`; written by the launcher after a hop |
| `<state-root>/agents.json` | shared poll cache |

The state dir is wiped when the recorded `picker_pane` is dead, as today: `term/<id>` holds pane
IDs, and those must not outlive their server.

Persistent files, respecting `$XDG_CONFIG_HOME` and `$XDG_DATA_HOME`:

| File | Purpose |
|---|---|
| `~/.config/claude-spaces-agents/config` | configuration (see § Open questions) |
| `~/.local/share/claude-spaces-agents/project_names` | custom project names, `<path>=<name>`. Characters of the path that mean something in the file or in a pattern are written as `%XX`. An empty name is one that was cleared. Older lines have the sanitized path, which starts with `-`; they are read for a project that has no line of its own |
| `~/.local/share/claude-spaces-agents/seen/<id>` | empty file; its mtime is when the session was last shown |

## Polling

One `claude agents --json --all` call costs about 0.15 s of CPU. At one call per second that is
roughly 15% of a core per picker.

- `poll_interval`, default 2 seconds.
- Polling runs only while a client is attached to the server (`#{session_attached}`). A detached
  picker makes no calls, and refreshes at once when a client attaches. Attention does not suffer:
  it is derived from the state and the transcript, not from watching.
- A detached picker follows the cache: each time it is written, the picker reads it and draws its
  list again. So a hop opens on the current list instead of the one from the last visit. It only
  draws, and keeps the record of remote controls (§ Remote control): terminals, `seen/` files
  and the displayed session are dealt with once a client is attached. With no client attached to any picker nobody writes the cache, and the first one
  attached to is out of date until its first scan.
- Following costs each detached picker about 1% of a core with 27 sessions listed, 5 of them
  working. It grows with the sessions that are working: each one's transcript is read again.
- The result is cached in `<state-root>/agents.json`, shared by every picker. A picker reuses the
  cache when it is younger than the interval, so the cost does not grow with open projects.
- Writes are a temp file plus `mv`. Two pickers refreshing at once both write a complete file and
  the last rename wins; a reader never sees a partial one.
- The picker's own actions (new, stop, remove) refresh immediately and rewrite the cache.
- A failed call keeps the last list and shows the error. An empty list is never shown in place of
  an error.

## Things that are easy to break

- **Empty targets.** `respawn-pane -k -t ""` respawns the active pane, which can be the picker.
  The same goes for `swap-pane`, `join-pane`, `kill-pane`, `resize-window` and `select-pane -T`,
  which would retitle the active pane. Guard every target.
- **Stale pane titles.** tmux keeps a title across `respawn-pane` and after its program exits.
  Any respawn of the client pane that does not set a marker lets following adopt the session
  that was just left. Respawn only through the helper.
- **Unvalidated JSON values.** `id`, `sessionId` and `cwd` end up in command strings, and `name`
  on the screen.
- **Geometry changes while attached.** Moving a terminal before the old client is gone resizes
  the session being left.
- **Parking with `break-pane`.** It resizes the terminal, and `resize-window` afterwards does
  not undo that.
- **Split chains.** The marker, the placeholder, the terminal moves and the attach must stay one
  `_tmux` call, or the placeholder is visible and a stale title can be read.
- **Keying state by `sessionId`.** Every command takes `id`, and `sessionId` is documented as
  present only when set.
- **Matching on display names.** Following compares the pane title with Claude's `name`. Any
  picker-side renaming of sessions would break it.
- **Killing terminals on list data.** A terminal can hold a running process. Never kill one on a
  failed poll or a single missing entry.
- **Reading Claude's state files.** They have what `--json` lacks, and they change between
  versions. The transcript tail is the only exception.
- **Transcript mtime as activity.** It moves when a process stops, restarts, or is attached
  after a while. Use it only to decide when to read the tail again.
- **Trusting the transcript format.** It is internal. When no matching record is found, fall back
  to the mtime for age and order. A format change must cost an exact age, never the list, and it
  must never raise a bell.
- **Removing a session on stale state.** `claude rm` stops work without asking. Check on a fresh
  poll, right before the call.
- **A full poll for every session of a batch.** Each one counts towards the five a terminal's
  session may be missing from (§ Terminals). In a batch they pass in a moment. Read only the list
  between two commands, and poll once at the end.
- **`--cwd` for scoping.** It is a prefix match.
- **Sanitized paths as identity.** Two projects can have the same one. A project is its path: in
  the rows of the list, in the names file, and in `project_path`.
- **One list for every picker.** Nothing a picker has of its own may enter a sort key: not
  `$PWD`, not the cursor. If it does, the list changes at every hop again (§ Projects).
- **Acting on a list with nobody attached.** Every picker in the background reads the same one,
  so a single bad list would close something in all of them at once. They draw it and end nothing.
  And that read is not a poll: if it counted as one, the first poll after attaching would wait
  for the interval.
- **Running a project's command from another project's picker.** New session and agent view
  belong to the project's own picker. Its state dir is wiped by the launcher when its server is
  not running, so nothing written there from outside survives a hop.
- **Shutdown and the tests.** Shutdown ends every server named `csa-*` in tmux's socket
  directory. The tests run in a socket directory of their own and name their own servers
  `test-csa-*`. Without the first, the shutdown test would end the user's views; without the
  second, the harness.
- **Codes mosh drops.** mosh passes neither the dim attribute (SGR 2) nor a cursor colour (OSC 12
  and 112). So the dim look is a grey foreground, and the search field's cursor is a drawn cell,
  there only while the picker is the active pane (§ Verified).
- **The remote control's server name.** Its prefix must match neither `cs-*` (claude-spaces) nor
  `csa-*` (Shutdown would end it).
- **The picker's variables in the remote control.** A tmux server takes the environment of the
  process that starts it. Started with `CS_PICKER` and `CS_STATE_DIR`, every remote session
  would carry them.
- **The picker's variables in Claude.** Every `claude` call from the picker runs without
  `CS_PICKER` and `CS_STATE_DIR`. `claude --bg` can start Claude's supervisor, and every
  background session it starts, in any project, gets its environment: one that ran this script
  would take itself for this picker.
- **The remote control's command as one string.** tmux runs a single string with the user's
  shell, which may not be a POSIX one. Several arguments run without a shell.
- **A trap for the remote control's Ctrl+C.** It reads its keys raw: the key never becomes a
  SIGINT for the loop's shell, and it can take two while it shuts down. Its server counts them.
  A stand-in that takes Ctrl+C as a signal hides this: the tests' one reads raw too.
- **A raw terminal in the wait.** One that dies without restoring the terminal leaves Ctrl+C
  as a plain key, and the wait could not be stopped. Reset it first.
- **`remain-on-exit` to keep a remote control's last lines.** The output goes into the history,
  and the screen shows only `Pane is dead`.
- **A socket as proof of a server.** tmux leaves the socket of a server that ended. Ask the
  server.
- **`--keep-environment` on the remote control.** It is not in `--help`. Without it every start
  registers a new environment, and the sessions of the last one never answer again. Claude
  2.1.332 refuses it: `Error: Unknown argument: --keep-environment`.

## Dropped from claude-spaces

Filler panes and reaping, `panes/<num>`, `new_pane` tracking, the transcript scan and name
resolution, the session names and hidden files (project names are kept), inactive-project
discovery, `cs_discover_servers` and the `.servers/` registry, the `alert-bell` hook and the Stop
hook it needed (the focus hooks stay), and deleting Claude's `sessions/<pid>.json` on close.

The list needs no server discovery: it comes from Claude. Shutdown is the one place that looks
for the other servers, by their sockets, with no registry (§ Actions).

## Testing

Same harness as claude-spaces: an isolated tmux server and the script's functions evaluated up
to the entrypoint marker. The servers of a test run are in a socket directory of their own
(`TMUX_TMPDIR`), apart from the user's views. Claude is replaced by a fake `claude` on `PATH`:

- `agents --json --all` prints a fixture file.
- `attach <id>` records every SIGWINCH to a file and sleeps. Like the real one on a session that
  is not in a tool call, it sets no title. Tests set the pane title themselves to simulate agent
  view, a session opened from it, and a session's own title.
- `--bg`, `stop` and `rm` edit the fixture. `--bg` also records the picker's variables.
- `remote-control` records its arguments, directory and the picker's variables. It reads its
  keys raw, as the real one does, and exits 0 on Ctrl+C (byte 3). Or it ends by itself at once,
  with a message and status 3, leaving the terminal raw.
- Transcripts are fixture files as well, so last activity, the age column and Finished, unseen
  can be tested, including a housekeeping record appended after the last turn.

Terminals run a shell stand-in that records the directory it started in and every SIGWINCH.

`run_tests` runs everything; `run_tests <test_name>` runs one test.

**After every test** a check looks at what is left: the panes, the windows and the state files.

- the picker pane is alive and was never respawned;
- exactly one client pane, beside the picker;
- no placeholder is left anywhere;
- every tracked terminal is alive; at most one is in the main window, it belongs to `displayed`
  and is marked shown; a displayed session's terminal that is marked shown is not parked;
- the main window holds nothing else, and every other pane is a parked terminal alone in its
  window.

The check has a test of its own, which builds each kind of leftover and expects it to be named.

**SIGWINCH.** Terminals are counted across every switch, park and show. The client of the
session being shown is counted too. The client of the session being *left* is not: it dies in
the same tmux call, before it could record anything. A resize in a new client's first moments
cannot be seen either. So the rule "geometry never changes while a client is attached" is also
tested as an order: in the one tmux call of a switch the placeholder comes before any terminal
move, and the new client is started last. One test resizes on purpose and expects both counters
to move.

**The launcher** is tested with the real script, started in a pane of a second tmux server with
a scratch `HOME`: launch, detach, re-attach, the prefix table, the preflight, the compatibility
gate, a hop to another project, a new session started in another project, a shutdown that
closes two views, a remote control that outlives a shutdown, and parking a terminal with a real
client attached.

**Every test has been seen failing.** `run_breaks` holds one or more breaks per test:
lines of `claude-spaces-agents` to damage and the tests that must go red. It applies each to a copy,
runs those tests, and reports any that stay green, any break whose lines are no longer in the
script, and any test no break names. A few breaks damage the test file instead, for the check
that runs after every test.

## Verified

Checked on Claude Code 2.1.325, with throwaway background sessions in an isolated tmux server.

| Check | Result |
|---|---|
| `claude --bg` with no prompt | Works. Exit 0 in 0.4 s. The first line of stdout is `backgrounded · <id>`. The session is `blocked` with `status: idle`. Trust is inherited from a trusted parent directory. |
| `claude --bg` with no supervisor running (2.1.345) | Starts one with the caller's environment: `claude daemon run --origin transient --spawned-by {"label":"claude --bg",…}`. The session it ran and the spare session hosts it keeps for the next one, in any project, carried the picker's `CS_PICKER` and `CS_STATE_DIR`. |
| `respawn-pane -k` on an attached client, mid-turn | The session keeps working, in the same process. |
| Size on attach | Attaching gives the session the client's size. The session keeps it while detached, and re-attaching at the same size changes nothing. A new session starts at 200x50. |
| Switch latency | 180 to 220 ms from the respawn to the first paint. |
| Pane titles | As listed in § Following the client. |
| Exit status of `claude attach` | 0 after `Ctrl+Z`, after leaving agent view, and when its session is stopped. 1 when the session does not exist. Double `Ctrl+C` in a session goes to agent view; it does not exit. |
| Fork | `claude --bg --resume <sessionId> --fork-session` creates a new row, `blocked` with `status: idle`, carrying the source's name. |
| Waiting on the user | A session that asked a question is `blocked`, `status: waiting`, `waitingFor: input needed`. |
| `claude stop` on an idle session | The row stays `done`, with no `pid` and no `status`. Attaching starts a new process. |
| `claude rm` on a working session | Removes it at once (`removed <id>`, exit 0), with no confirmation. The transcript is kept. |
| Transcript | The mtime fails as an activity time: it moved on stop and on restart with no conversation activity. The records carry their own timestamps, and the last `user`, `assistant` or `turn_duration` record gives the real time. Reading it from the final 256 KB of a 4.8 MB transcript took 5 ms. A session with no prompt yet has no transcript. |
| `startedAt` | The process start. It changed when a stopped session was woken. |
| Two clients on one session | Both stay attached and mirror the session. It has one size, which followed the second client. |
| mosh | Checked on mosh 1.4.0 with tmux 3.7c, by recording what mosh-client writes. Dropped: SGR 2 (dim), and OSC 12 and 112 (cursor colour). tmux does not ask a mosh client for extended keys, and mosh drops the request when it is sent directly. Passed: the other attributes, 256 colours, cursor movement, `?25h` and `?25l`, focus events. On an 8-colour terminal tmux sends grey 245 as white, the 237 selection bar as black, and dim as dim. |
| `claude remote-control` (2.1.332) | Run without the flag, from an untrusted scratch directory, in a tmux server of its own, shown through a nested `tmux attach` in a pane of another server. Its trust prompt worked through the nested client. Its keys arrived (space showed and hid the QR code). It redrew at a new size. The outer pane's title stayed the marker. With the outer server killed it kept running, and a new server's attach showed the same environment and session. Ctrl+C on an idle one: exit 0, its session's process gone, its server ended, the nested client exit 0. Its sessions are `kind: interactive` in `--json`, children of its process, and not in agent view. |
| `claude remote-control`, from its code (2.1.332) | Keys are read raw: `if(C===3\|\|C===4){process.emit("SIGINT");return}`. SIGINT, SIGTERM and SIGHUP abort it, and it exits with `process.exit(ce?yQl:0)`, `ce=!nn.signal.aborted&&lt!=="single-session"`, `yQl=4`: 0 when asked to stop, 4 when it ended by itself. |
| `claude remote-control --no-create-session-in-dir --keep-environment` (2.1.345) | Not in `--help`; its message says it needs `--no-create-session-in-dir`. 2.1.332 refuses it: `Unknown argument`. A run keeps the folder's environment in `bridge-pointer.host.json`, in the folder's directory under `~/.claude/projects/` (its path with every character but a letter or digit made `-`), written at start, every hour and at Ctrl+C. The next run logs `Found prior environment … requesting reuse on registration` and registers with it, also 4 s after the last one ended. Ctrl+C logs `Skipping archive+deregister to allow resume`. Without the flag every start registered a new environment, and after a reboot the sessions of the old one got no answer. A run with the flag and `--spawn=worktree`, given a hand-written pointer to that old environment, registered with it, and the sessions messaged since answered again, each in its own worktree. `--forget-environment` deletes the environment. Its warning says it replaces one it finds too old, and that earlier sessions then won't reconnect; not seen. A second run in a folder that one serves exits 69: `Error: This folder is already served by a terminal \`claude remote-control\` on this device. Stop it first.` A run without the flag was refused so for a few minutes after a run with it had ended. |
| The same, with no network (2.1.345) | With its proxy set to a closed port it exits 69 within a second, and the kept environment is left as it was. The next run with the network registers with that environment. A network that hangs instead of refusing was not tried. |
| tmux 3.8 | A socket file outlives its server. `remain-on-exit failed` keeps a failed pane but pushes its output into the history. A command given as several arguments runs without `default-shell`. |

Not verified:

- **A session that moved into a worktree: its `cwd`, and where its transcript lives.** Testing it
  means letting a session edit files in a real repository, which by default also pushes a branch
  and opens a draft pull request.
- **`/resume` in agent view.** Its picker lists the real repository's past sessions.
- **`claude agents --json` with no supervisor running.** Stopping the supervisor would end live
  sessions.
- **The idle reaper.** It acts after about an hour. Its effect on the transcript is inferred from
  `claude stop`.
- **How long a process is listed after `claude stop` returned.** Perhaps not at all. The picker
  allows for two seconds.
- **`claude stop` on a session that is not done.** It should end up `stopped`: a session that
  never got a prompt was found in that state, with no reboot since it started. Stopping one at
  work was not tried. If such a session stayed `working`, the picker would take it for open:
  `:X` would say so, its terminal would stay, and `:S` would leave it alone.
- **Older versions.** All but the remote control was tested on 2.1.325. 2.1.332 refuses
  `--keep-environment`, and the versions between it and 2.1.345 were not tried, so 2.1.345 is
  the preflight minimum.
- **`claude remote-control --no-create-session-in-dir --keep-environment`.** Not seen: Ctrl+C
  while a session is at work, a failure such as no login, a run that ends by itself (an expired
  session, a network outage it gave up on), the limit past which Claude replaces the kept
  environment, and a reboot with a pointer the loop's own run left (the one seen was written by
  hand).
- **`--restore-remote-controls` at a real boot.** It was run by hand in a unit's environment
  (`env -i`, from `/`, with the unit's `PATH`), with a line of a made-up earlier boot, not from a
  unit after a reboot. macOS's `kern.boottime` as the boot was not tried.

## Open questions

- **Retention.** How long finished rows stay in `--all` is undocumented.
- **Config.** Own file with the claude-spaces keys, or read the claude-spaces config.
- **Keys.** The assignments in § Actions are proposals.
