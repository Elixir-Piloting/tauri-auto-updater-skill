# tauri-auto-updater

OpenCode/Claude skill for implementing a complete **Tauri v2 auto-updater** in a
Tauri desktop app: launch-time update check, an Update Now / Update Later prompt
dialog, an active-downloads warning before installing, a Settings-page manual
update card, the `app:restart` relaunch flow, updater plugin config, and the
minisign signing keys.

## Install

Add to your global `~/.config/opencode/opencode.json` (or project
`opencode.json`):

```json
{
  "skills": {
    "paths": ["/path/to/tauri-auto-updater-skill"]
  }
}
```

Or install via the skills CLI:

```bash
pnpm dlx skills add elixir-piloting/tauri-auto-updater-skill
# or globally:
pnpm dlx skills add elixir-piloting/tauri-auto-updater-skill -g
```

Or clone it somewhere and reference the path:

```bash
git clone https://github.com/Elixir-Piloting/tauri-auto-updater-skill.git ~/.opencode/skills/tauri-auto-updater-skill
```

## Companion skill

The release pipeline that publishes `update.json` lives in
[`tauri-release-command`](https://github.com/Elixir-Piloting/tauri-release-command-skill).
