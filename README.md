# Claude Code usage dashboard

Parses the local Claude Code transcripts (`~/.claude/projects/**/*.jsonl`),
keeps a permanent copy of the usage in a SQLite history, aggregates token usage
per **model**, **project** and **day**, and prices it at **API rates** so you can
see what your Pro subscription usage would have cost on the API plan.

No dependencies — Python 3.11+ standard library only.

## Install (no Python needed)

Each [release](https://github.com/goldeneye13/ClaudeUse/releases) has a standalone
`claude-use` build for Windows (x64), Linux (x64) and macOS (Apple Silicon).
They're unsigned, so expect a first-run warning: on Windows click **More info →
Run anyway**; on macOS run `xattr -d com.apple.quarantine claude-use` once.

Download it, then install it from wherever it landed, with everything:

```powershell
.\claude-use-windows-x64.exe --install --all     # or ./claude-use --install --all
claude-use --version
```

`--all` adds the opt-in [auto-import](#auto-import-optional): a Claude Code hook
that updates the history in the background whenever a session starts. Leave out
`--all` to install the app alone. If the hook can't be added (e.g.
`~/.claude/settings.json` isn't valid JSON), the app still installs. It tells you
what to run once that's fixed, and exits with code 1.

`--install` copies the executable to `%LOCALAPPDATA%\Programs\claude-use\` on
Windows, and adds that folder to your user `PATH` (new terminals pick it up), or to
`~/.local/bin/` on Linux and macOS (put that folder on `PATH` if it isn't). It
creates its folders, and on the first install writes
`~/.config/claude-use/config.toml` after asking where to keep a backup copy of the
history (see [Backup copy](#backup-copy-optional)). `~` is `%USERPROFILE%` on
Windows. A reinstall replaces only the executable and its shortcuts, and never asks
again. On Windows, close any running `claude-use` first.

Nothing is scheduled: no Task Scheduler task, systemd timer, cron job or launchd
agent. 2.x scheduled the import that way and set an alarm task after every Claude
response for its cache clock (a status line plus `Stop`/`SessionEnd` hooks), and
Windows Defender flagged the install as `Behavior:Win32/Persistence.A!ml`.
Installing 3.x over 2.x removes all of it, and on Windows moves the executable out
of `~\.local\bin`.

It also adds a way to launch it, which refreshes the history and opens the
dashboard:

- **Windows:** a Start Menu entry, **Claude Use** (pin it to the taskbar from
  there), and an entry in **Settings > Installed apps** whose Uninstall button
  works.
- **Linux:** `~/.local/share/applications/claude-use.desktop`, so it shows in your
  app menu, with an Uninstall action on right-click.
- **macOS:** none; run `claude-use` from a terminal.

To upgrade, download the new release and run `--install` again.

To uninstall, run `claude-use --uninstall` (or use Installed apps on Windows). It
removes the executable, the shortcuts and `~/.cache/claude-use`, and prints what
it leaves behind for you to delete by hand if you're done with them: your settings
(`~/.config/claude-use`), the history DB (`~/.local/share/claude-use`), the
[auto-import log](#auto-import-optional) (`~/.local/state/claude-use`) and the
backup copy. It removes the [auto-import](#auto-import-optional) hook and anything
2.x left, and warns about any other scheduled task that still runs
`claude-use`, but doesn't remove it.

The installed `claude-use` takes the same options as the script below.

## Usage

```powershell
python usage_dashboard.py              # print summary, write dashboard.html, open browser
python usage_dashboard.py --no-open    # just generate dashboard.html
python usage_dashboard.py --serve      # live server on http://localhost:8377 (re-parses on refresh)
python usage_dashboard.py --import-only  # just update the history DB (the auto-import hook does this silently)
python usage_dashboard.py --db PATH    # use a different history DB, one-off
```

`dashboard.html` is written to `~/.cache/claude-use/` and opened from there.

## Usage history

Claude Code deletes transcripts older than `cleanupPeriodDays` (default **30**)
in `~/.claude/settings.json`. So every run first copies what the transcripts
hold into a SQLite database, and the dashboard is built from the database,
which covers everything since the first run.

- Location: `~/.local/share/claude-use/usage.sqlite` (`~` is `%USERPROFILE%`
  on Windows), or under `$XDG_DATA_HOME` if set. `--db` points one run elsewhere.
- One row per API response in table `messages`, keyed on
  `requestId:message.id`. Re-importing a message replaces its row, so runs are
  idempotent; rows for deleted transcripts are kept.
- Only token counts are stored, never cost. Cost is computed from `PRICING` at
  render time, so rate corrections apply to the whole history.
- It's a plain SQLite file: open it with [DB Browser for SQLite](https://sqlitebrowser.org/),
  DBeaver, the `sqlite3` CLI, or Python. In DB Browser, use **File > Open
  Database Read-Only**: unsaved changes there (a cell edit, an UPDATE not yet
  written) lock the DB, and the dashboard or a background import waits 15 s, then
  stops with a one-line message and changes nothing. Don't open it from two
  machines at once.

### Backup copy (optional)

The DB is the only copy of history Claude Code has already deleted, so you can
keep a snapshot somewhere durable (e.g. a Drive-synced folder). The first
`--install` asks for that folder: it proposes `$OWNED_DATA_HOME/claude-use` if that
env var is set, and a blank answer means no backup. To set or change it later:

```powershell
claude-use --install --data-dir "D:/Drive/claude-use"
```

That writes `data_dir` to `~/.config/claude-use/config.toml` (and creates the
folder); editing that line by hand works too:

```toml
data_dir = "D:/Drive/claude-use"
```

Every import then writes a consistent snapshot there (`VACUUM INTO`, then an
atomic rename), and if the live DB is ever missing (new machine) the next run
starts from the snapshot. The live DB never sits in the synced folder, because a
sync client can upload a SQLite file mid-write. If `data_dir` doesn't exist the
run stops with an error instead of creating it. `--db` runs skip the snapshot.
Run it from one machine only: the last machine to finish overwrites the snapshot.

Only history since the first run can be kept, so it's worth raising
`cleanupPeriodDays` as well.

### Links to other dashboards (optional)

If you also use other LLM services, the header can link to their own dashboards
(a LiteLLM admin UI, OpenRouter's activity page, and so on). Add one `[[links]]`
table per link to `~/.config/claude-use/config.toml`, in the order you want them:

```toml
[[links]]
name = "LiteLLM"
url = "https://litellm.example.com/ui"

[[links]]
name = "OpenRouter"
url = "https://openrouter.ai/activity"
```

They open in a new tab. Only `http://` and `https://` URLs are accepted, and a
malformed entry stops the run with an error. With no `[[links]]` the header is
unchanged.

### Auto-import (optional)

Every launch of the dashboard imports first. To keep the history current without
opening it, have Claude Code run the import for you:

```powershell
claude-use --enable-auto-import     # adds a hook to ~/.claude/settings.json
claude-use --disable-auto-import    # removes it
```

That adds one `SessionStart` hook at the user level, so it covers every project.
Whenever a session starts, resumes or is cleared, it runs the installed
`claude-use` to import in the background (`async`: Claude Code doesn't wait for
it). Transcripts only change while you use Claude Code, so that's the only time an
import is needed, and it takes a second or two, so there's no throttle. It prints
nothing, since Claude Code can add a `SessionStart` hook's output to the session's
context. If the DB is locked, it gives up quietly and the next session catches up.

Instead, each run appends one line to `~/.local/state/claude-use/claude-use.log`
(under `$XDG_STATE_HOME` if set): time, version, host, what ran, `ok` or `error`,
and the message count or the one-line error. Look there when the history seems
stale. Once it passes 256 KB it's cut back to the last 1,000 lines. Runs you start
yourself print to the console as always and don't write to it.

```
2026-12-15T23:09:38-07:00  3.0.0  laptop  import  ok  12 new, 20,334 stored (2.2s)
2026-12-15T23:10:38-07:00  3.0.0  laptop  import  error  ~/.local/share/claude-use/usage.sqlite is locked by another program (...)
```

It needs the installed executable. Your status line and other hooks are left alone,
and `--uninstall` removes it too.

`dashboard.html` is fully self-contained (data embedded, no CDN, works offline)
and supports light/dark mode. It shows:

- stat tiles: estimated API cost, prorated Pro cost, API÷Pro ratio, tokens, messages
- daily chart stacked by model (hourly for **Today**), showing either:
  - **Cost**: API-equivalent cost
  - **Tokens**: per model, from the bottom: context rebuilt after a cold cache
    (striped), new input (light: uncached input and other cache writes) and output
    (solid), so a big read with a tiny answer is visible. Cache reads are left out of the bars (they're
    ~98% of all tokens, the same context re-read every turn) but listed in the
    tooltip.
- **Cold-cache refires**: requests that rebuilt their whole context because the
  cache was gone, with their count, tokens rebuilt, extra cost (writing the
  context instead of reading it warm), warm-cache hit rate, a per-day (or
  per-hour) chart, a table of causes and the refires per project. See below.
- **Breaks and the cache clock**: a histogram of how long you were away before
  coming back to a session (breaks of 5 minutes or more), with the 60-minute
  cache expiry marked and the returns that rebuilt the context striped. Plus
  **close calls**: returns 45 to 60 minutes later with the cache still warm, per
  day, and what rebuilding that context would have cost.
- by model and by project: bars that follow the Cost/Tokens switch, plus detail
  tables with every token type and cost
- range filter (Today / 7 / 30 / 90 days / all) that re-scopes everything. Ranges
  end today, not on the last day with usage, so Today is blank until you've used
  Claude Code that day.
- remembers the last range and Cost/Tokens choice in the browser (Today and Cost
  the first time, or if browser storage is blocked)

## Cold-cache refires

Claude Code caches the conversation for **1 hour** after each request (it writes
almost everything with the 1-hour TTL). Come back later than that and the next
request has to write the whole context again, at 2× the input rate instead of
reading it at 0.1×.

A request counts as a refire when its cache writes are at least **80%** of a
context of at least **20K** tokens (`REFIRE_WRITE_SHARE`, `REFIRE_MIN_CONTEXT`).
Real requests split cleanly: about 97% rewrite under 10% of their context, and
refires form a separate cluster at 80% and above.

The cause comes from the previous request in the same transcript, captured when
the transcript is imported (the history DB keeps it after Claude Code deletes
the transcript):

| Cause | Meaning |
|---|---|
| idle > 1h | came back after the cache expired |
| idle 5m-1h | back within the hour, but the cache was already gone |
| model switch | the model changed mid-session (caches are per model) |
| compaction | the context was compacted, then rewritten |
| session start / subagent start | the first request of a transcript |
| other | no gap or known event |
| unknown | imported before causes were tracked, transcript since deleted |

## How costs are computed

Each assistant message in the transcripts carries a `usage` block. Duplicated
streaming lines are deduped on `(requestId, message.id)`; subagent transcripts
(`<session>/subagents/*.jsonl`) are included. Per model, per MTok:

| Model              | Input | Output | Cache write 5m (×1.25) | Cache write 1h (×2) | Cache read |
|--------------------|------:|-------:|-----------------------:|--------------------:|-----------:|
| Fable / Mythos 5.1 | $10   | $50    | $12.50                 | $20                 | $0.25¹     |
| Fable / Mythos 5   | $10   | $50    | $12.50                 | $20                 | $1.00      |
| Opus 5 / 4.8 / 4.7 | $5    | $25    | $6.25                  | $10                 | $0.50      |
| Sonnet 5           | $2    | $10    | $2.50                  | $4                  | $0.20      |
| Sonnet 4.6         | $3    | $15    | $3.75                  | $6                  | $0.30      |
| Haiku 4.5          | $1    | $5     | $1.25                  | $2                  | $0.10      |

¹ Cache reads are ×0.1 of the input rate on every model **except** Fable 5.1 and
Mythos 5.1, which read at ×0.025. This matters: cache reads are ~95% of all
tokens Claude Code sends, so applying the wrong multiplier skews the total more
than any other rate here.

Rates are version-aware — the model id is matched most-specific-first, so
`claude-sonnet-5` prices at $2/$10 while `claude-sonnet-4-6` prices at $3/$15.
Retired models (Opus 4.1, Haiku 3.5) keep their own rates for older transcripts;
anything unrecognized falls back to Opus-tier.

**Fast mode** (`usage.speed == "fast"`, research preview on Opus 5 / 4.8) bills
at $10/$50 with the cache multipliers stacked on top; those rows are labelled
`<model> (fast)` in the output.

**Web search** costs $10 per 1,000 searches. **Web fetch is free** — you only pay
for the fetched content as input tokens, so `web_fetch_requests` is not billed.
Claude Code runs each `WebSearch` as a separate background request that isn't
written to the transcript, so `web_search_requests` there is always 0. Searches
are counted from the `WebSearch` tool calls instead (the larger of the two, so
nothing counts twice). That prices the search fee, but the tokens that background
request spends on the results aren't in the transcript and aren't counted.
History imported before this change keeps 0 searches once its transcripts are
gone.

The full 1M-token context window is charged at standard rates on Claude 4.6 and
later, so there is no long-context premium tier to account for. Estimates use
standard (non-batch) rates and assume global routing (no `inference_geo: "us"`
1.1× data-residency multiplier).

The subscription comparison assumes **Pro at $20/month**, prorated over the
selected range — edit `SUBSCRIPTION_MONTHLY` / `SUBSCRIPTION_NAME` at the top of
`usage_dashboard.py` if you're on Max ($100/$200).

## Files

- `usage_dashboard.py` — parser, SQLite history, pricing, CLI, tiny HTTP server, installer
- `template.html` — dashboard template (data injected at `/*__DATA__*/`)
- `assets/` — the app icon: `make_icon.py` holds its geometry and writes `icon.svg`,
  `icon.ico` (built into the Windows exe), `icon.png` (the Linux launcher's) and the
  dashboard's inline favicon. Run it by hand when the icon changes (needs Pillow,
  which the app itself doesn't), and commit what it writes.
- `~/.cache/claude-use/dashboard.html` — generated output (safe to delete/regenerate)
