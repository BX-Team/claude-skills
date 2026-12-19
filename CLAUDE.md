# claude-skills

BX Team's agent skills, served as a Claude Code plugin marketplace. Each plugin is a self-contained folder under `plugins/` with its `.claude-plugin/plugin.json`, README, LICENSE and icon; each skill is a folder in the plugin's `skills/` with a `SKILL.md` and the files it reads or runs. `.claude-plugin/marketplace.json` lists the plugins. No build, no package manager.

## Architecture

| Path | Responsibility |
| ---- | -------------- |
| `plugins/minecraft-server/skills/jvm-flags` | JVM start flags for Minecraft servers and proxies. |
| `plugins/minecraft-server/skills/server-config` | Paper, Purpur and DivineMC configuration tuning and review. |
| `plugins/desktop-apps/skills/app-driver` | Runs a GUI app in headless cage and drives it through `driver.py` and the `vptr` Rust helper. |
| `plugins/desktop-apps/skills/app-promo-video` | Promo videos from a real-time take recorded through `app-driver`. |

- bxteam.org builds the claude.ai zips on `master` at download time from the folder whose path ends in `skills/<name>/SKILL.md`: a renamed skill breaks its download button.
- People who install a plugin get only its folder: nothing in it may point outside. A release raises `version` in its `plugin.json`.
- A skill reads its files by relative path from its own folder; `app-promo-video` runs `../app-driver/scripts`, so the two ship in one plugin.
- Tools come from Nix through `tools.sh`; nothing is assumed installed.

## Commands

```bash
eval "$(plugins/desktop-apps/skills/app-driver/scripts/tools.sh)"   # build the driver's tools and vptr
python3 -c 'import ast,sys; [ast.parse(open(f).read()) for f in sys.argv[1:]]' plugins/*/skills/*/scripts/*.py
claude plugin validate --profile directory --strict plugins/<name>   # the Claude directory's checks; also run `claude plugin validate .`
```

Nothing runs on pull requests: a skill is verified by using it on a real request.

## Working on Tasks

- If the message is a question, investigate and answer only. Edit files only when asked to fix or implement.
- Stay within the scope of the request. Mention related problems you notice instead of fixing them.
- Fix the cause, not the symptom. No special-case constants or hardcoded lists to make one case work.
- When a change can't be verified without running the app, say so.
- Trust the user's reports about what they observed in the running app.
- Don't edit `CLAUDE.md` or `AGENTS.md` unless asked. Decisions, plans and progress don't belong in them.

## Code Guidelines

### Comments

- NO file-header banners and NO divider comments (`// --- helpers ---`).
- Avoid inline comments. Add one only where the code is genuinely non-obvious: a footgun, a wire-format quirk, a reason a thing is done backwards. One line, two at most.
- Why a thing is done this way, or the trap it avoids, is that one short comment at the code, not a paragraph and not an entry here.
- Doc comments on public items are fine; keep them to a sentence.

### Style

- Match the surrounding code: follow the idiom already in the file you're editing.
- A `SKILL.md` description says what the skill does and when to use it, in the words a user would ask with; under 1024 characters.

### User-facing strings

English, everywhere: the skills, their references and example captions.

## Bash Guidelines

- Don't pipe output through `head`/`tail`/`less` to truncate — use tool-native flags (`git log -n 10`). Read the full output.
- Don't create scratch files (scripts, notes) unless asked.
- When given failures, just fix them — don't argue about who introduced them.
