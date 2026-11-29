# next-steps (fork)

A fork of `next-steps@claude-community` 1.0.0 by Thariq Shihipar, first published on 2026-10-01 in [anthropics/claude-plugins-community](https://github.com/anthropics/claude-plugins-community). After each turn it suggests up to three next prompts above the input box, and you pick one by number, on the Mac or from a phone.

```
next:
  1: run the tests you just wrote (added)
  2: do the same for the settings page
  3: /code-review high
  9: add all
  0: dismiss
  add another: press its number now (after you edit the draft: ctrl+x tab first)
```

## Versions

1.0.0 is this fork's first public release (tag `v1.0.0`); 1.0.1 (tag `v1.0.1`) stops subagent turns from triggering a list. 1.0.2 (tag `v1.0.2`) sends phone picks that include a slash command, in the order typed, instead of dropping them. 1.0.3 (tag `v1.0.3`) lets a phone send `0` to hide the list, adds the `logListForChat` option, and sends a prompt as typed if the number swap ever fails. 1.0.4 (tag `v1.0.4`) puts the short labels first in `/next`, so Heeler's Chat, which shortens command output, shows every number. Before it went public the fork was numbered 1.2.0 to 1.8.0 on top of upstream's 1.0.0; the history keeps those commits. Upstream's own version is still 1.0.0 too: the two install under different names (`next-steps@kennethwkz` here, `next-steps@claude-community` upstream).

## What the fork changes

- **Pick several.** Picking a suggestion no longer hides the list. The first pick fills an empty prompt box; each further pick is added on a new line, so the draft can hold several suggestions. Picked rows show `(added)`. Picking a row whose text is still in the draft does nothing (a toast says so); if you deleted it from the draft, you can pick it again.
- **Add all.** `9` (shown when there are two or more suggestions) adds every suggestion not already in the draft, in list order, in one go, and marks them all.
- **Keys.** In an empty prompt box, a bare `1`/`2`/`3`/`9`/`0` presses the row (Claude Code's own band hotkeys). After a pick, keep typing numbers: while the draft is exactly what the plugin last put there, a number typed at its end picks from the list (`0` dismisses) and is not typed (a `prompt.edit` hook). A short burst of numbers (up to four, folded into one edit) picks each in order. Any other key, a paste, a cursor move or a number past the list types as usual and ends this until the next pick. After you have edited the draft, press `ctrl+x tab` to focus the list, then the number, or click the row.
- **`/next`** shows the last list again after `0` or after sending, with the picks still marked. Its text puts the header and each suggestion's short label first, then the full prompt each number sends, so a chat view that shortens command output (Heeler's Chat keeps about six lines) still shows every number: send `/next` from Heeler's Chat to read the list there. A new list replaces it when the next answer is long enough (`minAnswerChars`); an answer with nothing to suggest clears it.
- **`/next-compare [turns]`** (test mode): for the next answers (default 5, at most 20; `/next-compare off` stops) it also asks Haiku through `$.model.complete`, giving it only your last prompt (after any number swap) and the last answer, and draws both lists as one placed transcript row, like the list (`1 fork : …` with `haiku: …` under it, labels fixed and each text wrapping under itself), with each request's time and tokens, in place of the list's row. Numbers still pick from the fork list. Each turn costs one extra Haiku request with no cache. A reload turns it off.
- **Survives `/reload-plugins`.** The list, its picks and whether it is showing are kept in the session's `$.state` (`next-steps.list`, shape `list-1`, contract in `types/index.d.ts`) and read back when a reload runs `session.start` again. So a number sent from a phone right after a reload still swaps, and `/next` still has the list. It is read back only in the session that saved it (the session id is stored with it), and `/clear` drops it, so a number sent after a `/clear` is never swapped for old suggestions. Change the shape tag when the saved fields change: the old value then reads as absent.
- **From a phone (Heeler).** Pick by sending just numbers; see [Using it from a phone (Heeler)](#using-it-from-a-phone-heeler).
- Combining a slash command with other text shows a warning toast: only a prompt that starts with `/name` runs the command, and the rest of the draft becomes its arguments.

The plugin never sends a prompt itself. Sending hides the list.

## Using it from a phone (Heeler)

[Heeler](https://github.com/ZingerLittleBee/Heeler) is an iPhone and iPad app for the coding agents running in [herdr](https://herdr.dev) on a Mac. With this plugin you pick a suggestion from the phone by sending its number.

**What you see.** After each answer the list is drawn in the session as one block: a header, then each suggestion on its own line. In Heeler's terminal view a long suggestion wraps under its own text at the phone's width, so you can read it and copy it.

**How to pick.** Send a message that is only numbers:

| You send | Claude gets |
| --- | --- |
| `3` | suggestion 3 |
| `1,2`, `1 2` or `12` | suggestions 1 and 2, one per line, in the order you typed |
| `9` | all the suggestions |
| `0` | nothing: the list hides, as `0` does on the Mac, and `/next` shows it again |

Anything else goes through as you typed it, so `3.` or `option 3` reaches Claude as text. The session then shows what you sent (`next: typed "1,2"`) and one `next 1 sent: …` line for each suggestion swapped in. A sent `0` never reaches Claude: the session shows `next: typed "0"` and `Prompt dropped by a hook`, and the `0` is cleared from the box.

**Why it works this way.** Heeler's message box sends text through herdr's `agent.prompt`, which pastes it and then presses Enter; typing in Heeler's terminal view goes straight into the terminal. Either way the 1/2/3 keys of the list above the prompt never fire. So the plugin reads the prompt you sent and swaps the numbers for the suggestions before Claude sees it. Only your own sends are swapped, not prompts from other plugins, peer sessions or notifications.

**Good to know**

- Numbers swap only while a list is showing. After you send anything else, or send `0` (or press it on the Mac), a bare number goes through as text. `/next` shows the last list again.
- A suggestion that is a slash command (`/name …`) can't be swapped in, because Claude Code has already decided the prompt is not a command. So the plugin drops what you sent (the session shows `Prompt dropped by a hook`) and sends your picks itself, in the order you typed: each slash command runs on its own, and plain suggestions next to each other go as one prompt. Each starts once the one before it is done, shown as `Prompt from the next-steps plugin`. If one can't be sent, it and every pick after it are printed, marked `not sent`, so you can copy them.
- The list survives `/reload-plugins` on the Mac; `/clear` drops it.
- The list rows are display only: they aren't saved in the transcript file, so `--resume` doesn't bring them back, and Heeler's Chat view doesn't show them: read the list in Heeler's terminal view. (`logListForChat` writes it into the file as log lines, but Heeler's Chat doesn't show those either.)

## Install

From GitHub (this repository is its own one-plugin marketplace):

```sh
claude plugin marketplace add KennethWKZ/next-steps
claude plugin install next-steps@kennethwkz
```

That follows `main`. To stay on a release, add the tag instead: `claude plugin marketplace add KennethWKZ/next-steps#v1.0.4` (a branch or tag name; a commit hash is not accepted).

If you have `next-steps@claude-community`, turn it off first (`claude plugin disable next-steps@claude-community`): both would draw a list and use the same 1/2/3/9/0 keys. Then run `/reload-plugins` in any open session. It needs a Claude Code that loads plugin hooks modules; tested on 2.1.330.

To work on it, clone this repository and keep the installed release for your everyday sessions. Try a change in a session that loads the clone and turns the installed copy off: `claude --plugin-dir <path to the clone> --settings '{"enabledPlugins":{"next-steps@kennethwkz":false}}'`, and start a new one after each edit. (Adding the clone itself as the marketplace also works, but then every session runs whatever the clone holds, half-finished edits included.) Check with `claude plugin validate .` and `claude plugin test .`. `tools/next-steps-icon.py` redraws the icon.

heeler-kit's `bash install.sh --with-next-steps` installs this plugin from GitHub at a tested tag (`KennethWKZ/next-steps#v1.0.4`), turns off `next-steps@claude-community` if it is on, and removes an older `next-steps@heeler-kit` copy.

## Keeping up with upstream

`UPSTREAM` records the upstream commit this fork includes (`anthropics/claude-plugins-community`, path `next-steps`). Every Monday a GitHub Action (`.github/workflows/upstream-check.yml`, on `ubuntu-24.04-arm`) checks whether upstream has newer commits on that path and, if so, opens one issue listing them with a compare link. The fork's history starts from a copy, so there is no rebase: port the changes by hand, run the tests, bump the version and set `base` in `UPSTREAM` to the upstream commit they came from. Run it by hand from the Actions tab; its `base` and `dry_run` inputs test it without opening an issue.

## Licence

MIT (`LICENSE`), as the upstream plugin's `plugin.json` declares. next-steps was first published on 2026-10-01 in anthropics/claude-plugins-community, a repository under the Apache License 2.0, included here as `LICENSE-APACHE`. This fork's changes are listed under "What the fork changes".

## Options

| Option | Default | What it does |
| --- | --- | --- |
| `minAnswerChars` | `80` | Skip suggestions after answers shorter than this |
| `suggestSkills` | `true` | Tell the suggester which skills and slash commands the session has |
| `printSuggestions` | `true` | Also draw each new list in the transcript as one row (`$.ui.place`: header, then one suggestion per line), for a remote view of the pane (Heeler). Display only: the transcript file holds none and `--resume` brings none back; the last 20 lists are kept in `$.state`, so rows still draw after a reload. Falls back to log lines if the row can't be placed |
| `logListForChat` | `false` | Also write each new list as log lines (`$.ui.log`, header then one suggestion per line). Log lines are saved in the transcript file as system notices, which placed rows are not, for a chat view built from that file that shows system notices. Heeler's Chat doesn't show them, so this doesn't help there. Works with `printSuggestions` off too. On the Mac the list then shows twice (the row and the log lines); a row that can't be placed is logged once |
| `cacheCheckTokens` | `20000` | The fork asks for low effort. If one fork writes at least this many tokens to the cache, and more than it reads, low effort made a second cache copy of the conversation (the model takes effort per request, not per message): low effort then stays off for the session (kept in `$.state`, so a reload doesn't retry it), with one line in the transcript |
