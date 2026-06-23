# marcvergomagic / claude-plugins

A small marketplace of Claude Code plugins by [Marc Vergo](https://github.com/marcvergomagic).

## Plugins

| Plugin | What it does |
|---|---|
| [`granola-pull`](https://github.com/marcvergomagic/granola-pull) | Pull new [Granola](https://granola.ai) meeting recordings into your Obsidian vault as fully-formatted notes — mindmap, action items, transcript, the works. Daily auto-run via macOS LaunchAgent. |
| [`pocket-pull`](https://github.com/marcvergomagic/pocket-pull) | Same idea, but for [Hey Pocket](https://heypocket.ai). Requires a Hey Pocket account + their MCP server. |

## Install

```bash
# One-time: register the marketplace
/plugin marketplace add marcvergomagic/claude-plugins

# Then install whichever you want
/plugin install granola-pull@marcvergomagic
/plugin install pocket-pull@marcvergomagic
```

Each plugin ships with a small `install.sh` that handles the macOS-specific
bits (LaunchAgent, vault detection, Obsidian config wiring). Read each
plugin's README for setup.

## Requirements (both plugins)

- macOS (LaunchAgent-based scheduling is Apple-specific)
- [Claude Code](https://claude.com/claude-code) CLI
- [Obsidian](https://obsidian.md) with Periodic Notes + Templater plugins
- Xcode CLI tools (`xcode-select --install`) — for `SetFile` to backdate
  file creation times so notes sort chronologically

## License

MIT — see [LICENSE](LICENSE).
