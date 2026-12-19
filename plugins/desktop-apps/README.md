# Desktop App Driver

Two skills that let Claude run a desktop app off-screen and use it like a person would: one to test what it is building,
the other to record a promo video of it.

| Skill | What it does |
| ----- | ------------ |
| `app-driver` | Starts a GUI app (gpui, GTK, Qt, any Wayland client) in a headless compositor and drives it with real mouse moves, clicks, drags, scrolling, typing and screenshots. |
| `app-promo-video` | Turns a real, scripted session in your app into a promo video: one take recorded in real time, a smooth camera, captions, a logo intro and outro, and generated music. Records through `app-driver`. |

## Requirements

Linux and [Nix](https://nixos.org/download). The skills run programs on your machine, so use them in Claude Code.

## Installation

```
/plugin install desktop-apps --marketplace BX-Team/claude-skills
```

## Examples

Ask in plain words, the skills pick themselves up:

- "Build the app and check that the settings dialog now remembers the theme."
- "Reproduce the bug where the sidebar stays empty after a search, and send me a screenshot."
- "Make a 45-second teaser of the launcher: installing a modpack, the themes, the developer mode."

## What it runs

- `tools.sh` gets cage, grim, wlr-randr, wf-recorder, ffmpeg and a Python with numpy, Pillow and scipy through
  `nix build`, and compiles `vptr`, the small Rust input helper in this plugin, with cargo. The first run downloads
  packages from your Nix caches and crates.io; later runs reuse them.
- `driver.py` starts your app in a headless cage session, so nothing appears on your screen. It points the app's
  `XDG_DATA_HOME` and `XDG_CONFIG_HOME` at a scratch directory. This separates the app's data, it is not a security
  sandbox: the app still runs as your user.
- Screenshots, recordings and logs stay in that scratch directory. The plugin itself sends no data anywhere; your app may
  use the network as it normally does.

## Troubleshooting

- **The window stays empty or the app exits**: read `cage.log` in the scratch directory. The app must find its own
  runtime libraries, so start it inside the project's `nix develop`.
- **The tools do not build**: check that `nix build nixpkgs#cage` works on its own.

## Support

Ask on [Discord](https://discord.gg/qNyybSSPm5) or open an issue on
[GitHub](https://github.com/BX-Team/claude-skills/issues).

Licensed under AGPL-3.0-only. Made by [BX Team](https://bxteam.org).
