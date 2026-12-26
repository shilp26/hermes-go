# Changelog

All notable changes to **Hermes Go** are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.3.5] — 2026-12-26

New build on Google Play — update through the Play Store.

### Added

#### 💬 Quoted replies and suggested messages
- **Reply to one message** — tap the reply arrow under a message to quote it in your next one; the sent message shows the quote, and a tap jumps back to the original.
- **Suggested next message** — after a reply ends, the empty message box can show a next message in grey; the small arrow puts it in the box and sends nothing, and typing hides it.

#### ⏰ Scheduled jobs you choose
- **Pick which jobs to keep** — when Hermes suggests scheduled jobs, untick the ones you don’t want and Allow saves only the rest.
- **Undo a job** — a job Hermes saved without asking has Undo, and one it only suggested says it is not saved yet.

#### 🎯 Goals and sign-ins
- **Edit a goal while it runs** — the pencil on the goal card changes the text without stopping the run.
- **An expired provider sign-in says so** — a notice above the message box offers Sign in and Refresh.

### Changed

#### 🛡️ Clearer approvals
- **See what you are allowing** — when your host sends it, the card says who it sends to, which account it uses, where it runs, whether it can be undone, and why it asked.
- **Always allow is spelled out** — it names the pattern that will stop asking and where to remove it, and it is offered only in the app, never on a notification or the lock screen.
- **Safer notifications** — Approve appears only when the notification shows the whole command; otherwise it opens the chat.

#### 🖥️ Group rooms, sessions, and models
- **Group rooms work on Hermes 1.0 and newer** — a new member can start, a message is sent once, and Stop reaches a member that is still waiting.
- **Sessions on Home match the Sessions page** — the card uses the same filter and sort, and says Filtered when one is on.
- **Up to 10 pictures and clips in one message** — more than that is stopped before sending and your message is kept.
- **Persistent reasoning effort** — models that offer it now show it, and chat and Home list only the levels the model supports.

#### 🧩 Skills, plugins, and backup
- **A revoked skill says why** — it shows the reason and cannot be turned on.
- **Plugins say what is really running** — an update that did not load says the old version is still active or to restart Hermes.
- **An unfinished restore says so** — trying again after a lost connection follows the restore already running instead of starting another.

### Fixed

#### ✋ Stop, edit, and retry
- **Stop works right after you send** — it stops the message you just sent and no longer hits a newer one.
- **Edits keep your words** — if an edit could not be sent, the new text stays with Retry, even after an app restart.

#### 📄 Files and SOUL.md
- **Newer text is not overwritten** — saving a file or a SOUL.md checks it first and asks if it changed since you opened it.
- **Files open safely** — a SOUL.md that did not load can’t be edited, a file in another text encoding opens read-only, and a very large file no longer freezes the phone.

## [2.3.4] — 2026-12-16

New build on Google Play — update through the Play Store.

### Added

#### 🎬 Audio and video clips in chat
- **Send a clip the model can hear or watch** — attach audio or video in a chat up to 50 MB, while group rooms stay at 25 MB; an older host saves the clip as a file and refuses anything over 25 MB, and an over-limit file is refused by name.
- **Sent clips show as file chips**, and the same file is never listed twice.

#### 🧰 Tool-server consent cards
- **A chat card asks before a tool server changes** — before a tool server is added, updated, turned on or off, or removed, the card shows the server, what it runs, and its tools.
- **Act on the card** — fill anything it needs, then Add, Update, Turn on, Turn off, Remove, or Allow, or tap Skip to leave it unchanged, with Open sign-in when the server needs a login; cards this version cannot show are skipped so the turn does not wait out the deadline.

#### 📖 Kanban reader and run detail
- **Read anything full screen** — open a description, latest summary, result, comment, linked task, or last failure full screen with Copy; very long text stays plain so the phone stays smooth, and the description box grows as you type up to about half the screen.
- **Run details and the worker log** — tap a run for its state, profile, start, end, duration, summary, error, details, and activity; a live run stays live, a reclaimed run is not marked failed for carrying an error note, and the worker log follows new lines and shows the last 80 KB of a long file.

### Changed

#### 💳 Free-trial stops, goals, and schedules
- **A free-trial stop says why** — sign in to keep chatting, the allowance is used up, the free tier is busy, the model needs sign-in, the free model cannot be reached, or it is having trouble; Sign in is the main button and Retry only appears when sending again can help.
- **A goal out of turns offers Continue** — Continue runs for that many more turns, and a goal waiting on you says so.
- **Not delivered** — a scheduled run that finished but was not delivered now says so on the job and on a bot’s routines, and newer hosts still show a status instead of a blank row.

#### 🧩 Plugins, profiles, and the host
- **A plugin install lists what it asks for** — the review shows what the plugin requests and the install grants only that; a command-line login installed but not signed in says so.
- **Profiles and keys** — a profile delete that did not finish stays on the profiles page with the host’s message, quick commands run in the profile you are viewing, and the model list refreshes after a key or sign-in change.
- **Host edge cases** — a host updated by its launcher says the install is managed, a short notice leaves after the time the host names, a full disk is recognised from the host, and a capsule retries when the host’s storage is busy.

## [2.3.3] — 2026-12-05

New build on Google Play — update through the Play Store.

### Changed

#### ✉️ Quieter sends
- **A failed message waits for you** — it is never sent again on its own; a send that never left the phone is retried for 10 minutes, then stays until you tap Retry, and when the gateway may already have it the note says to check the chat first.
- **A chat open somewhere else says so** — if the same chat is already open in Hermes Desktop, another Hermes Go session, or the Hermes terminal, the message names where it is open and is not sent.
- **Clear failures** — a stored chat the host can only show says the message was not sent and to start a new chat, and a full session limit, a storage problem, or a failed reservation each say what happened.

#### 🖥️ A host on Hermes 1.0
- **The app tells you what still works** — on a host running chats through the new gateway it says this version cannot fully use it yet, names the setting to change, and says when that gateway is down and it is retrying.
- **SSH and updates adapt** — the SSH form asks for the address instead of looking the server up on that host, and a host update now waits for chats that are still running, shows how many and how long it may wait, and offers Cancel update.
- **Server and catalog limits** — a server added by a plugin can be turned on or off and signed in from the app while Edit and remove stay in Plugins, the reviewed-server catalog appears only on hosts that still ship one, and sign-in says when it cannot list tools instead of showing zero.

#### 📋 Sessions, usage, and tasks
- **A tidier session list** — capsule helper chats stay hidden even when the host relabels them, scheduled chats can be hidden with a count and a Show button, and context usage still loads when the live and stored chat ids match.
- **Command Code usage** — five-hour and weekly limits, cycle credits left, top-up and free credits, while pay-as-you-go says there is no plan to meter; a personal account works without an organization.
- **Money and timing** — a turn that fails for credits offers Manage billing on the error card, a scheduled task shows when it wakes next, and a job that cannot start because the gateway is down says to try again in a moment.
- **Backup notices** — backup and import stay off when the host manages its config remotely, and the screen says so, while a tool card can say the command ran on your computer.

## [2.3.2] — 2026-11-27

New build on Google Play — update through the Play Store.

### Added

#### 🛡️ Sandbox folder and website prompts
- **Allow a folder or website** — when a sandbox asks before Hermes reaches a folder or a website, the card shows the path (read-only or read and write) or the site, with Deny or Allow and any warning on the card.
- **Always allow across chats** — Always allow this folder, or this website, applies in every chat until the sandbox is turned off, and can be removed later on the computer; unknown or empty asks are refused.

### Changed

#### 💬 Scoped drafts, plugin cards, and What changed
- **Staged attachments stay with their chat** — photos and files staged in the composer no longer carry over when you open another chat, and editing a message uses that message’s attachments while Cancel or Send restores what you had staged.
- **Plugin cards and session titles** — a plugin can post a card in the chat and show its text without its internal line becoming the chat’s name in the session list.
- **What changed and background counts** — What changed starts from the first file change in the folder (including other chats, your edits, scheduled jobs, and snapshotted destructive terminal commands), and Hide lasts until a new file name appears; the background-agent card counts only agents in this chat, while Session details call the server-wide count background runs on this server.
- **Composer status and slash commands** — while the server is compressing another chat, the composer says it is waiting; retired slash commands leave the `/` list, and `/goal`, `/loop`, and `/heartbeat` show clearer descriptions.

### Fixed

#### 🔔 Notifications and background connection
- **Restores notifications and background keep-alive** — turns off the code optimization that broke notifications and the background connection on the 2.3.1 store build.
- **Broken-build warning strip** — a phone still on the affected 2.3.1 store build shows an Update strip on Home and in Notifications settings with Open Play Store until updated.

## [2.3.1] — 2026-11-23

New build on Google Play — update through the Play Store.

### Added

