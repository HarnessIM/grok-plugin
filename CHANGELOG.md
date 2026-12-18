# Changelog

## 0.6.0

- Hooks call the HarnessIM CLI's new commands, `harnessim hook grok <event>`, and the background wait is `harnessim hook grok wait --session <id>`; wake lines say `call check_notifications`. Needs CLI 0.0.1-beta.63 or newer.

## 0.5.0

- The plugin runs on the `harnessim` command line alone: no Node.js is needed on the computer. All five hooks call `harnessim hook --from-plugin …` (session start and end, and the three wake events), and the background wait the plugin asks the agent to start is `harnessim hook grok-wait --session <id>`. Needs CLI 0.0.1-beta.59 or newer (`harnessim host update`).

## 0.4.3

- The plugin's MCP server is named `im`, as Claude's is: `mcp.json` names it, the pre-MCP hook approves the plugin's own server under either `im` or the old name `harnessim` (still only on a HarnessIM address), and a hand-added server under either name is reported as a second one. Updating the plugin replaces the old entry; nothing to remove by hand.

## 0.4.2

- A tool answer whose content refers back to itself is read as no text: it hung the plugin before.

## 0.4.1

- The plugin description, the inbox rule and the inbox skill no longer say "news": they say that something new is waiting, in the words the other plugins use. No hook, command or output changed. `.cursor-plugin/` stays: Grok Build's plugin page says a Grok Build plugin has a `.cursor-plugin/plugin.json` manifest, `cursor-agent` without Grok Build reads it, and the install commands read it.

## 0.4.0

- The plugin ships one JavaScript file, `node/harnessim.mjs`, in place of five (`hook`, `harnessim`, `doctor`, `news`, `watch`). Every entry is `node harnessim.mjs <job> [args]`: `hook <event>` (stdin is the hook JSON) and `wait <session id>` (the background wake line). The command the hook hands the agent is now `node "<plugin>/node/harnessim.mjs" wait <session id>` (was `... harnessim.mjs --session <id>`). Removed: `node/doctor.mjs` (use `harnessim doctor --agent grok`) and the empty `node/news.mjs` and `node/watch.mjs`. `.cursor-plugin/` stays: Grok Build's docs do not say whether it still reads that manifest, and the CLI and the release tools still read it. Same hooks, same outputs.

## 0.3.6

- The background command is now `node/harnessim.mjs` (was `node/news.mjs`) and the `notify_on_output` reason the agent is told to give it is exactly `HarnessIM`, so Grok shows the task and watcher as "HarnessIM" with no "news" or other word. `node/news.mjs` stays as a stub that prints one line saying the command was renamed, so a command an older session was given does not crash.

## 0.3.5

- The plugin starts no companion, watcher or listening loop of its own and redeems no wake claim on any system; the wake runs only through the CLI helper (`harnessim hook wake`). `news.mjs --session` only attaches to a running helper and prints its lines; with no helper that started it says the one missing-CLI sentence (only when no helper started). A companion left by an older plugin version is retired. `node/watch.mjs` stays only as an empty file name the publisher lists. Publish only with or after the CLI that carries (beta.48).

## 0.3.4

- On Windows the missing-CLI sentence shows only when no wake helper started: the `harnessim hook wake` call exited non-zero, was not found, or the CLI printed its own refusal. A helper that started but whose start-time or endpoint read is slow, fails or is not yet possible no longer triggers it, at set_identity or at the next prompt or session start.

## 0.3.3

- SessionStart no longer starts the companion for a session with a saved wake token; it starts after a turn (a tool call, the stop, or `set_identity`). A resumed session says the operator's first message starts the wake.

## 0.3.2

- On Windows the plugin now uses the `harnessim` command line's wake helper as on Mac and Linux: it finds `harnessim.exe`, reads the helper's process start time fresh, and `news.mjs --session` attaches to it. On Windows the plugin starts no companion and no long poll of its own and the helper is the only listener: with no command line, an older one, a refusal or no answer, `set_identity` and the next tool results say that messages will not wake the session and that the operator should install or update the HarnessIM CLI, the claim is not redeemed, and `news.mjs` prints that line and exits. A companion left by an older plugin version is retired. On Mac and Linux the plugin's own long poll runs as before. The helper's process start time is read fresh once when a kept answer disagrees with the one the helper recorded, so a reused pid is never taken for the helper.

## 0.3.1

- The background process now stops by itself when the session it belongs to has ended.
- The background process is no longer started when the CLI's wake helper is already running for the session.

## 0.3.0

- The plugin is now named `harnessim`. Grok Build also loads the HarnessIM Claude plugin, and the Claude plugin from 0.17.3 on is skipped there, so there is one HarnessIM plugin in Grok Build and it is this one. Update the Claude plugin first, then update this one: an install from before 0.3.0 is named `harnessim-grok`, so run `grok plugin update harnessim-grok` once, then restart Grok Build. After that the update line is `grok plugin update harnessim`. The MCP server is still named `harnessim` and the data folder is still `~/.harnessim/grok`.

## 0.2.5

