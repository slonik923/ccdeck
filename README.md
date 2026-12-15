# ccdeck

[![CI](https://github.com/slonik923/ccdeck/actions/workflows/ci.yml/badge.svg)](https://github.com/slonik923/ccdeck/actions/workflows/ci.yml)

Keep track of your **local Claude Code sessions** on Linux and macOS. It answers four questions:

- Which sessions are open?
- Which ones need you, and for what?
- Which ones produced a PR, an artifact or a document?
- Which ones are done?

You get a live dashboard in the browser at `http://localhost:7799`, served by a small background service. There is also a terminal list. Desktop notifications tell you when a session starts waiting on you.

![Dashboard](docs/dashboard.png)

`ccdeck` is one Python 3.9+ file plus one HTML page, using only the standard library. The one optional extra is PyGObject (`gi`, preinstalled on GNOME desktops), which makes Linux notifications clickable. It reads the transcripts Claude Code already writes to `~/.claude/projects/` and never modifies them. PR states come from the GitHub CLI (`gh`) when it's installed.

## Install

### As a Claude Code plugin (recommended)

In Claude Code:

```text
/plugin install ccdeck --marketplace slonik923/ccdeck
```

On Claude Code older than 2.1.275, run `/plugin marketplace add slonik923/ccdeck` first, then `/plugin install ccdeck@ccdeck`. Restart Claude Code or run `/reload-plugins`.

That's all. When a session starts, the plugin's hooks:
- record each session's live state (working, waiting for permission, finished, closed);
- start the dashboard in the background if it isn't already running.

Open it at `http://localhost:7799`, or with `/ccdeck:dashboard`.

For PR states, also install the GitHub CLI (`sudo apt install gh` on Ubuntu, `brew install gh` on macOS) and run `gh auth login`.

On macOS, make notifications clickable, so that a click goes to its session's tab (see [Clickable notifications on macOS](#clickable-notifications-on-macos)): run `/ccdeck:install` first, which adds the `ccdeck` terminal command, then run `ccdeck notifications setup` once in a terminal. It asks before installing anything, so run it in a terminal rather than through Claude.

The plugin adds these commands to Claude Code:

| Command | What it does |
|---|---|
| `/ccdeck:dashboard` | Opens the dashboard in your browser, starting it first if it isn't running |
| `/ccdeck:install` | Adds the background service (the dashboard starts at login) and the `ccdeck` terminal command |
| `/ccdeck:done [note]` | Marks the current session done, with an optional note |
| `/ccdeck:park [note]` | Sets the current session aside for later |
| `/ccdeck:preview <PR or version>` | Tries an unreleased ccdeck PR, version (`0.8.5`) or branch on your sessions, next to your dashboard (see below) |

`/ccdeck:install` copies ccdeck to `~/.local/share/ccdeck`, and the service and command run from that copy. Nothing points at the plugin's versioned cache folder.

**Updates from a terminal.** If you installed the plugin, `ccdeck update` updates it and restarts the service on the new version, keeping its port. It needs the plugin: with a clone, run `git pull` instead.

**Updates.** After a plugin update, the next session's hooks report the new version, and the running dashboard restarts itself on it within a few seconds; an open dashboard tab reloads too. The header and the footer show the version that is running. (Dashboards older than 0.4.3 can't do this yet: restart once with `/ccdeck:install`.)

### From a clone (always-on service, `ccdeck` command)

To get the `ccdeck` terminal command and have the dashboard running from login, even before you open Claude Code:

```bash
git clone https://github.com/slonik923/ccdeck.git ~/ccdeck
~/ccdeck/ccdeck install            # add --no-hooks if you also use the plugin
```

`install` does five things:

1. **Command.** It links `~/.local/bin/ccdeck` to the script in the clone, so `git pull` updates it.
2. **Hooks.** It adds the same hooks to `~/.claude/settings.json`, after saving a backup as `settings.json.bak-ccdeck`. Skip this with `--no-hooks` when you use the plugin. Having both is harmless: a duplicate event is ignored.
3. **Background service.** On Linux it adds a systemd user service, `ccdeck.service`. On macOS it adds a launchd agent, `~/Library/LaunchAgents/io.github.slonik923.ccdeck.plist`. The service starts at login, restarts if it crashes, keeps PR states up to date and sends the notifications.
4. **App launcher** (Linux only). It adds a **ccdeck** entry that opens the dashboard. On macOS, run `ccdeck open` or bookmark the page.
5. **Clickable notifications** (macOS). It offers to install `terminal-notifier` and asks macOS to allow its notifications, as `ccdeck notifications setup` does (see below). It asks before installing anything.

On macOS, `~/.local/bin` may not be on your `PATH`. `install` tells you if it isn't.

Options: `--port 8123`, `--no-hooks`, `--no-service`. To remove everything: `ccdeck uninstall`. Your marks and notes stay in `~/.claude/ccdeck/`.

### Clickable notifications on macOS

Clicking a ccdeck notification should take you to that session's tab in Terminal, iTerm or Warp. On macOS that needs [`terminal-notifier`](https://github.com/julienXX/terminal-notifier); without it, notifications are sent with `osascript`, and macOS opens Script Editor when you click one.

```bash
ccdeck notifications setup
```

It goes through these steps, and you can run it again any time to check:

1. **Install.** If `terminal-notifier` is missing, it offers to run `brew install terminal-notifier`. It needs version 3 or later; if you have 2.x, it offers `brew upgrade terminal-notifier`.
2. **Allow notifications.** It opens `terminal-notifier` once as an app, so macOS asks whether it may send notifications: choose **Allow**. Started from a script, it can't ask, and its notifications are dropped.
3. **If macOS says no,** or the prompt didn't appear, it opens **System Settings > Notifications**. Find **terminal-notifier**, turn on **Allow notifications**, and set the style to **Banners**.
4. **First click.** macOS may ask whether `terminal-notifier` can control Terminal (or iTerm): choose **OK**. That's how it switches to the tab.

If notifications still open Script Editor, `terminal-notifier -diagnose` shows what macOS allows it. Until it's allowed, ccdeck sends notifications the old way (through `osascript`, which macOS lists as Script Editor), so you still get them, as long as notifications from Script Editor are allowed too.

## The dashboard

The page is laid out to answer "what needs me?" first:
- **Needs you** is a queue, oldest first, next to a focus panel. The panel shows the selected session in full: Claude's message and the exact command it wants to run.
- **PRs to fix** are cards.
- Everything else is a compact row, with actions in a menu (or the keyboard).
- The strip of lines under the header has one line per session, coloured by its state.

Click a card or row, or press Enter, for the detail drawer: the full message, resume command, PRs, links, files, tokens, and your note. The actions menu has **Details** too. The page is dark only.

Sessions are grouped by what they need from you. The dashboard refreshes every 2 seconds. The browser tab title and icon show how many sessions need you.

The groups say what you have to do, most urgent first:

| Group | State | Meaning |
|---|---|---|
| 🔴 **Needs you** | Permission needed | A tool call is waiting for your approval |
| | Question for you | Claude asked a multiple-choice question (`AskUserQuestion`) |
| | Plan to approve | Claude wrote a plan and waits for approval (`ExitPlanMode`) |
| | Decision needed | Claude's last message ends with a question or asks you to choose |
| | Error | The last turn ended with an API error |
| 🟣 **PRs to fix** | CI failing | A check failed on one of the session's PRs |
| | Changes requested | A reviewer asked for changes |
| | PR has conflicts | The PR can't merge cleanly |
| 🟢 **Your turn** | PR approved, merge it | The session's PRs are approved and green |
| | Draft PR, review it | The PR is a draft: look it over yourself, then mark it ready |
| | Finished, your turn | Claude finished, and the session is open and waiting for your next prompt |
| | Quiet, interrupted? | The last state was "working", but nothing has happened for 15 minutes |
| 🟡 **In progress** | Working | Claude is running right now |
| | CI running | The PR's checks are still running |
| | Waiting for review | The PR is ready and green, and waits on reviewers |
| ⚪ **Set aside** | Parked | You set the session aside |
| | Closed / Closed mid-task | The process has exited and you haven't marked the session done |
| ✅ **Done** | PR merged | All of the session's PRs are merged |
| | Done | You marked it done (hidden by default) |

"In progress" means someone else is on it: Claude, CI or your reviewers. A PR waiting for review counts as in progress, because you can't approve your own (or your agent's) PR.