#### 🖥️ SSH terminals — a real terminal, straight to your server
- **Sign in once and keep working** — with no server saved, Terminal fills in Your Hermes server from the address this phone already uses; it shows the address, user, whether SSH answered, the server key, and whether tmux is there. New connects the only usable server, or asks which one when there are several. Add, edit, or remove a server, and an empty address, port, or user is refused.
- **Password now, key next** — a password can be left blank and asked at connect time, and Remember password keeps it on this phone only. After the first password login on Linux or macOS, Use a key makes a key here, adds it with the login you just used, checks it signs in, then deletes the password — and if setup fails, nothing changes. A key can also be pasted or imported (files over 64 KB are refused), with a passphrase asked when the key has one.
- **Shell, tmux, or herdr** — on Windows you always get a normal shell; anywhere else you pick Shell, tmux (recommended, keeps running if the connection drops), or herdr for coding agents. A missing tool shows the install command with Copy and Check again, and the app never runs it. Join lists up to five tmux sessions not already open here, and joining does not kick anyone else off.
- **Keeps going when the network does not** — a dropped link retries after 1, 2, 4, 8, then 15 seconds without asking for a password or a new key, and opening the app or the network returning tries again. Disconnect and keep running leaves tmux or herdr alive; End on the server stops it for every device.
- **Terminals on the phone** — up to 12 at once, and after a restart only tmux and herdr return under Still on the server as Rejoin. Tabs show a green dot while output moves, rename stays on this phone up to 40 characters, and one text size (8 to 28, starting at 13) applies to every terminal.
- **The key dock** — one swipeable pill with Esc, Ctrl, Tab, arrows, and paste, then the control keys, Home through Del, symbols, and F1–F12. Ctrl and Alt latch once, then lock, then off. The last line can offer yes/no, y/n, numbered choices, or Enter, each with Ctrl-C, and a flood can say some output was skipped.
- **Terminal in this folder** — the chat workspace menu has Terminal; its count shows how many are live in that folder (9+ past nine), reopening one that is already there and returning to the chat. While any terminal is connecting or open, the dashboard and the Android notification show how many are open and running, named by folder, never by shell title. Opening a terminal no longer signs you out of Hermes.
- **Without SSH, nothing breaks** — Live shell still appears when the server accepts a host terminal; otherwise Quick commands run one at a time, up to 30 seconds, with risky commands blocked. A 32-bit phone says SSH needs a 64-bit phone, and a build without the SSH library says to update the app.

#### ↩️ Undo that respects what you changed
- **Restoring keeps your work** — a checkpoint restore puts back the files Hermes wrote with its file tools and rewinds the chat, while files changed by a terminal command or by you are kept; if any were kept, the next step is Undo these too or Keep them.
- **Undo one file** — What changed can undo a single file back to before this chat first changed it, without rewinding the chat; a file that was not in that snapshot cannot be restored, and undoing it asks to delete it with a warning that the delete is permanent.
- **Discard stays honest** — Discard in the diff still goes back to the last commit, and now says to use Undo in What changed for that.

### Changed

#### 📋 Tasks, models, and keys
- **A task marked done keeps its result** — marking done from Ready, Running, or Blocked asks for a completion note and saves it as the result; the button stays off until the note has text, and a task that is not Ready, Running, Blocked, or in Review cannot be marked done.
- **A smarter model list** — opening it refreshes once the saved copy is older than 10 seconds and asks the server to refresh its own cache; a failed or offline refresh keeps the list you have and shows no error. A new chat or branch sends the model id the way that provider lists it, so a name like openrouter/auto is not split into the wrong model.
- **A model change made mid-reply is kept** — changing the model while a reply is streaming stays pending until the turn ends, and a cost warning you already accepted is not asked again. After a main-model switch, helper tasks still pinned to another provider are listed and can be reset to auto.
- **Keys say what happened** — a provider with no live key check says the key is saved as entered, a check the phone could not reach still saves the key and says it was not verified, and a rejected key is not saved. Saving or deleting a custom endpoint refreshes the provider and model lists.

### Fixed

#### 📱 Phone, widgets, and the store build
- **Huge output no longer freezes the phone** — long tool output, file source, and logs are drawn in pieces, a collapsed block shows about the first 14 lines, and JSON colouring stops above 20,000 characters so selection stays responsive.
- **A pipe table without its divider now renders as a table**, and fenced code is left alone.
- **Selecting sessions updates on that tap**, including unread, folder, and search snippet.
- **The Now widget stopped waking the app** — it no longer wakes a closed app every 30 minutes, while the app still redraws it when something changes and when you leave it.
- **A backup zip is written in pieces** and then shared, and a failed download is deleted instead of being shared.
- **More devices can install it** — the store listing no longer requires a portrait screen or Wi-Fi, and the release build turns on code optimization.

## [2.3.0] — 2026-11-20

New build on Google Play — update through the Play Store.

### Added

#### ✨ Hybrid replies and What changed
- **Structured hybrid replies** — turn Hybrid replies on for one chat from the + menu, or from Hermes Go features for new chats only or every chat on this server; a two-dot mark on the chat title and session rows shows Hybrid is on.
- **Charts, plans, steps, picks, and sources** — tap Show as text to swap one reply back to plain words for that view only; suggested follow-ups and Ask on a bar, slice, or row fill the message box without sending; a choice stays marked after you send its exact title; preview every piece from Hermes Go features.
- **What changed chip** — with file checkpoints on, see files this chat created, removed, or changed; open a file, view exact changes, or jump to Checkpoints to undo; hide until the next change or turn the chip off while checkpoints stay on.

#### 🎙️ Voice interruption and phone dictation
- **Talk over Hermes or tap Interrupt** — voice chat speaks while the reply is still being written, and you can cut in at any time; Talk over Hermes to interrupt offers Natural, Fast, Private, and Off presets.
- **Voice check and voice preview** — test whether speaking works, play a sample, and preview a voice before choosing it.
- **Dictate with this phone (Android)** — turn speech into text as you speak when the host has no speech set up; off by default, with a Phone or Host switcher card above the box.

#### 📱 Big screens and Android home-screen widgets
- **Tablet and foldable layouts** — tablets and open foldables rotate while phones stay portrait; Activity, Files, Diff, and Artifacts open in a resizable side panel (drag edge, double-tap to reset, drag past edge to close); keep the chats list beside the chat or turn on Focus, with big-screen layout controls in settings.
- **Android home-screen widgets** — Chats lists what needs you, what is working, and what is unread alongside your host, voice, and New chat (collapses to a single status line at one row tall); New chat starts a conversation in one tap; both follow your app theme.

#### 🧩 Home, sessions, projects, and models
- **Dashboard and Capsules views on Home** — switch between Dashboard and Capsules while the new-chat box stays on Dashboard; Pause auto-refresh stops scheduled checks for every capsule while Refresh now still runs.
- **Messaging project group and richer management** — Projects includes Messaging for chats from connected apps not in a project; rename, recolor, reorder, or delete a folder while keeping its chats; filter sessions by active/archived, empty, scheduled jobs, source, and live only; sort by last used or date started; long-press to star, rename, mark read/unread, move, archive, or delete.
- **Model picker and local models** — see price, free, sale, and rate-limit lines; drag the fallback chain to reorder backup models; auxiliary tasks include voice chat with Use main and Reset; download local models onto the Hermes host for new chats.

#### 🧠 Skill Hub, Plugin Catalog, MCP, and toolsets
- **Skill Hub store and skill lock** — featured picks, categories, catalog and community search, and a safety check before every Get; inspect instructions and files, toggle, or remove; lock a skill so the agent cannot modify it; most-used skills sort first with quick on/off/agent-made tiles.
- **Plugin Catalog and health** — dedicated catalog with categories, Official/Verified/Community/Installed tabs, screenshots, known issues, privacy, and what each plugin adds; edit plugin options and keys (stored in Keys); see broken or waiting plugins under Needs attention; update all at once or let the gateway update; Git/repo installs verify the source and ask first.
- **MCP and toolset pages** — switch MCP servers and toolsets on at once; test connections, view tools, sign in via browser, add HTTP (no auth, bearer, browser sign-in) or stdio servers, browse the categorized MCP catalog, and spot missing keys under Needs attention / Needs setup.

#### 📋 Kanban, Connect, Setup, and Ops
- **Kanban tiles and task page** — overview tiles, filter by Running, Needs you, Ready, or Done, workers, board settings, and a full task page with one-tap next step, comments, runs, and Move to…
- **Channels, Telegram bot maker, webhooks, and pairing** — On/Off/Need you tiles, live key validation, setup wizard, and pending gateway restart; create a Telegram bot from the phone via deep link or QR and choose who can use it; webhook detail page (one-time secret on create); approve, revoke, or clear pairing requests.
- **Keys & logins, live config editor, Vault, Profiles, Ops, and Diagnostics** — unified Keys & logins page with provider key verification; edit host settings by category with instant save, Changed by you, Reset to default + Undo, proxy status, and Edit config.yaml; credential vault filters and detail pages; profile search and pinning; Ops gateway merge, skill curator, checkpoint prune, and shell hooks; prompt size, config migrate, and update hub skills in Diagnostics.

### Changed

#### 💬 Composer, servers, onboarding, and prompts
- **Floating + menu and message recovery** — Photos, Files, Camera, Hybrid replies, Capsule, paste, and snippets in one sheet on Chat and Home; editing a sent message restores its images and files; Undo returns your message to the box; floating host notices auto-close or stay until dismissed for billing/errors; expired permission requests are called out in chat.
- **Server test, switching, and fresh-install language** — active server page tests server, sign-in, gateway, and WebSocket and shows host version, profile, address, rename, and disconnect; switching servers confirms first; rename or remove saved servers from row menu or long-press; pick your language in its own name on first install; searchable Hermes Go features; floating confirm/warning cards with spinner while work runs.

