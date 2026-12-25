# zed-config

My Zed setup on Windows. Dark and quiet, with coloured file icons.

![Zed with the file panel, a TypeScript file and the current function name pinned at the top](screenshots/editor.png)

![Zed with a short TypeScript file open](screenshots/files.png)

## What is inside

- `settings.json` | editor, panels, git, terminal and agent settings
- `snippets/` | short snippets for JavaScript, TypeScript and TSX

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
