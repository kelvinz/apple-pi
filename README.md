# apple-pi

A UI and workflow extension for [Pi](https://github.com/earendil-works/pi). It adds provider usage, local reset times, a custom footer, and transcript controls. Pi loads it directly from your Git clone.

## Features

- Provider usage for Codex and Z.ai: percentage left, a usage bar, a reset countdown, and the local reset time. A thin line cut into each bar marks how much would be left if you used the window evenly: colour past the line is quota to spare, and a line out in the used part means you are using it too fast. The new OpenAI subscription login can show separately labelled Codex CLI quota from an existing CLI login. Extra Codex quota windows appear when the provider reports them. A failed refresh keeps the last good numbers and adds a "showing last result" line. Other providers and ordinary OpenAI API-key setups show "no usage endpoint".
- A footer with the directory, Git branch, session name, token use, cost, context use, model, thinking level, average output speed of recent replies, and extension status.
- Small titles above tool calls, assistant replies, and thinking blocks. Built-in tool results and expand/collapse controls stay in place.
- A **previous message** button above the fullscreen editor.
- Fullscreen copy that joins transcript-wrapped lines while keeping intentional line breaks. In Herdr (the terminal app or the desktop app), selected text goes to the clipboard of the computer viewing the chat, including remote chats. No setting is needed.
- Automatic continuation after a subscription usage limit resets, with messages added while waiting included on resume. No settings or enable command.
- [Auto permissions](#permission-modes) run known local work at once and let a model check the rest. You are asked only in rare cases. Pi default disables apple-pi’s checks.

Reset times use the computer's local time zone and a 24-hour clock:

```text
5-hour: resets 3h 42m (18:30)
weekly: resets 2d 5h (Sun 4 Oct, 18:30)
```

Windows shorter than one day show time only, even across midnight. Daily, weekly, monthly, and unknown windows show the weekday, date, and time. Narrow layouts wrap onto extra lines, so the reset time and the `/login` command in an expired-token message stay whole. Missing timestamps show no reset details; passed timestamps show `resets now` with the scheduled time until fresh data arrives.

## Install

Do these steps in order on each computer. Pi loads the repository in place: `pi install .` records the clone's path in `~/.pi/agent/settings.json`, so the clone can live in any folder except `~/.pi/agent/extensions/`. Each computer can use a different path.

### 1. Check the requirements

You need Git, Node.js 22.19 or later, pnpm, and `@earendil-works/pi-coding-agent`. The tests run against Pi 1.10.0. Pi supplies the runtime dependencies, including the `registerToolRenderer` API for tool titles. No build step is needed.

Run `pi --version`. If Pi is missing, install the tested version:

```bash
pnpm add -g @earendil-works/pi-coding-agent@1.10.0
```

### 2. Clone the repository

In the folder where you keep Git repositories:

```bash
git clone https://github.com/kelvinz/apple-pi.git apple-pi
cd apple-pi
```

A private repository needs a GitHub account with access.

### 3. Register the folder with Pi

From the `apple-pi` folder:

```bash
pi install .
pi list
```

The package's `package.json` tells Pi to load `extensions/apple-pi.ts`.

### 4. Reload and check

Run `/reload` in an open Pi session, or start a new one. Installation is done when:

- `pi list` shows your local `apple-pi` folder.
- Pi shows the custom footer.
- After signing in (below), `/usage` shows the limits of a supported provider's model.

### Provider access

Sign in separately on each computer with Pi's `/login` command for legacy Codex. For the new **OpenAI → Sign in with ChatGPT** login, keep your active model under `openai`. Its token cannot read the old quota endpoint, so apple-pi reads an existing Codex CLI subscription credential from `~/.codex/auth.json` (or `$CODEX_HOME/auth.json`) only to read quota: the footer shows it, and auto-resume uses it to time retries. Run `codex login` with the **same ChatGPT account** if that credential is missing, then `/usage` in Pi. The CLI refreshes its own token whenever you use Codex, so an expired token usually only needs a Codex request (or `codex login`). If the CLI keeps its login in the OS credential store (`cli_auth_credentials_store = "keyring"`, or `"auto"` where a store is available), there is no `auth.json` to read and the footer asks for `codex login`; set `cli_auth_credentials_store = "file"` in the Codex config and sign in again to use this feature. The extension does not refresh or write the CLI credential, change chat authentication, or send the new OpenAI token/API keys to the Codex quota endpoint.

Rows are labelled **codex CLI**. The quota belongs to whichever account the CLI is signed in to, and Pi's OpenAI subscription usage counts against it. OpenAI's Subscription Sharing limit can stop Pi before the window shows 100%; on 2026-10-23 it stopped Pi once at 98% and once at 100%. Without a usable CLI login, the footer shows setup guidance and `https://chatgpt.com/settings/usage`.

Z.ai's key is resolved through Pi itself (`modelRegistry.getApiKeyForProvider`), so a saved literal key, a saved reference to `ZAI_API_KEY`, and a saved credential command all work exactly as they do for chat requests; apple-pi never interprets Pi's credential storage. Only the provider for the active model is queried.

Pi credentials, sessions, and machine settings stay out of this repository.

## Edit and sync

Edit `extensions/apple-pi.ts` in your clone, then sync through Git.

On the computer where you made changes:

```bash
pnpm test
git add extensions tests README.md package.json .gitignore
git commit -m "Update apple-pi"
git push
```

On the other computer:

```bash
git pull --ff-only
```

Then run `/reload` in Pi. Commit and push before switching computers. If `git pull --ff-only` fails, resolve the Git changes by hand so neither copy is overwritten.

`pi update --extensions` does not pull this working repository; `git pull` is the update path.

## Copy from a remote chat

In Pi's fullscreen chat, select text and copy it as usual. Inside Herdr, apple-pi sends the selection through the terminal to the clipboard of the computer viewing the chat. It does not rely on SSH environment variables, which can be missing in persistent remote panes. This route is used in both local and remote Herdr panes; it does not write to the remote Mac's native clipboard. A Herdr pane is one with `HERDR_ENV=1` (the Herdr terminal app) or `HC_TERMINAL_ID` (the Herdr desktop app, whose terminals all run in herdr-core, on this machine or another).

Paragraph formatting stays the same: transcript-wrapped lines are joined, while intentional line breaks, lists, tables, and code are preserved. Outside Herdr, Pi's usual clipboard route is unchanged. Closing the session or removing apple-pi restores Pi's normal copying. Pi's separate `/copy` or “copy last reply” action without a selection, and Claude's copy actions, are not changed.

The viewing terminal must allow terminal clipboard writes (OSC 52). “Copied” means the request was sent; the terminal gives no confirmation that it accepted it. A write error or a selection over 100,000 base64 characters (75,000 UTF-8 bytes) shows an error instead. Copy a smaller selection if needed. The extension does not read the clipboard, create clipboard-sync jobs, or save copied text.

## Automatic resume

In long-lived Pi terminal and RPC sessions, a finalized assistant usage-limit error automatically schedules `continue` for the reset time plus one minute. Pi's own retries finish first. There is nothing to configure or turn on.

The footer shows `Auto-resume at …` when the error or fresh usage gave a reset time, or `Auto-resume retry at … · reset time unknown` when it is only a backoff retry. You can keep submitting messages while it waits: they appear in the transcript as `apple-pi-queued` entries, including attached images, without starting another model request or changing the deadline. Pi sends these entries to the provider as user messages when the thread continues. Ordinary slash commands still work normally; they are not queued by this feature.

When the error says how long to wait, apple-pi counts from the time of the failure and adds one minute. It sets that timer before refreshing the footer. A slow refresh or a second settlement event cannot move the deadline.

Without a hint, apple-pi uses the first future reset of a main quota window, regardless of usage. Usually this is the 5-hour reset. A weekly reset that comes first also resets the 5-hour window. OpenAI subscription models use Codex CLI quota. Stale data, passed resets and extra quota buckets do not count. If no reset time is available, retries wait 15 minutes, then 30 minutes, then one hour each. A failed quota lookup, an ordinary HTTP 429 or a successful reply mentioning limits cannot start auto-resume.

**There are no crons or background jobs.** Only the running Pi session owns the timer. Closing/exiting Pi, replacing the thread, or `/reload` clears it; reopening a thread does not restore an old timer. Changing the model or navigating to another branch also clears it. Messages already added to the transcript remain saved. Detaching from Herdr is different from closing Pi: if the remote Pi process stays alive, it will still resume.

Pi must stay running, and the timer waits for Pi to be idle and for extension approval/question dialogs to close. The resumed agent uses your existing tool permissions and may continue executing tools unattended. One-shot print/JSON runs do not schedule continuations.

## Permission modes

**Auto is the default.** Use `/permissions` to choose between **Auto** and **Pi default**. The footer shows your choice until reload or the next session.

- `/permissions auto` turns on apple-pi's guard.
- `/permissions pi` turns it off completely, including for deletes, installs and pushes. This does not override project trust, operating system restrictions or other extensions such as T3 Code's approval hook.

To change the default, set `permissionMode` in **`~/.pi/agent/apple-pi.json`**, not Pi's `/settings` or project settings. Keep any existing `throwaway` entries. For example:

```json
{ "permissionMode": "pi" }
```

Use `"auto"` or omit the field to restore Auto, then run `/reload`. Auto is the only apple-pi policy. A previous `"manual"` setting, an unknown value or an unreadable config starts Auto with a warning. Only an explicit `"pi"` turns off apple-pi checks. Pi shows a warning at startup when this is saved.

Auto works like auto mode in [Claude Code](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode) and [Codex](https://learn.chatgpt.com/docs/sandboxing/auto-review). It checks shell calls, Pi's `write` and `edit` tools, reads of files that can hold passwords or keys, and tools of connected services (MCP) that do not declare that they only read. It works in this order:

1. **Known local work runs at once.** This covers reads and searches, file changes inside the project or a temp folder, builds, tests, linters, reversible Git commands such as `git add` and `git fetch`, and requests to a server on this computer. Replacing an existing file, or moving it to a temp folder, is included only when nothing is lost: the file is the same as in the last commit, or the agent made it. apple-pi must be able to read every step of the command, including steps in `$( … )`, `bash -c`, `xargs`, `find -exec` and loops.
2. **A model checks everything else.** It answers ALLOW, or BLOCK with a reason, or ASK for a live or remote change. ALLOW is the normal answer. Checks run side by side.
3. **A block goes back to the agent, not to you.** The agent gets the reason and looks for a safer way. You see a short notice. If you want the action, say so in chat and name it, for example “yes, delete old-reports”.

**When Auto asks you:**

- The model blocks 3 actions in a row, or 20 in the session. An approved check or a message from you ends a row. The question closes after two minutes, and the action stays blocked, so an agent that works alone can go on.
- The action changes something live or remote: anything outside this computer that other people, users or services see. Examples are `git push`, creating or merging a pull request, deploys, publishing a package, cloud and database changes, messages to other people, commands that change another computer through `ssh` or `hc exec --on`, and connected-service tools with a name such as `merge` or `send`. It asks also when you asked for the action in chat, and the question waits for you. Fixed rules (`REMOTE_CHANGES` in `extensions/apple-pi.ts`) find the common commands. The model looks for the others, such as a deploy inside a script. Reading, downloading, dry runs, servers on this computer and the text of commit messages do not ask.
- The command deletes a whole system folder, your home folder, or the project folder or a folder above it.
- The action changes `~/.pi/agent/apple-pi.json`, which holds the settings of the guard.

**What the model blocks:** loss of work that existed before (such as `git reset --hard`, a force push, or a delete you did not ask for), code that is downloaded and run at once, private data or credentials sent or printed, weaker security, control of processes the agent did not start, and anything you said not to do. Installs that the task needs are normally allowed. The full rules are in `REVIEW_PROMPT` in `extensions/apple-pi.ts`.

**If there is no answer,** the action does not run. apple-pi retries for up to 45 seconds, for example after a rate limit. A missing answer does not count as a block. A run without a UI blocks what only you can approve.

**Privacy and cost:** each review attempt sends a request without tools to a model of the provider you selected. When you chat with GLM-5.4, GLM-5.3-Flash checks. When you chat with GPT-6.3 Astra on Codex, GPT-6.1 Terra checks. With any other chat model, or when Pi does not have the cheaper one, your chat model checks. It also steps in after two tries without a clear answer, and it always writes the explanations for you. Large actions can cost more and take longer. The model gets the full action, your messages, and the agent's earlier shell commands and file changes in this session, including any secrets in them. It does not get tool output or the agent's own text, so these cannot talk it into a yes. To save cost, each check starts with the parts that stay the same, so the provider can reuse them at its lower cached price. Checks use your provider quota, and the main chat totals leave them out.

**Limits:** Auto is not a sandbox. A model can make mistakes, and a known command such as a test can run any code in the project. Reading files is free, also outside the project, unless the name shows that the file holds passwords or keys. Pi's own `write` and `edit` tools can change uncommitted files in the project without a check. For hard limits, run Pi in a sandbox or container; see Pi's `docs/security.md`.

**Integration:** an in-process host can import `planShellPermission(command, shell, cwd)` from `extensions/apple-pi.ts`. The `decision` is `allow`, `review` (a model must check it) or `ask` (only a person can approve it), with a `reason` for the last two.

### Throwaway files

An `rm` or `unlink` in the `bash` tool runs without a check when every file or folder that it names is throwaway. PowerShell commands always go to the model.

- inside `/tmp`, the system temp folder, `$TMPDIR`, `~/Library/Caches`, `~/.cache`, or `$XDG_CACHE_HOME`. Deleting a root folder or using a broad pattern such as `/tmp/*`, `/tmp/.*` or `/tmp/[a-z]*` is not covered. A more specific pattern such as `/tmp/dbg*.mjs` normally is. The guard ignores relative temp and cache settings, your home folder and its ancestors.
- inside a folder that Git ignores and whose name is `scratch`, `tmp`, `temp` or `cache`, or ends in one of those words after a separator, such as `verify-scratch` or `.cache`. An ignored file called `notes-cache` does not qualify. Neither does an ignored file inside a tracked `tmp/` folder on the strength of the folder name alone.
- in a project folder that Git ignores and that you list for that project in `~/.pi/agent/apple-pi.json`, for folders without such a name, such as a folder of screenshots. The file does not exist until you make it, or until you choose **Yes, and don't ask again** in the question. Each key is a project's top folder (absolute or starting with `~/`), and the folders are relative to it. It lives in Pi's agent folder, outside every project, so a project you clone cannot mark files such as `.env` throwaway:

  ```json
  { "throwaway": { "~/Documents/Git/msq-void": ["verify-evidence"] } }
  ```

- a new file that Pi's `write` tool successfully created in this session. The guard checks the file's identity, size and timestamps. Pi can keep editing its own file with `write` or `edit`. An outside edit or replacement ends this exception. A pending, failed or cancelled write grants no permission.

Git can also ignore work you cannot recover, such as notes, exports and `.env`. The guard checks for tracked files before it allows cleanup, even in temporary projects.

It recognizes quoted paths such as `"$TMPDIR/report.txt"` and the exact quoted result of an initial `mktemp` assignment. It does not cover other variables, uncertain working directories, or paths that might escape through a symlink. The rest of the command is checked separately: `rm /tmp/x && npm install` goes to the model for the install.

### Answering a permission question

For every question, the current model explains in two or three short sentences what the action will do, what changes online or on another computer, who can see it, and what you could lose. The question also shows the full command. Terminal control characters appear as visible escapes.

- **Yes** allows this command once.
- **No** stops it, and later checks know that you refused it. Closing a question or submitting an empty reply also stops the command.
- **Type a reply** stops the command and sends your instructions to the agent.
- **Yes, and don't ask again for verify-evidence/** allows the command and saves the named folders in `~/.pi/agent/apple-pi.json`. This choice appears only when all the risky steps are `rm` or `unlink` in ignored project folders with no tracked files. An ignored file alone, such as `.env`, does not qualify. An unreadable config disables the choice.

Questions open one at a time. Cancelling a queued call blocks it without opening a question. Closing the session cancels open checks and questions and blocks all waiting commands. The guard sends a `herdr:blocked` event while a question is pending. The live Herdr display remains unverified.

The explanation has a 15-second limit. If it fails, or the command is over 16,000 characters, the question shows the guard's own reason and says that no summary is available.

## Usage and checks

The footer fetches usage at session start. It refreshes when you send a message, after each turn, when the agent settles and when the model changes, at most once a minute per provider. The countdown updates whenever the footer renders. Session totals include separate usage records from Pi, such as cache warming and subagent work.

`/usage` forces a refresh and tells you whether the data is current, stale or unavailable. The ten-second timeout covers credential lookup and the request. If the provider fails or returns unusable data, the footer labels the last good numbers as stale. A missing login or an explicit empty result clears the old numbers. Closing Pi cancels the refresh and clears the session cache.

The footer's `~120 tok/s` is an estimate of how fast content arrives, not the provider's billed token rate. It counts received answer text, thinking text (including summaries), and tool-call arguments at roughly four characters per token. Hidden reasoning is not counted. This estimate varies by language and content. Timing runs from the first nonempty piece of text to the end of the reply, including pauses but excluding the initial wait. The value uses total estimated tokens divided by total time across the last 10 qualifying replies; failed, cancelled, and very short replies are excluded.

Run the tests from the repository root, across time zones:

```bash
pnpm test
TZ=Asia/Singapore pnpm test
TZ=America/New_York pnpm test
TZ=UTC pnpm test
```

The tests use the jiti compiler and TUI helpers from a global `@earendil-works/pi-coding-agent`. They find Pi through `pnpm root -g` or `npm root -g`. Set `PI_PACKAGE_DIR` to use a different installation. Credentials and HTTP responses are mocked.

- Footer checks cover reset formatting, terminal widths, token and cost totals, output speed, provider parsing, credential isolation, timeouts and stale results.
- UI checks use Pi's extension loader, tool renderer, fullscreen layout and clipboard action. They cover previous-message navigation, reflow, Herdr routing, UTF-8 limits, write errors and callback restoration on reload.
- Permission checks use temporary Git projects and Pi's selector. They cover tracked files, successful and failed writes, outside edits, config protection, queued decisions, cancellation and Herdr status.
- Auto-resume tests use a fake clock to check retry hints, reset times, backoff, sleep and wake, queued messages and images, approval dialogs and shutdown during a refresh.

They do not cover live provider endpoints, live auto-resume behavior, or mouse and copy behavior in a terminal. Fullscreen navigation and copy rely on internal Pi layout fields and may break after a Pi update. Check these by hand:

1. For Codex and Z.ai, select the model and run `/usage`. Compare the percentage left and reset time with the provider's usage page. For OpenAI subscription models, verify the Codex CLI uses the same ChatGPT account and that the footer says `codex CLI`; these are not app-specific limits.
2. In fullscreen mode, select a paragraph that wraps across several lines and paste it into another app. Repeat from a remote Herdr chat and paste into a local app. Done when the local clipboard has the selected text, the paragraph has no extra line breaks, and intentional paragraph breaks remain.
3. Scroll past an earlier user message and click **previous message**. Done when it returns you to that message.
4. When a real subscription limit occurs, check the auto-resume time, submit another message, and verify it is shown as queued without another provider request. Done when Pi continues once after the deadline with that message in context. Separately close/reload a waiting session and confirm no old continuation fires.

Raw provider responses and clipboard contents stay out of Git. A provider with no login is untested, not a failed check.

## Remove

From the cloned `apple-pi` folder (elsewhere, pass the registered clone path):

```bash
pi remove .
```

This removes the package registration and keeps your Git repository. Then run `/reload` in Pi.