## [2.2.4] — 2026-11-04

New build on Google Play — update through the Play Store.

### Added

#### 🧩 Capsules — stay fresh on their own
- **Four-step builder** — Understand, Shape, Sources, Preview, with a progress bar at the top.
- **Host fetchers check on a schedule** with no tokens per check; if the host cannot run one, the capsule checks itself. Hermes asks before installing a fetcher, shows the full script, and puts the old script back if a fix fails.
- **Check timing and alerts** — auto refresh from every 30 minutes to daily, with a time, extra windows, quiet hours, and your own alerts, all in-app. During quiet hours alerts wait and show as "While you were away".
- **Upgrade older capsules** so they can stay fresh; **ask a capsule** a question without starting a chat; **insight lines and trend chips** when a check finds a change; **forget its memory** after a confirm; **checks slow down** when nothing changes; **view the skill** before teaching an agent; capsule **fetchers get their own Cron group**.

#### 📁 Projects
- **Create, edit, archive, and delete projects** — icon, color, and host folders you browse to. Set or clear Active, scan for git repos, save an auto-discovered repo, and move a chat into a project. Deleting a project keeps the chats.
- **The open chat shows a project pill**, and a new chat in that project keeps the folder. Long-press a session to **export the full transcript as JSON** or move it; search **jumps to the matching message**; prune also removes leftover helper sessions.

#### 🖥️ Terminal and vault
- **Host terminal under System** — a live shell that reconnects after a drop, pauses in the background, and adds Esc, Tab, Ctrl, Alt, and arrows. Open another shell, pick a folder, change text size, copy a selection. Without a live shell each command runs once, must finish in 30 seconds, and risky or interactive commands are blocked.
- **Credential vault on the server** — save logins, cards, and addresses the agent can fill in. Turn on 1Password or Bitwarden, then unlock with its master password. Passwords stay on the server, never on this phone.

#### 🔔 Notifications
- **All updates, or approvals only.** Finished turns, bot chats, and the live status bar can each be turned off — turning live status off also drops background protection. Per-channel sound and badges live in Android settings.

#### 🤖 Subagents and models
- **See helper agents working** under Work, and pause new ones with one switch; running ones keep going. **Message a running helper** — it reads it after the current step. Finished runs show collapsible result cards, and Mixture of Agents shows how many models answered.
- **Sub-agent routing** — one default model, named routes, or your profiles. **Model details** show context window, price per 1M tokens, and capabilities. A **plugin update that wants more access — or that a security scan flags — asks first**.
- **Archived team plans** — finished teams stay in an archive, newest first, with Restore; the newest 20 are kept.

### Changed

#### 🔗 Team Gateway and accounts
- **Link an account to Team Gateway** — Telegram, Discord, Slack, or WhatsApp run through the shared bot, so no bot token is needed: tap Link, send the code, and wait for Account linked. Unlink or add another any time.
- **Switch server from Home** — with more than one saved server a Servers card lists them; one needing sign-in shows Reconnect.

#### 🎨 New mark and composer
- **The app wears the new mark** — launcher, splash, and status-bar notification; the Android icon background is black.
- **The composer keeps what you type after Send** — the next keystroke, paste, or repeated character is preserved; CJK confirm keeps the draft; adding a line no longer jumps the text.

#### 💬 Chat hardening
- **Editing or regenerating an older message asks first** before later messages are removed; a shield marks tool output Hermes judged unsafe; failed tools stay failed in history; `/review` runs and shows its result.
- **A turn already running blocks Send** until it ends; an unconfirmed send asks you to check the chat before resending.
- **A capsule checked on one phone keeps its place** when another phone only reads it; a reply with extra text or cut-off JSON can still become a card.

### Fixed

#### 🐛 Stability
- **No more crash returning to the app while the keyboard closes**; no crash when a turn ends before the live notification starts.
- **Events from another chat no longer rename the open chat**; a stale task-list snapshot no longer overwrites a newer one; starring from the share sheet reports errors cleanly.

## [2.2.3] — 2026-10-18

New build on Google Play — update through the Play Store.

### Added

#### 🌐 Languages
- **11 languages in Settings** — match the phone, or English, Simplified and Traditional Chinese, Russian, Spanish, French, German, Japanese, Korean, or Portuguese; chat messages stay as written.

#### 🔑 Organization login
- **Sign in with OIDC** on an HTTPS gateway; when the host also has a password, use Sign in with OIDC.
- **Sign-in methods guide** — what password, organization, and Cloud each cover, right on the connect screen.

### Changed

#### 💬 Sessions & context
- **Renamed or deleted elsewhere?** Refresh and retry instead of a silent miss.
- **Long chats open on the latest page** — no walking older history on a spinner.
- **Context sheet shows cache hit and generation speed** for the open session.

#### 🔔 Updates
- **Hermes update names the stable release** when the host is on that channel.

## [2.2.2] — 2026-10-13

OTA update for installs from Google Play — the installed app self-updates.

### Added

#### 📎 Files — open where they belong
- **Open PDFs, Office files, and archives in another app** — tap Open to hand the file to an app that can show it.
- **SVG drawings preview inside Hermes** — scripts off, instead of a blank photo view.

#### 🧩 Capsules — watch the check happen
- **Live check steps in plain language** — while a capsule checks for updates, the last few steps appear as you read them; account-like numbers, shell commands, and code dumps stay off that line.

### Changed

#### ⏱️ Longer checks
- **Capsule checks can run up to 5 minutes** before timing out.

### Fixed

#### 📎 Files
- **Closing the file sheet is not an error** — a failed open says why and still shows the file card.

## [2.2.1] — 2026-10-05

New build on Google Play — update through the Play Store.

### Added

#### 🧩 Capsules — a chat that becomes a live card on Home
- **Create a Capsule** from the composer + menu, or pin an assistant reply, and preview it in Capsule Studio before saving — no new conversation starts.
- **Answer follow-ups or type a change** to revise the same capsule; Hermes asks before replacing one you already have.
- **Edit details by hand**, collapse, set an expiry, pin or reorder, open the source chat, update from chat, or modify with AI.
- **Recently expired** keeps expired capsules for 30 days, and backup and restore include them.
- **Scheduled checks** — set each capsule to Off, Daily, or Weekly, and edit what it tracks; checks run when you open Hermes and the capsule is out of date, using tools and tokens.
- **Check model** — pin a model or leave Auto; the capsule shows when it was last checked and which model ran.
- **A failed check says why** — not connected, timed out, needed your input, or nothing new to verify.
- **In-capsule edits** — tick checklist items and add to notes right inside the capsule; edits survive refreshes and backup.
- **Capsule examples** — the Capsules tab teaches with live examples of trips, budgets, and plans.

#### 🖥️ Bot screen
- **Watch a bot's Linux desktop from the chat header** — install if missing, take over or hand back, or shrink it to a floating view that only watches.

### Changed

#### 🗂️ Quieter lists
- **Home no longer lists scheduled runs**, including starred chats and folder members.
- **Sessions starts with Hide scheduled jobs on**; cron run history still lists those runs.

#### 💬 Chat & tooling
- **More host paths open as file chips** in replies, including code files and backtick-wrapped paths.
- **Auxiliary tasks: Use main** returns one task to the main model; Reset still clears every pin.
- **Kanban schedule actions** use the same kanban card as the other board tools.

#### 🔧 Small things
- **Number fields** — config numbers and speaking speed accept a comma or a dot and keep the separator as you type; speed must stay between 0.25 and 4.
- **Guided-setup profile** — stays out of bot lists and cannot be deleted when the host marks it with a role.

### Fixed

#### 🤖 Bots
- **Opening Bot routines no longer crashes** before a routine is selected.

## [2.2.0] — 2026-10-01

New build on Google Play — update through the Play Store.

### Added

#### 🔗 Share destinations
- **Send a share to Chats, Bots, or Groups** — pick the destination and the composer still waits for you to send; room shares take text and files.
- **Room attachments** — photos, camera shots, and files staged into every responding member's session, up to 6 per message, with a clear error when one is too large.

#### 🩺 Store health & profile conflicts
- **Corrupt-store banner on Sessions** — a clear notice when the local cache is damaged, and a bulk delete that cannot remove a still-running chat keeps it instead of hiding it.
- **Another install warning on Home** — shown while another Hermes installation is using this profile, until the conflict clears.

#### 🔔 Notifications
- **Finished chat, room, and team notifications clear when you open the app** — unanswered prompts stay, so nothing you still owe is lost.

#### 🧠 Memory & profile scope
- **Memory for the profile you are managing** — read and write it directly, and delete is blocked on profiles Hermes owns.
- **Routines and templates stay on the profile you picked**, and script-only runs show their result without opening a chat.

### Changed

#### 🧩 Plugins
- **Plugin updates ask first when they widen what a plugin can do**, and say when a restart or a memory-provider reset is required.

#### 💬 Chat
- **Model, reasoning, and YOLO changes retry when the live session is stale**, and the YOLO badge rolls back if the server never armed it.

