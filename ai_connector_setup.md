# Trying the SToV-Pro AI connector (prototype)

How to use the step 2 prototype with Claude Desktop, by hand, before the settings switch and the one-click
install (step 3) exist. The design is in `ai_connector_design.md`.

## What's in it

- **`agent_bridge.js`** (SToV-Pro's main process): listens on `127.0.0.1` only, while the connector is on, and
  runs each call in the editor with the editing layer (`window.stovAgent`). Its port and secret are in
  `~/Library/Application Support/SToV-Pro/ai-connector.json` (readable by you only).
- **`tools/stov_mcp.js`**: the MCP server Claude Desktop starts. No packages; any Node will do.
- Tools: `get_project`, `get_clip`, `list_assets`, `list_signals`, `import_image`, `add_clip`, `update_clip`, `remove_clip`,
  `connect_to_signal`, `disconnect_property`, `set_mask`, `set_loops`, `seek`, `play`, `pause`, `undo`, `redo`,
  `get_stage_image` (drawn by SToV-Pro's renderer).

## 1. Turn the connector on in SToV-Pro

There's no switch in the app yet. With SToV-Pro running from the repo (`npm start`), open the editor's developer
console and run:

```js
await window.electron.aiConnector.set(true)
```

It stays on (kept in the app's settings) until you run it with `false`. SToV-Pro must be **signed in**: without
an account, every tool answers "Sign in to Sound to Vision..." and SToV-Pro opens its sign-in.

## 2. Add it to Claude Desktop

Claude Desktop: **Settings, Developer, Edit Config**. That opens `claude_desktop_config.json`; add the server
(merge with what's there):

```json
{
  "mcpServers": {
    "sound-to-vision": {
      "command": "/opt/homebrew/bin/node",
      "args": ["/Users/dominicwaithe/Documents/xprojects/soundtovision-pro/tools/stov_mcp.js"]
    }
  }
}
```

The paths are the mini's: use `which node` for the first on another Mac, and that Mac's copy of the repo for the
second. Quit Claude Desktop completely and open it again. **Sound to Vision** then appears in the conversation's
tools list.

Other AI apps that support local MCP servers take the same two things: the command (`node`) and the script's path.

## 3. Things to ask

- *"What's in my Sound to Vision project?"*
- *"Add a circle in the middle, from 0 to 8 seconds, and make its size pulse with the music."*
- *"Put the photo on the stage for the first 10 seconds and show it through the circle."*
- *"Add loops over each of my four photos that repeat for ever, on MIDI notes 60, 62, 64 and 65."*
- *"Draw a neon jellyfish, put it in the middle, and make it pulse with the music."*
- *"Import ~/Downloads/badge.png and put it in the top right corner."*
- *"Look at the stage at 4 seconds. Is the text readable?"*

Each change is one undo step in SToV-Pro (Cmd+Z), or ask Claude to undo.

## Pictures made by Claude

`import_image` takes a picture three ways:

- **A drawing as SVG** (nothing to download, so the one for Claude Desktop chats). Claude writes the drawing as
  text and SToV-Pro draws it to a PNG, transparent where nothing is drawn. Self-contained and still: no linked
  pictures, web fonts, scripts or animation. Good for shapes, logos, icons, scenes and lettering, not photos.
- **A file on this Mac** (best). Claude Code saves its pictures here, so it can pass the path. A picture made in a
  Claude Desktop or claude.ai chat is in Claude's online workspace: download it, then give Claude its path.
- **The picture in the call,** as base64. Claude has to write it out character by character, so small ones only.

## Known limits of the prototype

- **The packaged app doesn't include the helper yet:** `package.json` leaves `tools/` out of the build (step 3).

- **No switch, banner or Stop button in the app yet,** and no one-click install (step 3).
- **Account only:** a Pro licence isn't checked (open question 1 in the design doc).
- **Stage pictures** come from the renderer's Export Stage, which saves to the Desktop; the bridge removes the
  file it made at once. Better: a Swift option to save it elsewhere (`stov_swift`, `exportStagePng`).
- **Not yet as tools:** keyframes, filters, text styling, importing video or audio, saving, rendering, stovpy scripts, and
  `get_guide`.
- **Tested** end to end (`tests/e2e/test_ai_connector.py`, 10 tests) through the helper exactly as an AI app talks
  to it; not yet tried with a second AI app.