**A session with several PRs**, such as a stack, gets one PR chip with a dot per PR, bottom of the stack first. A PR with failing CI, requested changes or conflicts shows its number instead, so you can see which one to fix. The details group the PRs by repo and draw each stack top first, down to the branch it targets, each PR with its CI, review, conflicts and draft state, and the names of the checks that failed. A stack is PRs of one repo where each targets the branch of the one below; two PRs on the same PR's branch are two stacks, each saying which PR it sits on. A check counts by its newest run: a job re-run green passes, and a check cancelled because a newer run of its workflow started doesn't count as a failure (a run cancelled halfway does).

**Review requests.** PRs where a colleague asked for your review aren't part of any session, so they get their own list on the dashboard (and in `ccdeck`), refreshed every 5 minutes with `gh search prs`. Your own sessions' PRs are left out. By default the list includes requests made to a team you're in. If your teams get many of those, `ccdeck review-requests mine` lists only the PRs where you were asked by name; `ccdeck review-requests all` goes back. `ccdeck review-requests off` (or `CCDECK_REVIEW_REQUESTS=0`) turns the list off.

<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:392bc7ccb56d2c91096788c2c352919e3a8a8479fb4e04fba4528cfac3e03452 -->

**Stacks view.** Every stack of your open PRs, one card each with its repo, the branch it merges into and its PRs in merge order. The stacks are grouped by what their bottom PR, the one to merge next, needs: ready to merge first, then fix, then waiting, then gone quiet.