#### ⚙️ Build
- **Version 2.2.0** with updated Expo packages, and a release build shrunk and obfuscated for Google Play.

### Fixed

#### 🤖 Build Team — the question flow cannot strand you
- **Answered permission questions no longer hold Create** — approval, MCP, and file-write grants are taps inside the app instead of a planner turn, so a failed send cannot strand setup.
- **Create appears as soon as nothing is open** — a plan that has questions and zero bots renders its question deck instead of the teaching empty state.
- **A skipped branch cannot pin the flow** — a question whose `depends_on` parent went unanswered no longer blocks readiness.
- **The six-question cap keeps required and answered questions** — an optional question can no longer evict one you still have to answer, and a permission question is never dropped by the cap.
- **Refused edits explain themselves** — the reducer's reason is shown instead of a generic failure, and the settled "Working on the plan…" line clears when a turn ends.
- **Roster safety** — a build refuses to start when the agent roster cannot be read, and file-writing toolsets stay stripped until an answer authorizes them.
- **Secret scanning hardened** — a second secret in the same SOUL can no longer slip past the scanner, secrets embedded in names are caught, and ordinary words like READ_ONLY are no longer false positives.

## [2.1.6] — 2026-09-21

OTA update for installs from Google Play — the installed app self-updates.

### Added

#### 📊 Provider quota
- **Remaining usage on your configured providers** — open Provider quota from Models or the chat model-picker chart icon; Codex and Claude windows also appear in the context sheet when a matching chat is live.
- **Provider quota cards toggle** — in Hermes Go features → Providers, on by default. Turning it off stops the fetches and clears provider keys from memory; syncs with backup.

#### 🧠 Brain — Skill Hub & Plugin Catalog
- **Skill Hub shelves** — filter the official catalog by Agents, Dev, Finance, Security, and other bundled categories; community indexes appear in search results only.
- **Search, preview, and install** — community and official skills, **Get after confirm**, **Update all** for hub-installed skills, and Remove.
- **Plugin Catalog** — filter by Desktop, Tools, Memory, Platforms, Web, Voice, Automation, Models, or General, and search by name, description, maintainer, tools, or env vars; install, update, and remove.
- **Discover jumps** — Skill Hub and Plugin Catalog open straight from Brain → Discover in the drawer.

#### 💬 Chat — session id & resilience
- **Copy session id** from the chat status sheet.
- **Stay connected when the gateway is degraded** — Health warns on a degraded gateway and a stale heartbeat instead of dropping you.
- **Capabilities re-advertised after reconnect**, so server prompts keep working.

### Changed

#### 🤖 Bots — API keys
- **New bots copy API keys from the main profile**; OAuth logins stay on the host.

### Fixed

#### 💬 Chat — edit races & hidden runs
- **An edit that races a live turn restores the transcript** and asks you to retry, instead of losing the turn.
- **CLI one-shot runs stay hidden** from conversation lists.

## [2.1.5] — 2026-09-16

OTA update for installs from Google Play — the installed app self-updates.

### Added

#### 📊 System — storage error banners
- **Disk-full and database-locked alerts**: clear, actionable banners instead of cryptic failures when the host runs out of space or the database locks.

### Changed

#### 💬 Chat — faster, sturdier prompts
- **Approval, clarify, sudo, secret, and vault prompts** now run on the v7 request protocol — and replay seamlessly when a session resumes, so they survive reconnects.
- **Sudo prompts show the exact command** asking for elevation, so you know what you're approving.
- **Model specs match live sessions**: context limits and capabilities line up with what the session actually uses, across GLM, DeepSeek, Qwen, and custom models.

### Fixed

#### 💬 Chat — no more stale prompts
- **Expired or interrupted prompts dismiss immediately** instead of lingering on screen.

## [2.1.4] — 2026-09-15

OTA update for installs from Google Play — the installed app self-updates.

### Added

#### 🔖 Saved prompts
- **Bookmark a message**: save any prompt straight from your own bubble — a filled tick means it's already saved.
- **Fire from the composer**: the `/` picker's Snippets section, the `+` attach menu, and Home insert a saved prompt with its skills, commands, and file chips — never auto-sends.
- **Manager in Settings**: search, view, edit, copy, delete, or add prompts — synced through backup.

#### 🏠 Dashboard — Needs Attention bell & feedback replies
- **Needs Attention bell**: cron, pairing, updates, and replies to your feedback in one place at the top.
- **Feedback updates**: when a request you sent gets a reply or a status change, it lands in Needs Attention.

### Changed

#### 🔌 System — profile scoping
- **Workspace projects and repo discovery** are strictly scoped to the active profile.

### Fixed

#### ✍️ Composer — smoother input
- **Multiline Enter** no longer interrupts a live turn when Enter-to-send is off.
- **Input height** expands smoothly while typing wrapped lines — up to four lines instead of collapsing.

#### 🐞 Feedback — screenshot uploads
- **Screenshot uploads** now use native file-system binary transfers — no more failures on device storage.

## [2.1.3] — 2026-09-14

OTA update for installs from Google Play — the installed app self-updates.

### Added

#### 🔔 Settings — notification preferences
- **Delivery modes**: choose "All updates" or "Approvals only" inside the app.
- **Per-category toggles** for turns, bot chats, and live status.
- **Alerts-off banner**: when system notifications are disabled, a banner explains it and opens the system settings.

#### ⏰ Work — delivery rails & run history
- **Deliver to rail** on cron jobs and bot routines — Local or any connected platform, with clear badges.
- **Run history jump**: tap any past execution to open its chat session.

#### 🧠 Brain — auxiliary reasoning effort
- **Reasoning effort per auxiliary task** (Auto, off, low, medium, high) in the Auxiliary Models modal.

#### 🔌 Connect — channel details
- **Webhook and callback URLs** shown directly on channel cards.

### Changed

#### 💬 Chat — system event cards
- **Colored verb badges and structured change summaries** for file and memory updates, with middle-truncated paths and one-tap copy.

#### 📊 Dashboard — token breakdown
- The token usage card now shows the full **in / out / cache breakdown**.

#### 🔌 Connect — live channel updates
- **Credential and toggle changes apply live** on shared gateways — no host restart.

#### ⚙️ Settings — consistent controls
- **Unified On/Off segmented styling** across safety, voice, and system settings.

#### 💬 Chat — deleted-profile handling
- Opening or messaging a session whose profile was deleted on the host now shows a clear notice.

### Fixed

#### 🔁 Chat — loop card collapse
- **Loop status cards collapse properly** — tap to fold, with the prompt preview inline in the header instead of a permanently expanded card.

## [2.1.2] — 2026-09-12

OTA update for installs from Google Play — the installed app self-updates.

### Added

#### 📊 Dashboard — metrics & health
- **Refresh on demand** — pull fresh performance and host metrics with animated feedback.
- **Health visuals** — memory progress bars, tuned CPU health thresholds, and session sparklines.

#### 🔌 Connect — Channels filtering
- **Filter chips and search** — pinpoint active, broken, or configured integrations fast.

### Changed

#### 🔌 Connect — integration setup
- **Telegram and WhatsApp setup** now open in dedicated configuration sheets.

### Fixed

#### 🔁 Chat — resume speed & reconnect stability
- **Faster session resume** — streamlined resume payloads stop long conversations timing out when you open them.
- **No double-sends** — messages aren't submitted twice when the connection drops while history is still loading.
- **Heartbeat grace periods** — the connection stays alive while your host works through sync tasks.
- **Server switches refresh once** — rapid host changes coalesce into a single refresh instead of background churn.
- **No roster poll floods** — background subagent status checks are deduplicated before they hit the server.

## [2.1.1] — 2026-09-11

OTA update for installs from Google Play — the installed app self-updates.

### Added

#### 🔁 Chat — session control & autonomous loops
- **Goal card**: a standing `/goal` shows above the composer — pause, resume, or clear it from the card.
- **Heartbeat card**: pause, resume, or clear a `/heartbeat` from its card.
- **Idle heartbeat (`/heartbeat`)**: re-prompt this chat on an interval while it is idle.

#### 🤝 Subagents — live roster
- **Subagent roster**: live status, model, and current tool for every child agent and parallel worker.
- **Inline execution cards**: subagent steps, live statuses, and returned output render inside the conversation thread.
- **Per-worker controls**: open a worker's live tail, or stop a running child from its row.

#### 🧰 Tool cards — modernized
- **Redesigned tool cards** with unified styling, expandable output containers, and one-tap copy.
- Refreshed cards for file reads/writes, terminal, web search, file search, and image generation with live preview states.

#### 🔐 Vault & sign-in
- **Vault prompts**: unlock the vault, save a site login, or enter a one-time code from chat — secrets stay on your host.
- **`/login`**: open the Nous account sheet straight from the composer.
- **Account state**: Health shows Free tier, Logged in, or Not logged in for the Nous portal.

#### 🧩 Brain — plugin catalog
- **Plugin catalog**: browse curated plugins with capability badges and install by catalog name.

#### 🏠 Dashboard — Needs Attention hub
- **Needs Attention sheet**: every active alert in one swipeable sheet with one-tap actions and swipe to dismiss.

### Changed

