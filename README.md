<p align="center">
  <img src="design/app-icon.png" alt="Loops" width="96" height="96"/>
</p>

<h1 align="center">Loops</h1>

<p align="center">
  <strong>Claude Code tasks on your Mac that get better every run.</strong><br/>
  Loops runs <code>claude -p</code> on a schedule, on an event, or by hand, sends the result to your menu bar and phone, and turns how you respond into a better next run.
</p>

<p align="center">
  <a href="https://loops-website.xlsama.workers.dev"><strong>Website</strong></a>
  ·
  <a href="https://github.com/xlsama/loops/releases/latest">Download</a>
  ·
  <a href="https://github.com/xlsama/loops/issues">Issues</a>
  ·
  <a href="./README.zh-CN.md">中文</a>
</p>

---

## How it works

**Every run evolves.** A loop is a task that keeps running and keeps improving. Each one is a `prompt.md` plus a `loop.json`. When it fires, launchd starts `claude -p`, the agent reads the task and your local environment, and it hands back a conclusion, output files, and anything that needs your sign-off.

Your response is the signal. Confirm, reject, reply, or ignore. Reply "keep it shorter next time" and the agent runs `loops edit` to rewrite the task's `prompt.md`, effective from the next run. Even without an edit, every fresh run starts with your recent replies, approvals, rejections and silences, so it stops repeating what you turned down or let slide.

**Trust is earned step by step.** Outward or irreversible actions (commit, send, publish, delete) don't need permission up front. The agent prepares everything it can, lists each action as its own `LOOPS_CONFIRM: <what>` line, and waits. Approve or reject each one from the menu bar or the CLI, and the agent carries on in the same Claude session. When you keep approving the same kind of action, it offers to stop asking.

**Outputs come back to your environment.** Reports, drafts and ledgers stay on your Mac, so each run builds on the last. Tasks are plain text describing goals and boundaries: when the model gets better, every loop you already have gets better with it.

**Runs on your Mac.** Loops can reach your local files, your intranet, every CLI you have installed, and your logged-in Claude Code — things cloud agents can't. Task configs are plain files with no secrets, so they can live in your dotfiles.

**Agent-first.** The `loops` CLI is the single entry point: every command is non-interactive and prints one line of JSON. The menu bar app calls the CLI for every action, so Claude Code, with the bundled skill, can do anything the app can. Look at results and confirm in the app; create and change loops by talking to Claude Code.

## Features

* **Named schedules** — Standard 5-field cron in local time, several named schedules per loop (daily, weekly, monthly), `{{schedule}}` in the prompt to tell them apart.
* **Workdays** — Built-in China statutory holiday calendar, including make-up workdays; `--workdays` skips holidays.
* **Event triggers** — `loops watch` receives local webhooks or `loops emit`, with debounce windows, hourly rate limits, dedupe by event ID and nested field filters.
* **Inbox** — Failed runs and runs waiting for you in one list, with a red dot on the menu bar icon.
* **Turn-by-turn timeline** — Every input and answer in a run, outputs deduped at the top.
* **Reply, retry, resume** — Reply to any run to continue it in the background, retry a failure in the same session, or resume the session in a new terminal.
* **Notifications** — macOS notifications and [Bark](https://github.com/Finb/Bark) push to your phone, with `always`, `changes`, `failure` or `never`.
* **Result pages** — Upload the conclusion and outputs to Cloudflare R2 or any S3-compatible storage and open them from the phone notification.
* **Reliable by default** — One run per loop at a time with queueing, automatic retries on transient errors, auto-resume after Claude usage limits, a 30-day trash for deleted loops.
* **Claude Code skill** — Create, change and debug loops in plain language. The skill walks the data commands, writes an unattended-ready `prompt.md`, test-runs it in the same environment as the schedule, and reports back.

## Get started

Requires macOS 26 and a logged-in Claude Code CLI (`claude`).

1. Download `Loops.zip` from [Releases](https://github.com/xlsama/loops/releases/latest), drag `Loops.app` into Applications and open it once.
2. Link the bundled CLI and skill:

   ```bash
   mkdir -p ~/.local/bin ~/.claude/skills
   ln -sfn /Applications/Loops.app/Contents/Helpers/loops ~/.local/bin/loops
   ln -sfn /Applications/Loops.app/Contents/Resources/skill ~/.claude/skills/loops
   loops sync
   ```

3. Tell Claude Code what to do:

   > Every weekday at 18:00, turn today's commits into a daily report draft

   Claude Code confirms the folders, format and boundaries, creates the loop, test-runs it on the schedule's environment, and reports the next run time. From then on, read results and reply from the menu bar.

To read protected data such as browser history or Screen Time, give `Loops.app` Full Disk Access once in System Settings.

### CLI

```bash
loops list                                         # loops and next run times
loops run daily-report --launchd-env               # test-run in the schedule's environment
loops inbox                                        # failed runs and runs waiting for you
loops reply daily-report --approve 1 --message "shorter next time"
loops retry daily-report                           # retry a failed run in its session
loops resume daily-report                          # resume the run's Claude session in a terminal
loops --help                                       # every command
```

### Config and data

| Folder | Contents | Safe for git |
|---|---|---|
| `~/.config/loops/` | `config.json` and each loop's `<name>/loop.json` and `<name>/prompt.md` | Yes, no secrets |
| `~/.loops/` | Run records, logs, attachments, events, trash, and secrets (`watch.json`, `bark.json`, `storage.json`) | No |

`~/.config/loops` can be a symlink into your dotfiles repo. On a new Mac, recreate the link and run `loops sync` to rebuild every launchd schedule.

### Phone push and result pages

```bash
loops bark set op://<vault>/Bark/credential        # a 1Password reference, or a Bark key
loops bark test
loops storage set https://<account>.r2.cloudflarestorage.com/<bucket> --access-key-id <id> --secret-access-key <key>
loops storage test
```

Result pages use 7-day presigned links by default, so the bucket stays private. Add `--public-url <url>` if the bucket has a custom domain. Keep one loop's results on your Mac with `loops edit <name> --no-upload`.

## Pricing

**$19 one-time** — good for 2 Macs, lifetime free updates, no subscription. Loops runs on your own Claude subscription; it adds no AI fees of its own.

## Issues & Feedback

This repository is for [bug reports and questions](https://github.com/xlsama/loops/issues). When reporting a bug, include your Loops version (`loops --version`), macOS version, what you did, what you expected, and what happened.