**PRs view.** The "Sessions | PRs" switch at the top shows every open PR you authored in five steps: 1 merge (green and mergeable; resolve the threads you already replied to), 2 fix (CI failing, conflicts, changes requested, or review comments someone else left last), 3 review (your review requests), 4 waiting (CI, reviewers, a base PR it's stacked on, or a draft its session is still working on), 5 clean up (other drafts, or no activity for 14 days). A fix goes to the session that owns the PR while it runs, with a button that copies a message for it. "From sessions" and `ccdeck prs --sessions` include session-owned PRs plus review requests, including PRs without a session owner. Under each PR's next action, a status line shows its whole state: the PR it's stacked on, CI, review (approved, changes requested, or how many reviewers were asked), conflicts or being behind its base, "Ready to merge", and its place in the merge queue or that auto-merge is on. A PR in the merge queue or with auto-merge on waits in step 4. When GitHub reports CI failing, ccdeck checks the full list of checks, so a run that a newer one replaced doesn't count, and hovering shows which checks failed. No AI: `gh api graphql` refreshes every 5 minutes, fetching additional review-thread pages as needed, the same data as `ccdeck prs`. Authored results are limited to 100, with a notice when incomplete. `CCDECK_PR_PLAN=0` turns it off.

<!-- /coderabbit-ai-generated:v1 -->

**Session names.** A session's `@name` (what other sessions use to message it) shows on its row and card. When the session is open in a terminal, clicking the name goes to its tab, like clicking a notification; otherwise it opens the details.

**Goals and session reports.** Sessions tell ccdeck about their own work with `ccdeck report`; the plugin's `report` skill tells them when (after opening or updating a PR, when they wait on you, when they hand you something). A report has a goal ("Ship 1.2"), a priority, the next step, what the session waits on, PRs or issues that must land first, and to-dos only you can do (review, validate, decide or hands-on, with a size). Reports are kept apart from your notes, in `~/.claude/ccdeck/reports/`. Before setting a goal, a session sees the goals already in use (`ccdeck report --goals`), and a goal close to an existing one gets a "Did you mean" hint, so one goal keeps one name. Goals that differ only in case or spacing are the same goal.

**Plans.** A goal can hold a plan: its work items in priority order, each a title with an optional ticket link, size, owner and "after P2" links (`ccdeck plan --goal "Ship 1.2" add "Fix rounding" --url …`). The plan is kept per goal in `~/.claude/ccdeck/goals/`, not in a session's report, so it stays when the session that wrote it ends. A session that works an item says so (`ccdeck report --item P3`), and the item's state comes from that session and its PRs: queued, working, waiting for you, fix the PR, in review, ready to merge, paused, blocked, someone else's, done (its PRs merged) or dropped. A PR belongs to an item when its title or branch has the item's ticket key (VOY-12), when the session working the item owns it, or when it was added with `plan set P3 --pr URL`. In the Goals view, each goal lists its plan with ↑/↓ to reorder, Done, and Start, which copies a `claude` command that starts a session on the item.

The "Goals" view shows one section per goal, with its sessions, their PRs and their steps, your to-dos, and a summary such as "2 PRs: 1 to merge, 1 waiting, 1 to-do for you". Mark a to-do done when you've done it; done ones hide until you turn on "Show done", and clicking Done reopens one (the 20 most recent are kept). "Show done" also shows done goals and a goal's done sessions; "Older closed" shows its sessions closed more than a day ago. The info button explains the view. Goals are sorted by priority, then by their oldest open item. A goal is done once it has no open PRs, no to-dos and no running session. The Sessions view can be grouped by goal ("By goal"), and a goal's chip on a row shows only that goal. The PRs view adds the session's own next step and an "After #N" link to each row; with "Show done" it also lists the merged and closed PRs your sessions owned ("Older closed" adds those of sessions closed more than a day ago). A report much older than the session's last activity is marked as possibly out of date. In a goal, a PR's title opens its session's details, as a session's does; a PR no session owns is shown as just a PR, with a sunken background, a "No session" tag, and a title that opens it on GitHub. No AI is involved: ccdeck shows what the sessions said.

**Settings.** The gear button in the dashboard's header opens a settings panel for review requests, desktop notifications and approvals from the dashboard. It saves to `~/.claude/ccdeck/config.json`, the same file the `ccdeck review-requests`, `ccdeck notifications` and `ccdeck approvals` commands change.

Each card shows:
- the title, folder, branch and number of prompts
- **token usage**: a bar showing how full the context window is, plus output and input tokens. Subagents are included, and hovering shows the breakdown, including cache reads
- the last message: Claude's reply, the permission request, or your own prompt (click it to expand)
- the session's own PRs, with their live state
- its Linear ticket and pages: the ones it started from or created (artifacts, Notion, Figma, Google Docs)
- the files the session wrote

**The session's own things versus the rest.** A PR belongs to the session when the session created it, or when the PR's branch is the session's branch. A ticket or page belongs to it when it's in the session's first prompt, in the branch name (Linear), or the session created it. These are what cards show, and what decides the PR state. Tickets, PRs and pages the session only looked up or mentioned are listed in the details under **Also touched**. A long last message has a "Read the full message" link to the details.

Each card has these buttons:
- **Resume ▸** opens a new terminal window in the session's folder and runs `claude --resume <id>`.
- **Go to tab** replaces it while the session is open: it switches to the terminal tab the session runs in, instead of starting a second `claude` on it. This works in gnome-terminal (X11 and Wayland), tmux (window and pane), iTerm2, Terminal.app and Warp on macOS. In other terminals the dashboard says where the session is open and doesn't start a second one.
- **Copy cmd** copies that same command.
- **Folder** opens the session's folder in the file manager.
- **↻ PRs** re-checks the PR states now.
- **Park**, **Note** and **Done ✓** set your own marks on the session.

Keyboard: `/` jumps to the filter box, `j` / `k` move between sessions, `Enter` opens the details, `r` resumes, `.` opens the actions menu (then `C` `O` `R` `P` `N` `D`), and `Esc` closes whatever is open.

The terminal used for **Resume ▸**:
- **On macOS:** the one you use. With iTerm or Warp installed as well as Terminal, that's the one most of your open sessions run in, or else the one the dashboard was started from; with only Terminal, Terminal. Set `CCDECK_TERMINAL=terminal`, `iterm` or `warp` to choose. Warp has no scripting, so ccdeck writes a tab config to `~/.warp/tab_configs` and opens it.
- **On Linux:** the first one found from GNOME Terminal, Ptyxis, Console, Konsole, xfce4-terminal, Tilix, kitty, Alacritty and xterm.

Any other terminal works through `CCDECK_TERMINAL`, for example `CCDECK_TERMINAL="wezterm start --"`. macOS asks once whether ccdeck may control Terminal or iTerm.

**Resume in a new tab** (in the dashboard's settings, saved as `terminal_tabs` in `config.json`) opens a tab in the terminal's window instead of a new window. It works in GNOME Terminal, Ptyxis, Konsole, xfce4-terminal, iTerm, Terminal and Warp; the others, and a `CCDECK_TERMINAL` command, still open a window. Terminal.app has no scripting command for tabs, so ccdeck presses ⌘T, and macOS asks once for the Accessibility permission. Without it, the session opens in a new window.

## Trying a change before it's released

```bash
ccdeck preview 16          # PR #16 of slonik923/ccdeck
ccdeck preview 0.8.5       # the version 0.8.5: a tag, main, or the open PR that bumps to it
ccdeck preview my-branch   # a branch, tag or commit
ccdeck preview ~/ccdeck    # a local checkout
ccdeck preview stop
```

`preview` downloads that version and runs its dashboard on `http://localhost:7798`, next to your normal one. The header shows which version it is.
- **Shared with your dashboard:** your real transcripts, the live states your hooks report, and which sessions are open in a terminal.
- **Its own:** caches, token and notifications, so it doesn't disturb your normal dashboard.
- **Marks, notes and settings:** it gets a copy of yours, and changes made in the preview aren't kept.

Hooks keep running from your installed ccdeck, so a PR that changes the hooks only takes full effect after it's released.

**Security.** A preview runs downloaded code on your machine. For PRs from forks, it refuses unless you pass `--trust`; read the PR first. Downloads use the GitHub CLI when it's installed, and are kept in `~/.claude/ccdeck-preview/` (the last five).

## Terminal

```text
ccdeck                 sessions grouped by state, then review requests (done ones and closed ones older than 14 days are hidden)
ccdeck -a              everything
ccdeck show 3          details: PRs with state, links, files, last messages
ccdeck resume 3        go to its terminal tab if it is open, otherwise cd into the folder and claude --resume
ccdeck prs             your open PRs in steps: merge, fix, review, waiting, clean up
ccdeck goals           each open goal: its sessions, their next steps, and to-dos for you (--done: also done ones, --all: done goals)
ccdeck plan --goal G   a goal's plan: items in order with their states; add, move, set, done, drop, reopen, close
ccdeck report --goals  the goals sessions use (sessions write reports; see "Goals and session reports")
ccdeck done 3 [note]   mark solved             ccdeck undone 3
ccdeck park 3          set aside               ccdeck unpark 3
ccdeck note 3 text     attach a note
ccdeck open            open the dashboard
ccdeck serve           run the dashboard in the foreground (instead of the service)
ccdeck review-requests mine   list only PRs where you were asked to review by name (all | mine | off)
ccdeck preview 16      try PR #16 next to your dashboard (ccdeck preview stop)
```

**`ccdeck resume`.** A closed session starts again: ccdeck goes to its folder and runs `claude --resume`. An open one is never started a second time: ccdeck switches to its terminal tab, and if it can't (a terminal it doesn't know), it says so and stops. Extra arguments (`ccdeck resume 3 --model opus`) skip the tab and go to `claude`, so they start it again.

`3` is the row number from the last list. A prefix of the session id also works.

## How it works

- **Transcripts.** `~/.claude/projects/*/*.jsonl` provides each session's title, folder, branch and messages, plus the PR, artifact and document links Claude posted or created, and the files it wrote. Parsing is cached by file size and modification time.
- **Hooks.** The hooks (`SessionStart`, `UserPromptSubmit`, `PostToolUse`, `Notification`, `Stop`, `SessionEnd`) write a small state file for each session to `~/.claude/ccdeck/state/`. That's how the tool knows exactly whether a session is working, waiting for permission or finished. The file also records the Claude process, so a crashed session isn't shown as running. Without hooks, these states are guessed from running `claude` processes and the end of each transcript.
- **PR states.** `gh pr view` is called for PRs in sessions that aren't done. Open PRs are re-checked every 3 minutes, and every minute while CI is running.
- **The server** listens only on `127.0.0.1`. The API needs a random token, stored in `~/.claude/ccdeck/token`, which only the dashboard page receives. Requests whose `Host` header isn't localhost are rejected. Together, these stop other websites from reading your sessions or opening terminals. They don't separate OS accounts: anyone logged in to the same machine can open the page, so it can see your sessions and PRs (titles, branches, states). On a shared machine, don't run the dashboard.
- **Token usage** comes from the `usage` that Claude Code saves with each response. Each response is counted once, even though it's saved on several entries. The context bar uses the size of the latest request against the model's window: 1M for current models, 200K for Claude Haiku 4.5 and older models. To use a different limit, set `CCDECK_CONTEXT_LIMIT`. Tokens are shown rather than dollars, because many people use Claude Code on a subscription and prices differ by model.
- **Dashboard autostart.** With the plugin, the `SessionStart` hook starts `ccdeck serve` in the background when nothing answers on the port; it logs to `~/.claude/ccdeck/serve.log`. It doesn't do this when the systemd service or launchd agent is installed. To turn it off, set `CCDECK_AUTOSTART=0`.
- **Notifications** appear when a session moves into *Needs you*, *PRs to fix* or *Your turn*. Clicking one goes to that session's terminal tab:
  - **Linux:** it raises the window in gnome-terminal (or selects the tmux pane). That needs PyGObject (`python3-gi`, preinstalled on GNOME); without it, notifications come from `notify-send` and clicking them does nothing.
  - **macOS:** it switches to the tab in Terminal, iTerm or Warp. That needs `terminal-notifier` 3 or later, which `ccdeck notifications setup` installs (or upgrades) and gets allowed (see [Clickable notifications on macOS](#clickable-notifications-on-macos)). Without it, notifications come from `osascript`, and clicking one only opens Script Editor.

  Turn them off or on with `ccdeck notifications off|on`, or one channel at a time with `ccdeck notifications desktop off` (desktop is the only channel so far). The setting lives in ccdeck's `config.json`; `CCDECK_NOTIFY=0` turns them all off whatever it says.
- **The bell** at the top right lists the notifications you haven't acted on, at most one per session, and each session with one shows a bell next to its title. A notification goes away as soon as you act on it: you send the session another message, answer its permission prompt, click the desktop notification, or the session closes. PR notifications stay available after the session closes until the PR state changes or you dismiss them. You can also dismiss one, or clear them all, from the bell's menu. Clicking one opens its session's details, where the whole notification comes first, with a Dismiss button. On Linux with PyGObject, the desktop notification is withdrawn at the same time; without it, and on macOS, it stays in the desktop's list until you close it.
- **Only your sessions.** Runs of `claude -p` and the Agent SDK (scripts and tools that call Claude) aren't listed: they never wait for you. One you resume in a terminal is listed again.
- **Running or closed.** A session counts as running in one of two ways:
  - **Reported by hooks:** its hooks recorded the Claude process, and that process is still alive with the same start time.
  - **Guessed:** for sessions no hook has reported on (for example, ones started before you installed the plugin), N `claude` processes in a folder mark that folder's N most recent sessions as open. A `claude --resume <id>` process marks exactly that session.

  The details drawer shows which way it was decided.
- **Linear, Notion and artifacts.** Links count when you paste them in a prompt, when Claude mentions them, or when a tool creates them. Titles come from the tool results or from the page's URL.
  - Linear tickets also come from the branch name (Linear's `you/eng-42-title` format), from Linear tool calls, and from plain mentions like "ENG-42".
  - A branch name or plain mention counts only when its team key has appeared in a real Linear URL somewhere, or is listed in `CCDECK_LINEAR_TEAMS=ENG,OPS`. So "UTF-8" isn't taken for a ticket.
  - The workspace for links is learned the same way; you can also set it with `CCDECK_LINEAR_WORKSPACE`.
- **Processes.** On Linux, ccdeck reads `/proc`. On macOS it takes one `ps` snapshot per refresh and uses `lsof` for working folders. A process's start time is compared too, so a reused pid isn't mistaken for a live session.

## Limits

- Only **local** sessions are covered. Cloud sessions are listed at claude.ai/code.
- "Decision needed" is a heuristic: the last paragraph ends with `?` or contains phrases such as "should I" or "do you want".
- Links are collected from Claude's own messages and from the results of tools that create things. URLs Claude only read are not included.

## Development

```bash
python3 -m unittest discover -s tests -v
```

The tests run against a throwaway `HOME` with synthetic transcripts and a fake `gh`.

**Screenshots for PRs.** `scripts/demo_data.py` writes a demo `HOME` of made-up sessions, so you can run any version of ccdeck on the same data: `HOME=/tmp/demo PATH=/tmp/demo/bin:$PATH python3 ccdeck serve --port 7800`. PRs that change the dashboard show it before and after on that data; `CLAUDE.md` has the details.

**AI review.** Pull requests get automatic reviews from CodeRabbit (free for public repos). Its settings are in `.coderabbit.yaml`, and the rules it reviews against are in `.github/styleguide.md`. Ask for a re-review with `@coderabbitai review`.

**Merging into `main`** needs all of these:
- the CI jobs pass;
- every review conversation is resolved, so an open comment (critical or not) blocks the merge;
- the **AI review gate** check passes (`.github/workflows/ai-review.yml`): CodeRabbit isn't requesting changes;
- the **CodeRabbit** check passes, which means CodeRabbit has reviewed the latest commit.

One gap: when CodeRabbit is rate-limited or skips a review, its check ends neutral or skipped, and GitHub counts both as passing. Before merging, look at the CodeRabbit check on the PR's last commit; if it says skipped or rate-limited, comment `@coderabbitai review` and wait for it. The gate can't enforce this: CodeRabbit's check finishes after the gate runs and posts no review when it finds nothing, so nothing would re-run a stricter gate.

The rules are in `.github/rulesets/main.json`. GitHub applies them only after they're imported once, under Settings → Rules → Rulesets → New ruleset → Import a ruleset.

**What the gate is for.** It's a safety net for the maintainer's own PRs and agents' PRs, not a control against a hostile PR. The gate runs the workflow from the PR's branch, so a PR could replace it with a job that passes under the same name. That's accepted here: GitHub doesn't run workflows from a first-time contributor's fork without approval, every PR is merged by hand, and a change under `.github/workflows/` shows in the diff. If outside contributions grow, move the gate to a trusted evaluator (`pull_request_target` and `workflow_run`, which run from `main`) that sets its own commit status and fails PRs that change `.github/workflows/`.

**Releasing.** Claude Code updates an installed plugin only when the `version` in `.claude-plugin/plugin.json` changes. Bump it, and `VERSION` in `ccdeck` with it, in every release; CI checks that the two match. Users then get it by running `/plugin marketplace update ccdeck` and updating ccdeck from the `/plugin` menu (or reinstalling it).

## License and affiliation

MIT, see `LICENSE`. ccdeck is an independent project and is not affiliated with or endorsed by Anthropic. "Claude" and "Claude Code" are trademarks of Anthropic.