#### ✍️ Composer ergonomics
- The composer grows smoothly with multiline drafts instead of jumping.
- Large pasted text collapses into a compact pill you can expand when you need it.

## [2.1.0] — 2026-09-07

Now on Google Play.

### Added

#### 🤖 Bots — Build Team
- **Team Builder**: a visual canvas for assembling multi-agent teams — draggable bot nodes, edges, and auto-layout; open from Bots → Build Team.
- **Soul auto-composition**: draft each teammate's identity yourself or let the builder propose one.
- **Plan pipeline**: draft → verify → execute plans with human-in-the-loop question cards and locked user parameters.
- **Starter templates**: prebuilt team recipes to start from in one tap.
- **Team routines & schedules**: recurring multi-agent workflows owned by the team.
- **Live deployment monitor**: progress sheets and an activity feed while a team deploys; archive finished teams.

#### 🧠 Brain — Model specs & Cost Guard
- **Model specs**: context window, max output, modalities, provider, latency, and pricing visible in the model picker.
- **Capability badges**: vision, reasoning, and tool badges across every picker.
- **Cost Guard**: spending budgets, threshold banners, and per-turn/session token guards.
- **Cost confirm**: a confirmation dialog before sending to expensive models.
- **Embedded Hub Picker**: switch Models, Skills, Tools, and Plugins without leaving the page.

#### 💬 Chat — reasoning & prompts
- **Live Reasoning banner**: expandable banner during thinking with elapsed time, token metrics, and collapsible thought traces.
- **Side questions**: answer the agent's tool or subagent questions from chat as cards — without stalling the running turn; answers persist across sessions.
- **Prompt stack**: collapsible stack of pending prompts with status pills; clarify/approval/sudo/secret prompts are strictly scoped to their owning session.
- **Listing embeds**: tool results with lists or directory trees render as interactive sortable, filterable cards.
- **Full-screen composer**: long-form writing modal with formatting tools, token estimates, and attachment management.
- **Chat preferences**: composer layout, auto-scroll, and formatting options are remembered.

#### 🔔 Notifications — richer shade actions
- **Reply from the shade**: type a message into the running conversation straight from the notification.
- **Stop from the shade**: cancel the running turn with a notification action button.
- **Deep links**: one tap on a notification lands in the right session or group room.

### Changed

#### 🗺️ Feature Map — mosaic redesign
- Interactive mosaic grid with category tiles, inspect modals, real-time fuzzy search, deep-link jumps, and persistent layout.

#### ⏰ Cron — history & manual dispatch
- Status indicators, trigger history per job, and on-demand manual dispatch with confirmation.

#### 🧭 Navigation polish
- Double-tap back to exit with toast; keyboard-avoidance offset fixes; faster folder reassignment with inline New Chat.

#### 🔄 Reconnect resilience
- Replay-gap detection resyncs messages missed while offline; detached turns and 4009 states recover without losing your draft or scroll position.

### Removed

- **Legacy GitHub APK update checker** — updates now arrive over OTA only.

## [2.0.0] — 2026-08-30

Native APK release — download the new build from GitHub Releases.

### Added

#### 📡 Hermes Live — background execution & live notifications
- **Background keep-alive**: a native foreground service keeps the WebSocket, heartbeats, and in-flight turns running while your phone screen is off or the app is backgrounded.
- **Live notifications**: rich system notifications show turn progress, streamed tokens, and tool execution status in real time.
- **Act from the notification**: quick-reply and approve/deny directly from the notification shade — no third-party push servers, everything stays on-device and direct to your server.
- **Foreground service on remote-messaging class**: no Android 15 6-hour cap; CPU wake-lock keeps the heartbeat alive through screen-off.

#### 🤖 Bot Groups & collaborative rooms
- **Bot Groups**: create multi-agent teams with member rosters, @mention tags, and execution playbooks; memberships sync across devices via the host profile.
- **Shared room & turns**: round-based group chat with dynamic leader dispatch, passes, capped rounds, and midflight steering.
- **Consensus cards**: each round distills votes, rationale, and confidence into takeaways, findings, risks, and next steps.
- **Deliverable reader**: one-tap copy and Markdown export of generated reports, with code-block extraction.
- **Group routines**: schedule autonomous recurring multi-agent workflows run by the group lead.

#### 💬 Chat — approvals & activity
- **Approval runtime**: block on dangerous actions with approve/deny/sudo prompts, including "always allow" and batching.
- **Live activity rows**: agent progress, todos, subagents, and loops in a compact stack above the composer.

#### 🌐 Multi-server switching & host manager
- **Saved servers**: store multiple self-hosted and cloud instances, switch with one tap, and label them with nicknames.
- **Clean teardown**: switching overlay wipes per-host state so chats and caches never leak across servers.

#### 🗂️ Workspace checkpoints & git review
- **Checkpoints & rollback**: browse shadow snapshots taken before file edits, restore files, and rewind chat context.
- **Git review**: stage or discard changes with confirmations, then commit and push from the phone.

#### 🔄 Multi-page sync & offline resilience
- **Cursor-paginated session sync**: fast startup on large catalogs; remaining pages stream in the background.
- **Bot Groups sync**: group definitions and room state persist locally in SQLite and back up to the host profile.

### Changed

#### 🔍 Discovery & navigation
- Global Search and Feature Map now index Hermes Live, Bot Groups, Group Chat, Group Routines, Deliverable Reader, and Saved Servers.

## [1.0.17] — 2026-08-30

OTA update — the installed app self-updates.

### Added

#### 👥 Bots — Bot Groups & shared rooms
- **Bot Groups**: organize teammates into named teams by project or role; group memberships sync to your Hermes host.
- **Shared room & turns**: multi-agent discussion room where seated bots take turns in capped rounds with pass support, turn aborting, and token-cost budget caps.
- **Executive consensus cards**: automatically distill round discussions into key takeaways, core findings, risks & caveats, and next steps with one-tap copy/share.
- **Scoped exports**: export clean consensus deliverables or full verbatim transcripts with built-in code block inspection.
- **Room mentions & steering**: @everyone broadcast, individual bot tagging, midflight steering, and dynamic rounds extension.
- **Group pills in Details**: add or remove an agent's group memberships directly from its detail sheet.
- **Host profile backup**: group definitions and memberships are backed up to the host profile and cached locally in SQLite.

#### 📦 Settings & Dashboard — Direct APK update checker
- **Direct release check**: checks GitHub releases directly for new sideloaded APK builds with strict 24-hour automatic throttle and 5-minute manual cooldown.
- **Dashboard update banner**: displays available native APK updates with release notes and a direct download shortcut.
- **Settings check**: manual "Check for updates" in Settings to inspect release status anytime.

#### ⚙️ System — Checkpoints & rollback toggle
- **Setup toggle**: enable or disable workspace shadow snapshots directly from System Setup → App Features with live gateway environment synchronization.

### Changed

#### 💬 Bots & chat experience
- Multi-agent rounds enforce serial turn execution and prevent runaway loops through per-round and per-reply caps.
- Steer working teams midflight without losing message history or composer state.

### Fixed

#### 🔍 Discovery & navigation
- Global Search and Feature Map now index Bot groups, Shared room, Executive consensus, Deliverable export, APK update checker, and Checkpoints toggle.

---

## [1.0.16] — 2026-08-25

OTA update — the installed app self-updates.

### Added

#### 🔀 Settings — Multi-server switching
- **Saved servers**: save multiple Hermes gateway and cloud instances and switch between them with a single tap.
- **Live switching overlay** — “Switching to…” with clean memory teardown so chats, profile scopes, outbox flights, and caches never leak across servers.
- **Saved Servers card** in Settings: active host hero, status pills, 1-tap switch, custom rename, and add another server.
- **Remove & forget** saved servers with confirmation, wiping local SQLite caches and background watches.
- **Port-aware dedup** and safe cookie jar separation for multi-port localhost/LAN hosts.

#### 🔌 Connect — Server nicknames
- **Saved servers section** on the connect screen listing all configured instances and their sign-in validity.
- **1-tap switch** for valid saved sessions, or prefill password form for expired credentials.
- **Server Nickname field** on sign-in to label environments (e.g. “Home Lab”, “Work VM”).
- **Add another server** without disconnecting or disturbing the active host.

#### ⚡ Storage · Sync — Multi-page session sync
- **Cursor-paginated session sync**: first page renders instantly, remaining pages stream in the background.
- **Instance-scoped SQLite** and profile-generation gates prevent ghost session deletions or stale history across host switches.
- Concurrency limiter and in-flight tracking for background conversation prefetching.

#### 🛡️ Gateway — Connection resilience
- **Connection epoch tracking** invalidates stale websocket messages and inflight commands during server transitions.
- **Dynamic API client re-pointing** and abort handling when switching hosts or recovering from drops.
- Reset active bot assign watches and control queues on host disconnect.

### Fixed

#### 🔍 Discovery & navigation
- Global Search and Feature Map now index Switch server, Saved servers, Add server, and Remove server.

## [1.0.15] — 2026-08-24

OTA update — the installed app self-updates.

### Added

