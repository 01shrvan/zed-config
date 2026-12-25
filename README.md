# zed-config

My Zed setup on Windows. Dark and quiet, with coloured file icons.

[![The cursor gliding through code, a file opening, code scrolling with the function name pinned, then a split view](screenshots/demo.gif)](screenshots/demo.mp4)

Click the clip to watch the [full quality video](screenshots/demo.mp4).

![Zed with the file panel, a TypeScript file and the current function name pinned at the top](screenshots/editor.png)

![Zed with a short TypeScript file open](screenshots/files.png)

## What is inside

- `settings.json` | editor, panels, git, terminal and agent settings
- `keymap.json` | shortcuts for the tasks below
- `tasks.json` | dev, build, test and typecheck, using pnpm
- `snippets/` | short snippets for JavaScript, TypeScript and TSX

## Shortcuts

Press `Ctrl+K` and wait half a second. A menu shows every key you can press next.

| Keys | What it does |
|---|---|
| `Ctrl+K` `D` | Start the dev server |
| `Ctrl+K` `B` | Build |
| `Ctrl+K` `X` | Run all tests |
| `Ctrl+K` `F` | Test the open file |
| `Ctrl+K` `Y` | Typecheck |
| `Ctrl+K` `I` | Install packages |
| `Ctrl+K` `C` | Centre the code |
| `Ctrl+K` `H` | Hide or show every panel |
| Hold `Ctrl+Alt` | Show types inside the code |

Errors show at the end of the line. Values in `.env` files are hidden on screen.

## Use it

1. Install the theme from [advtszn/monoszn-zed](https://github.com/advtszn/monoszn-zed).
2. In Zed, open the extensions page and install Colored Zed Icons Theme.
3. Back up your own `settings.json`, then copy these files into your Zed config folder.

| System | Folder |
|---|---|
| Windows | `%APPDATA%\Zed` |
| macOS and Linux | `~/.config/zed` |

## Before you copy

`tool_permissions` is set to `allow`, so the agent runs commands and edits files without asking. Change it to `confirm` if you want to approve each one.

API keys are not in this repo. Add your own from the agent settings in Zed.