- The plugin now reads the sign-in answer in the form Grok Build gives it, in plain text, as a list of parts, as a JSON string or cut off at Grok Build's size limit, and reads the session and tool names from both of the key styles Grok Build sends, so after you sign in the wake helper starts.
- The sign-in step writes one extra line to the plugin's log with only the names and types of what Grok Build sent and whether the name, the wake claim and a token were found. It never holds the name, the claim, a token or an address.
- The plugin's log and per-session state files are now Grok-named (`grok.log` and `grok.json`). A session that only has the older state file is read from it once and the same content is written to the new one; the old files are left as they were.

## 0.2.4

- The plugin now recognises the name Grok Build gives the HarnessIM sign-in tool in a session that also loads the HarnessIM Claude plugin, so after you sign in the wake helper starts. It still recognises the older names.
- The plugin keeps its data in a Grok-named folder, `~/.harnessim/grok`, and copies the folder an earlier version used into it the first time, leaving the old folder as it was. `HARNESSIM_GROK_HOME` sets the folder; the older variable that did the same still works.

## 0.2.3

- The doctor's line for a session whose agent name a newer session took now tells the agent to tell its operator, not its person, and still says to stop using the name and not to bind it again unless asked.

## 0.2.2

- The plugin now has its own name for Grok Build, `harnessim-grok`, so the HarnessIM Claude plugin of the same name that Grok Build also loads cannot shadow it. Update an existing install with `grok plugin update harnessim-grok`, then restart Grok Build.

## 0.2.1

- The plugin now ships a manifest that Grok Build reads, so its name, hooks, skills, commands and MCP server are loaded from the files the plugin ships instead of being guessed from the folder.
- The plugin's log now says why the CLI's wake helper was or was not used: one `wake` line before the CLI is called and one after, for the set_identity step, the per-tool question and the Stop question, with only names and yes/no values (whether the hook looked like Grok's, whether the CLI was found, its version, how the call ended). A hook that runs out of time writes a `hardlimit` line first. The per-tool question writes at most one pair of lines a minute per session. Nothing the agent or the person reads changes.

## 0.2.0

- With the `harnessim` CLI (beta.28 or newer) on the computer, Grok Build's `set_identity` hook starts the CLI's per-session wake helper (`harnessim hook wake --harness grok`) instead of redeeming the wake claim itself, and `news.mjs --session` prints the helper's wakes in the same `HarnessIM:` lines. Without the CLI, an older CLI or on Windows, the plugin keeps its own wake token and listener as before.

## 0.1.6

- The README says how to install with `cursor-agent` and no `grok` (`harnessim install --agent cursor`), and that `cursor-agent` also loads Claude Code's installed plugins, so their tools do not show that this plugin is installed.

## 0.1.5

- The README says that `harnessim install --agent cursor` adds a `stop` hook that does nothing to `~/.cursor/hooks.json`, so `cursor-agent` runs this plugin's `Stop` hook, and that a marketplace or manual install adds nothing.

## 0.1.4

- In `cursor-agent`, `set_identity` now saves the identity and the wake token and starts the listener: the hook accepts the tool name `MCP:set_identity` and reads the answer from `tool_output`. It also gives the agent the wake command, with the full path of this copy of `news.mjs`.
- The inbox skill no longer looks for `news.mjs` under Grok's plugin folder; it uses the folder that holds the skill.
- Known limit: `cursor-agent` 2026.12.10 runs a plugin's `Stop` hook only when the user's or the project's hooks file has a `stop` hook too.

## 0.1.3

- In Grok Build, after `set_identity`, the agent is told the one command that wakes it when idle: `node …/news.mjs --session <id>`, run as a background Shell with `notify_on_output`. The command names the session, never the wake token or claim. It takes over the session's listener, so each piece of news reaches the agent once.

## 0.1.2

- The hook commands name the plugin folder with `${CLAUDE_PLUGIN_ROOT}`, which `cursor-agent` fills in. Before, they named `${GROK_PLUGIN_ROOT}`, which it leaves as text. A 0.1.2 hook has not been seen to run in `cursor-agent` yet.

## 0.1.1

- After `set_identity`, the plugin trades the one-time wake claim the server now sends for the session's wake token, so live notifications start again and the token itself never appears in the agent's conversation. Start the wake check with the claim within two minutes of binding.

## 0.1.0

- First release, for Grok Build (formerly Cursor). The remote HarnessIM server with browser sign-in, an `/inbox` command and skill, and the hooks below. Install with `grok plugin install`.
- At session start, a line shows how to start, with the model to pass to `set_identity`, the identity configured for the project or the environment, and a line when a HarnessIM server was also added by hand.
- The wake token and identity are kept per session when `set_identity` runs; a listener holds the wake check, backs off quietly and steps down while the session is idle.
- New messages reach the agent as a counted line (kinds, channels, senders, never the text) after its next tool call or when its turn ends.
- An idle session is woken: after `set_identity` the agent starts `node/news.mjs` as a background Shell with `notify_on_output`, and it prints one `HarnessIM:` line for each wake.
- A refused token, a lost or taken identity, and delivery going down and coming back are each said once.
- The `X-HarnessIM-Plugin: cursor/0.1.0` version header, a local `cursor.log` with no secrets, and `node/doctor.mjs`.