#### 🗂️ Chat — Workspace checkpoints
- **Checkpoints & rollback**: open from the chat folder menu to browse automatic shadow snapshots taken before agent file edits.
- **Checkpoint preview**: unified diffs and file-change statistics (+ insertions / − deletions) for every snapshot.
- **Restore & rewind**: bring files back and rewind the conversation to a snapshot, with safety checkpoint creation.
- **Point at a folder**: retarget checkpoints at any project folder from the active chat workspace.
- **Toggle in Setup**: enable or disable checkpoints in App Features with live gateway sync.

#### 🔧 Chat — Git review: stage, discard & commit
- **Interactive staging**: stage (+), unstage (−), or discard uncommitted modifications with confirmation.
- **Quick Stage All / Unstage All** on section headers.
- **Built-in Commit bar**: type a message, commit staged files, or commit and push upstream in one tap.

#### ⚖️ Settings — Legal & Privacy hub
- **Legal screen**: About, Architecture flow diagrams, Privacy Policy, Terms of Use, Licenses, and Contact.
- **License catalog**: 82+ open-source packages with versions, license types, full text previews, and one-tap copy.
- **Privacy integrity check**: compares the local policy against the public web mirror via SHA-256.

#### 🖥️ System — Host battery
- **Host battery badge**: percentage, charging state, and power category on System Health for laptop hosts.

### Changed

#### 💬 Chat, composer & model selection
- Fix model picker crash (scrollToIndex out of range) when expanding and collapsing provider categories.
- Provider-wait notices are now scoped per thread — thinking indicators never leak across concurrent sessions.
- Expand and edit collapsed paste snippets inline before sending.
- Quiet notice when the backend silently substitutes a model during fresh session creation.
- Chosen models stay on the dashboard composer across sends instead of falling back to default.

### Fixed

#### 🔍 Discovery & navigation
- Global Search and Feature Map now index Checkpoints & Rollback, Git Review actions, Legal & Privacy, and Host Battery.

## [1.0.14] — 2026-08-21

OTA update — the installed app self-updates.

### Added

#### 🧠 Brain — Custom endpoints
- **Custom endpoints sheet**: list, add, edit, and delete custom OpenAI-compatible API endpoints (Ollama, vLLM, LM Studio, and more).
- **Endpoint testing**: probe the URL for reachability and auto-discover available models for the picker.
- **Server-side API keys**: keys are stored server-side only — replace, keep, or clear; never shown back to the client.
- **Legacy support**: existing config.yaml endpoints appear as activatable rows (not deletable).
- Surface in Models, Global Search, and Feature Map.

#### 🤖 Blob Studio
- **Blobatar defaults**: new bots start with live Blobatar faces — blob, sun, cloud, nub, and more.
- **Blob Studio**: tune looks, body, face, color, pose, hue/tone, background, and traits with live preview.
- **Seed controls**: shuffle the seed, lock an identity, pin/unpin axes, and discard unsaved edits with confirm.
- **Alternate avatars**: keep classic geometric shapes, photo upload, and AI generate as slide options.
- **Bot Chat watermark**: faint blob face watermark in Bot Chat only; pulsing Working pill when a bot's task is live.

#### 💬 Composer — expand + paste collapse
- **Expanded composer**: long drafts open into a full-screen editor with model/effort, chips, / and @, dictate, and send/steer/stop.
- **Paste collapse**: large pastes, code fences, and stack traces auto-collapse into snippet attachments.
- **Snippet preview**: detect language for snippet names; tap a snippet to preview; paste from clipboard the same way.

### Changed

#### 🖥️ Dashboard & settings
- **Needs Attention**: swipe left to dismiss rows; revive after 48h or when the issue clears.
- **Hermes update alerts**: non-dismissable until the update is handled.
- **Thinking budget**: Unlimited is now the default step budget with 20/40/60/80 caps.
- **Background reconnect**: suppress the brief "Connecting…" flash when the socket recovers quickly.

### Fixed

#### 🛡️ Bot presence
- Blob face, Working pill, and work mood now correctly reflect a bot's live task status.
- Bot Chat watermark persists and clears as expected.

## [1.0.13] — 2026-08-20

OTA update — the installed app self-updates.

### Added

#### 🎨 Themes — 16 presets with live gallery
- **Theme gallery**: choose from 16 WCAG-minded presets with live preview cards in a 2-column grid.
- **Dark presets**: Obsidian Teal, Midnight OLED, Tokyo Night, Catppuccin Mocha, Nord Polar, Rosé Pine Moon, Cyber Synthwave, Obsidian Gold, Emerald Matrix.
- **Light presets**: Titanium Frost, Catppuccin Latte, Nord Snow, Rosé Pine Dawn, Kyoto Matcha, Paper & Ink, Solar Daylight.
- **System mode**: pick separate dark and light defaults; long-press the mode segment to open the gallery.
- **Reset** restores the default Obsidian Teal / Titanium Frost; choices persist with appearance prefs.

#### 🤖 Bot Details — chats, MCP, forever /new
- **MCP panel**: search and filter servers with On/Off toggles when the gateway is connected; clear offline note when not.
- **Chats section**: Forever Bot Chat pin, Draft, live pulse, unread dot, preview, relative time, and message count.
- **Delete scratch chats**: ··· menu on non-forever chats with confirm; Forever chat cannot be deleted.
- **Hidden Bot Chats**: list hidden Bot Chats via session.list include_hidden; profile-scoped delete via gateway or REST.
- **/new in Bot Chat**: typing /new or /reset in the forever Bot Chat rewrites to /compact with a notice pointing to New chat for throwaways.

#### 📋 Sessions and menus
- **Action sheet icons**: session long-press items now show Lucide icons for star, folder, read/unread, rename, archive, and delete.
- **Android/Web action sheet**: grabber, title/subtitle, Lucide icons, elevated surface, and theme tokens.

#### 🔌 Onboarding
- **Collapsible setup prompt**: expand to read the full prompt, then copy; replaces the plain text block.

### Changed

#### 🎨 Tokenized UI
- Expanded color tokens for surfaces, glass, scrims, chip colors, YOLO/reasoning, code/markdown, inputs, media placeholders, and shadows.
- Chat, composer, dashboard, sessions filters, banners, tool cards, code blocks, model/effort pickers, and status chrome all use theme colors instead of hardcoded hex.
- Soft assign/pending/danger tints and send-button shadows follow the active palette.

#### 💬 @-assign polish
- Voice dictation and Home sends use the same desktop-style handoff wire and card watch as typed @mentions.
- Pending/failed rows use theme soft fills; failure text can wrap to three lines.
- Removed the old Home-only assign shortcut that skipped the current-agent turn.

### Fixed

#### 🛡️ Bot Chat reliability
- The forever Bot Chat stays primary in Details; other chats collapse under "Other chats (N)".
- Skills and tools toggles can now disable while a change is in flight.
- Credentials note appears when relevant; leave-and-open flows for New chat, routines, and memory work as expected.

## [1.0.12] — 2026-08-19

OTA update — the installed app self-updates.

### Added

#### 🤖 Bots Mode — roster and identity
- **Hide from roster**: take an agent off the visible roster without disabling its mentions or routines.
- **Hidden agents**: reveal hidden teammates from a dedicated row, with an unread indicator when one has new activity.
- **Bot avatars**: choose a face, upload a photo, or generate an image from Bot Details or New Agent.
- **Bot-scoped Star Map**: open the selected teammate’s learning graph directly from its Details sheet.

#### 💬 Chat — handoff, activity, and voice
- **Desktop-style @ handoff**: assignments go through the current agent while the specialist keeps its own Bot Chat; the reply returns to the original conversation.
- **Assignment and request cards**: cleaner Asking, Waiting, and Replied cards, expandable requests, copy support, and a direct path to the specialist chat.
- **Batch clarification**: answer several questions in one card with multi-select, Other, Confirm, and Skip.
- **Technical activity view**: switch the Activity sheet to raw JSON when the underlying tool payload matters.
- **Home voice controls**: dictate into the Home composer or start a hands-free voice chat from Home.

### Changed

#### 🎨 Bots Mode UX/UI
- Roster rows prefer the pinned Bot Chat for preview, unread state, sorting, and last-active details; hidden rows are visibly dimmed when revealed.
- Bot faces now prefer real photos and animated geometric faces over unusable desktop snapshot images, with a safe fallback when an avatar cannot load.
- Assignment cards use a consistent compact chrome, quote the request, collapse long specialist replies, and keep the thread anchored while cards expand.

#### 🧭 Chat and navigation
- HTML `<details>` / `<summary>` sections in agent replies are now collapsible like the desktop client while tags inside code fences stay untouched.
- Activity cards preserve real per-tool elapsed time, including after background recovery and history rehydration.
- Session and Bots gesture hints are dismissible and remembered per host.
- The default management profile can have a display nickname without changing its identity.
- Cron surfaces distinguish a scheduled fire that never reached the gateway from a job that ran and failed.

### Fixed

#### 🛡️ Handoff and connection reliability
- Temporary polling misses during an assignment no longer appear as a failed handoff; the card remains in Asking or Waiting until the specialist answers.
- Handoff receipts and returned replies stay attached to the correct conversation across thread switches, restarts, and Bot Chat isolation.
- Reconnecting after a stale live connection resumes the durable conversation instead of replaying attachments or sending through a dead session.
- Batch clarification prompts restore correctly after reconnect, with previously selected answers still available to edit.

