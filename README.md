# Graphyti Characters for Claude

Rig any 3D character (body and an ARKit face) in minutes, animate it with a motion library, give it a face from your
webcam, face presets or a voice clip, and export it for Unity, Unreal, Godot or Blender. You ask Claude; Graphyti
Characters does the work on your computer, with Blender.

[![Graphyti Characters demo: rig, animate and webcam face mocap, all from Claude](https://img.youtube.com/vi/4v_n3_kDzhc/maxresdefault.jpg)](https://youtu.be/4v_n3_kDzhc)

**[Watch the 1-minute demo](https://youtu.be/4v_n3_kDzhc)**

This plugin adds the Graphyti Characters MCP server to Claude Code and to Cowork sessions that run on your computer.
It is a local server, so it doesn't run in claude.ai chat on the web.

## What you need

- **Blender 5.1 or newer** (free, [blender.org](https://www.blender.org/download/releases/5-1/)).
- **uv** ([docs.astral.sh/uv](https://docs.astral.sh/uv/)), which starts the server.
- Windows (x64), or a Mac with Apple Silicon on macOS 15 (Sequoia) or newer.

## Install

From the plugin directory in Claude, or in Claude Code:
```
/plugin marketplace add Graphyti/graphyti-characters-plugin
/plugin install graphyti-characters@graphyti
```
Then ask: *"Get started with Graphyti Characters."* Claude checks your Blender and walks you through anything missing.

## Other MCP clients

Graphyti Characters is a standard local (stdio) MCP server, so it also works without the plugin. The command is `uvx`
with the arguments `graphyti-characters mcp`.

**Claude Code, without the plugin:**
```
claude mcp add graphyti-characters -- uvx graphyti-characters mcp
```

**Claude Desktop** (Settings → Developer → Edit Config, `claude_desktop_config.json`), **Cursor** (`~/.cursor/mcp.json`)
and other clients that use the same format:
```json
{ "mcpServers": { "graphyti-characters": { "command": "uvx", "args": ["graphyti-characters", "mcp"] } } }
```

Restart the app afterwards. If it can't find `uvx` (common for desktop apps on a Mac), put its full path as the command:
the output of `which uvx` on a Mac, or `where uvx` on Windows.

## What it runs and downloads

The plugin itself is only this configuration. When Claude starts it, it runs `uvx graphyti-characters==1.0.1 mcp`:

| When | What | From |
|---|---|---|
| First start | The `graphyti-characters` package (compiled) and its Python dependencies | pypi.org, files.pythonhosted.org |
| First render, only if Google Chrome isn't installed | Chromium for rendering (about 150 MB) | cdn.playwright.dev, playwright.download.prss.microsoft.com |
| First lip sync | Rhubarb Lip Sync (about 90 MB, checked against a pinned SHA-256) | github.com release downloads |
| Only if you say yes to usage counting | Sends anonymous counts (see Privacy) | graphyti-usage.graphyti.workers.dev |

On Apple Silicon Macs, macOS may ask to install Rosetta for lip sync.

## Privacy

- Everything runs on your computer. Your characters, video, audio and face data never leave it.
- The webcam viewer is served from your own machine (127.0.0.1), only while the server runs.
- Anonymous usage counting is off unless you say yes. If you do, the counts (tool name, duration, success, face
  level, export format and target), with a random install id, the version and the OS family, are written to
  `~/Graphyti/usage/counts.jsonl` and sent to Graphyti's counting server, which keeps no IP addresses. Never files,
  paths, images, audio, video, face data or names. Turn it off with `graphyti-characters usage off`.
- Your work is saved in `~/Graphyti/characters/`.

## More

The full guide (the thirteen tools, exports, best results for artists, known limitations) is on the package's page:
[pypi.org/project/graphyti-characters](https://pypi.org/project/graphyti-characters/).

Graphyti Characters is free to use and proprietary; see [LICENSE](LICENSE). You need the rights to the characters and
audio you use.