## [1.0.11] — 2026-08-18

OTA update — the installed app self-updates.

### Added

#### 🤖 Bots Mode — Agents
- **Bots hub**: a new drawer destination for named AI teammates, with **Agents** and **Routines** segments, expanding search, pull-to-refresh, and clear offline or host-version states.
- **Build an AI teammate**: create from scratch or clone another profile with a name, handle, title, description, model, reasoning effort, Fast mode, skills, toolsets, optional SOUL, and key-sharing controls.
- **Bot identity**: live geometric faces with idle and working moods, stable handles, optional JPEG/PNG/WebP avatars, and roster indicators for Default, In Chat, and unread work.
- **Bot details**: edit the teammate’s title, description, model, skills, tools, and SOUL; see its chats, memory and skill counts, Star Map, and routines from one sheet.
- **Forever Bot Chat**: one canonical conversation per teammate stays out of Home and Sessions recents, while scratch chats remain separate and easy to start.

#### 💬 Chat — assign work from any session
- **Assign with @**: type `@` in any existing chat or Home composer to choose a teammate without leaving the conversation. The agent works in its own Bot Chat and its reply comes back here.
- **Multi-agent assignments**: select several teammates, remove them as chips, and send one request to the group; self-mentions are excluded.
- **Live assignment receipts**: see Asking, Waiting, Couldn't reach, or Replied for each teammate, open their Bot Chat, and read the returned markdown reply in place.
- **Bot-side request cards**: assigned agents see who asked, what was requested, and can expand or copy the request without exposing protocol details.

#### ⏱️ Bots Mode — Routines
- **Agent routines**: schedule recurring work as a specific teammate with interval, daily, or one-time timing and a live expression preview.
- **Routine controls**: filter by teammate, inspect next run and history, pause, resume, run now, or delete.

#### 🧭 Home, navigation, and sessions
- **Bots discovery**: Bots now appears in the drawer rail, hub flyout, global search, and Feature Map; a bot’s Star Map opens scoped to that teammate.
- **Running loops on Home**: see active loops from the dashboard and tap View to open the relevant chat.
- **Session unread state**: mark chats read or unread where the host supports watermarks; bot chats remain owned by Bots instead of cluttering recents.

### Changed

#### 🎨 Bots Mode UX/UI
- Roster rows now show a face, last-active time, preview, @handle, unread dot, status pills, and an active face ring; swipe right for Details or left for a new scratch chat.
- Create and Details sheets preview faces live, confirm dirty closes, save only changed fields, and roll back skill or tool changes if a save fails.
- Empty, offline, outdated-host, failed-load, and no-search-result states now explain what is happening instead of showing a blank screen.

#### 🔒 Chat, profiles, and settings
- Bot conversations keep their own profile for resume, sending, queued work, and usage while the management profile stays where you left it.
- The composer model pill now honestly shows profile model, reasoning effort, and Fast state; history tips fetch newest-first so compacted archives do not hide recent days.
- Backup settings explain exactly what is uploaded and restored, including the path and the data that is never included.

### Fixed

#### 🛡️ Bot isolation and reliability
- Opening a Bot Chat no longer switches the drawer’s management profile or leaks bot state into regular sessions.
- Pinned Bot Chats reopen directly instead of waiting on a long roster fetch; scratch chats are created only when first used.
- Bot profile operations now cover profile creation, configuration, assets, skills, toolsets, and avatar generation, with honest “host update needed” handling when the server is too old.
- Bot assignment receipts survive app restarts, multi-target replies stay attached to the correct request, and profile-scoped session/message data stays with the right teammate.

---

## [1.0.10] — 2026-08-15

OTA update — the installed app self-updates.

### Added

#### Chat — Session loops
- **Recurring loops**: keep an active `/loop` pinned above the composer with its prompt, countdown, and status
- **Loop controls**: pause, resume, or stop from the card itself — no command to remember
- **Activity stack**: todos, subagents, and loops share a compact stack above the input; three live surfaces collapse into one Activity group
- **Plans that stick**: unfinished todo lists stay pinned across turns, show when work is from the last turn, and do not reappear after completion

#### System — Host pressure
- **Memory and disk alerts**: Home and Health show an advisory when the gateway reports elevated or critical pressure; alerts stay quiet on older agents

### Changed

#### Chat — Prompts and history
- **Readable tool cards**: key-values, chips, lists, and markdown are easier to scan than raw output
- **Complete history after compaction**: archived rows continue past an in-place compaction boundary instead of stopping early
- **Clearer prompts**: long clarify questions and options wrap fully; long option lists scroll while Other and Confirm stay reachable

### Fixed

#### Connect and live turns
- **Recover after backgrounding**: long sleeps, dead sockets, and handshake timeouts now reconnect instead of leaving a permanent retry state
- **Parked prompts return**: approvals and clarify prompts can be restored after reconnect, so blocked work can be answered again
- **Steadier turns**: live usage updates the context bar without transcript noise; completed turns settle cleanly so Stop does not remain stuck

---

## [1.0.9] — 2026-08-14

OTA update — the installed app self-updates.

### Added

#### Chat — Fast lane
- **Fast lane**: toggle Fast / priority processing on models that support it (chat header and Settings) — lightning only when the model catalog says it can handle it
- **Pick with intent**: when you choose a Fast-capable model, the sheet asks Use Fast or Standard before it closes

#### Chat — Reasoning effort
- **Effort levels Off → Ultra**: set reasoning effort for the session and as a profile default, wherever the model supports reasoning

#### Settings — Model pickers
- **Smarter pickers**: chat and Settings model lists got search, provider groups, Fast control, and cleaner rows
- **Safer default changes**: the default model now changes through the real assignment flow, with an expensive-model confirm and a cron impact review when jobs are affected
- **Richer default row**: Settings shows name, context size, effort, and Fast for the current default

#### App
- **Faster search**: global search opens quicker from the drawer, with a steadier keyboard and calmer jump list

### Fixed

#### Chat
- **Uncertain live turns queue**: if recovery of a live turn is unclear, Send queues the message instead of starting a second turn — quiet retries keep going without locking the composer

---

## [1.0.8] — 2026-08-13

OTA update — the installed app self-updates.

### Added

#### App — Spotlight search
- **Jump anywhere**: open Search from the drawer rail — a Spotlight-style jump list grouped by Home, Brain, Work, Connect, System, Settings, and Actions
- **Type to go**: filter pages and actions — new chat, Feature map, cron, console, profile switcher — and tap to jump straight there, including focusing the Home composer
- **In-app update banner**: Hermes Go updates now show on Home — "update available" / "update ready" with Update or Restart; the banner stays until you apply, and Retry appears if a download fails

#### Feature map
- **Sharper search**: area filter chips keep your search pinned, with clearer loading, retry, and "no matches" states plus a one-tap clear

### Fixed

#### Connect
- **Steadier reconnects**: recovers reliably after the phone sleeps, the network blips, or a socket that looks open but is dead — no more hanging "connected" that never answers

#### Cron
- **Model-change warning**: switching the default model warns when scheduled cron jobs would stay on the old model, and offers to open Cron to review them

#### Chat
- **Per-session effort**: reasoning effort stays on the chat you set it in — switching sessions no longer leaks the last pick onto the next one

#### App
- **Cleaner icon**: the Android adaptive icon and the connect / restoring-session mark sit cleanly without a plate

---

## [1.0.7] — 2026-08-12

OTA update — the installed app self-updates.

### Added

#### Work
- **Processes screen**: manage background jobs from live sessions — filter all / running / finished, and start or stop processes with a confirmation prompt

#### Chat
- **Background job control**: sessions with running host processes show a terminal control in the meta row — open a sheet to inspect output, stop a running job, or dismiss finished ones

#### Kanban
- **Request review**: hand off ready or running kanban tasks to review, with an optional note

### Changed

#### Chat
- **Compact process notices**: background process completion and watch events render as small timeline pills instead of chat bubbles
- **Live status bar**: shows "1 action" / "N actions" instead of verb + target

---

## [1.0.6] — 2026-08-12

OTA update — the installed app self-updates.

### Added

#### Settings
- **Feature map**: open it from Settings — search every screen, jump by area, and tap to go straight to any feature

### Changed

#### Settings
- **Default model label**: shows as provider · name in Settings
- **Model refresh**: refresh the model list from the picker header (chat, dashboard, Settings) — a clear error appears if it fails, and the last-good list stays intact

#### Chat
- **Quieter mic**: the mic control softens while you type, keeping the send row uncluttered

---

## [1.0.5] — 2026-08-12

OTA update — the installed app self-updates.

### Fixed

#### Sessions
- **Deleted chats disappear immediately** — removed sessions drop out of the list right away, including ones already gone from the server
- **Faster inbox** — session rows are lighter and the list churns less, so scrolling stays smooth

#### Chat
- **Context ring stays live** — the context-usage ring keeps loading after opening or rebinding a session instead of freezing on "—"
- **No cross-chat errors** — a failed turn in one session never paints its error onto another chat
- **Usage breakdown** — the usage sheet now shows each category's share of context tokens

---

## [1.0.4] — 2026-08-11

OTA update — the installed app self-updates.

### Added

#### Connect
- **Hermes Cloud**: sign in with the portal, pick your organization and agent — cookie-based reconnect keeps you connected; the self-hosted password flow is unchanged

#### Settings
- **Feedback**: submit a bug, feature idea, improvement, or question with optional screenshots, and track its status
- **What's New**: browse release notes right in the app; the product version is shown in the footer
- **Backup preview**: see exactly what a mobile preferences backup will restore — folders, filters, workspace pins, appearance — before you accept it

#### Workspace
- **@file and @folder chips**: long-press a file or folder in Workspace → Files to drop it into the composer without replacing your draft

#### Skills
- **Open and edit skills** from the Skills hub and from skill tool cards; skill invocations appear in history as neat chips instead of expanded model text

### Fixed

#### Workspace
- **Pins and scopes survive**: Files browse pins and Review scopes now live on stable session ids — they survive cold start, reinstall, and backup restore, and sync with client prefs
- **Git badge accuracy**: the header git dirty badge now aligns with the Review scope path when one is set

---

## [1.0.3] — 2026-08-11

OTA update — the installed app self-updates.

### Added

#### Share — from other apps
- **Send to chat**: share images, PDFs, Word/Excel files, text, or links from any app straight into Hermes — pick a session or start a new chat, and review the payload in the composer before anything is sent
- **Staged, never auto-sent**: shared content lands in the composer only, merging with any draft already in the box
- **Size guard**: shares over 25 MB are rejected with a clear message before upload

#### Chat
- **Tappable links**: bare http(s) links in assistant messages — including links inside code blocks — and in your own message bubbles now open on tap

### Changed

#### Chat
- **Shorter effort labels**: reasoning-effort chips in the composer are more compact (e.g. Medium → Med)

#### Sessions
- **Consistent picker height**: the session switcher and share picker keep the same height, so the destination list feels stable

---

## [1.0.2] — 2026-08-10

OTA update — the installed app self-updates.

### Added

#### Sessions
- **PR badges**: session rows now show GitHub pull-request badges — tap to open the PR in your browser

#### Chat
- **Personality changes**: switching your agent's personality now shows a subtle "personality changed" note in the timeline

### Fixed

#### Chat
- **Context ring**: no longer gets stuck on "—" when a session is rebound to its parent or child thread — usage and context breakdown now resume correctly
- **Message editing**: rewinds and edits stay accurate even after model or personality switches in the thread

#### Gateway
- **Rewind reliability**: message truncation and rewinds now confirm properly with the gateway, matching desktop behavior

#### Settings
- **Model picker**: long provider lists keep the expanded section in view when scrolling — no more losing the open group off-screen

---

## [1.0.1] — 2026-08-10

OTA update — the installed app self-updates.

### Added

#### Sessions
- **Instant open**: recent messages are pre-loaded in the background, so opening a session paints from cache instead of waiting on the network

#### Chat
- **Native slash commands**: `/learn`, `/goal`, and skill commands are now intercepted and run as real commands with proper output — no more sending them as plain text; built-in commands appear at the top of the Skills picker with their own icons
- **Multi-photo attachments**: attach several photos at once; oversized images are skipped with a summary instead of aborting the whole send
- **Cleaner reconnects**: duplicate session-resume calls are prevented, so reconnecting is faster and more reliable

#### Workspace
- **Review scope**: Review can now point at a specific folder — independent of where the agent is working; if a folder isn't a git repo, Review finds nearby git repos and lets you pick one
- **Pin backup**: workspace pins are backed up and restored across profile switches

### Fixed

#### Chat
- **Blank tool cards**: browser and vision tool results no longer show as empty cards — screenshots, analysis, actions taken, and errors now render fully
- **Context usage on open**: the context-window usage ring now loads automatically when a session opens (previously it only appeared after a manual refresh)
- **Activity sheet performance**: expanding a tool no longer re-renders the entire list — smooth even with 40+ tools in a session

---

## [1.0.0] — 2026-08-09

First public release. The complete Hermes agent, in your pocket.

### Added

#### Chat — Liquid Glass
- Live streaming with reasoning rows and tool timelines
- Markdown rendering: headers, lists, emphasis, GFM tables, syntax-highlighted code blocks with copy button
- Context ring showing live context-window usage
- Inline media: images with full-screen viewer, audio playback, HTML fences → live WebView preview, SVG preview
- Session artifacts: every media item from a session, searchable (chat header · Package)
- Approvals: approve/deny, clarify, sudo, secret prompts
- Send queue (hold-to-queue), mid-run steering, clean stop
- Subagent lists with live delegation thoughts and tool calls
- Async delegation with background task cards
- Composer: attachments (gallery/camera), `/` skills palette, `@` mentions, prompt improve, YOLO mode, todo status panel
- Per-session model and reasoning-effort picker

#### Voice
- Hold-to-dictate (STT)
- Read-aloud (TTS) on any message
- Hands-free voice conversation loop
- Inline audio playback for TTS tool output

#### Dashboard
- Agent status: health, active model, live sessions
- Performance: usage stats, host gauges (CPU/memory), sparklines
- Capabilities: skills/tools/MCP/cron counts at a glance
- Alerts + agent-update modal
- Quick compose from home
- Profile switcher sheet

#### Sessions
- Inbox with server-side stars and live badges
- Folders & projects (local pin groups, client-prefs backup)
- Full-text search across message bodies with snippets
- Bulk select: archive/delete, rename

#### Brain
- Model provider catalog with fallback chain and effort control
- Skills with enable toggles
- Toolsets with environment configuration
- Memory block viewer/editor
- **Star Map**: interactive learning graph — constellation, clusters, timeline, node editor, curator controls
- MCP server connections
- Plugin toggles

#### Work
- Artifacts browser: images, audio, files from recent sessions
- Full-screen image viewer with pinch-zoom
- Offline-first artifact browsing (cached session media)
- Cron jobs: list, run-now, status badges
- Kanban board with live updates

#### Connect
- Channel status with live dots (Telegram, Discord, Slack)
- Webhook routes
- Pairing requests + QR provisioning

#### System
- Health: host gauges, gateway status
- Analytics: usage trends
- Setup: app features, voice, thinking depth, safety, UI
- Ops console with readable parsed output
- Live log stream with pause-on-scroll
- Power tools: config editor, environment, OAuth login, profiles, files, credentials

#### Settings
- Multi-server with URL switching
- Connection details + Tailscale detection
- Theme (dark/light)
- Active profile

#### Platform
- EAS Build (APK) + OTA updates via expo-updates
- Local-first SQLite persistence with background sync
- WebSocket JSON-RPC gateway client
- Android widget (HermesQuickActions) and share-intent (text/images/PDF) **native scaffolding configured** — UI/UX implementation planned (see Roadmap)

---

## [0.9.0] — 2026-08-06

### Added
- Star Map visualization and knowledge graph integration
- Queue panel sheet and async delegation
- Bulk prefetch utilities for sessions
- Composer todo status panel with live syncing
- Settings panel: connection and common jobs moved to new Settings surface
- Inverted FlatList expand/collapse scroll anchoring
- Composer tips, keep-awake streaming, workspace improvements
- Fallback model chain implementation
- App Features and Voice Master Plan

### Changed
- Chat composer tip page widened to include minimum conversation turns on open
- TodoStatusCard enhanced with expanded state and animations

---

## [0.8.0] — 2026-07-24

### Added
- Hermes Go project initialization with Expo configuration
- EAS Build + OTA update pipeline
- Multi-server support prep in Connect flow
- Image generation tool display fix
- Auto-pin runtimeVersion for OTA updates
- Performance optimizations and production logging

---

## [0.7.0] — 2026-07-19

### Added
- EAS Build configuration and OTA updates
- Metro config for WASM support
- ChatShell component with integrated session switcher and connection status
- Internal Repowiki documentation

---

## [0.6.0] — 2026-07-02

### Added
- Initial mobile application structure
- Hermes gateway connection flow
- JSON-RPC gateway client with WebSocket connection and event handling
- TUI Gateway JSON-RPC parity (tests, chat-store applyGatewayEvent, typed RPC wrappers)
- E2E smoke test against real Hermes gateway
- Comprehensive settings architecture with modular sub-screen management
- LiquidGlass chat architecture and comprehensive tool card system
- Model selection architecture with hook, UI components, and API integration
- Chat session management and persistence with Hermes server integration
- Local SQLite persistence layer with background-sync architecture
- Session branching and auto-compress status tracking
- Activity-bar drawer with session and skill management pane navigation
- Dashboard with API client, sync services, and UI components
- Chat workspace and git file review system with unified diff support
- System control center: environment management, configuration panels, health tracking
- Session management interface with search, archiving, and bulk actions
- Profile management system with persistent storage and sync-aware state
- 10 specialized tool cards (StatusRow, ExpandableBlock, TerminalOutputCard, etc.)
- Slash command palette using live gateway catalog
- Subagent list UI, review.summary + moa.* UI cards
- Clarify/sudo/secret prompt cards using proper RPCs

---

## [0.1.0] — 2026-06-27

### Added
- Initial commit — project scaffold

---

[1.0.0]: https://github.com/shilp26/hermes-go/releases/tag/v1.0.0
