# The SToV-Pro AI connector

How to use SToV-Pro with an AI app on the same Mac: Claude, ChatGPT and Codex, Gemini CLI, GitHub Copilot in VS Code,
Cursor, LM Studio (local models) or any other app that starts a local MCP server. The design is in `ai_connector_design.md`.

## What's in it

- **`ai_connector.js`** (SToV-Pro's main process): AI Assistants, its window (`ai_connector.html`), the state in the
  tab bar, and installing the helper in AI apps.
- **`agent_bridge.js`**: listens on `127.0.0.1` only, while AI Assistants is on, and runs each call in the editor
  with the editing layer (`window.stovAgent`). Its port and secret are in
  `~/Library/Application Support/SToV-Pro/ai-connector.json` (readable by you only, new each time).
- **`tools/stov_mcp.js`**: the helper, the MCP server the AI app starts. In the built app: `Resources/stov_mcp.js`.
- Tools: `get_project`, `get_clip`, `list_assets`, `list_signals`, `import_image`, `add_clip`, `draw_graphic`, `update_clip`,
  `remove_clip`, `connect_to_signal`, `disconnect_property`, `new_page`, `load_demo_track`, `finished`, `set_keyframes`, `set_text`, `list_filters`, `set_filter`, `get_guide`, `make_reactive`,
  `get_reactive`, `set_mask`, `set_loops`, `seek`, `play`, `pause`, `undo`,
  `redo`, `get_stage_image` (drawn by SToV-Pro's renderer).

## 1. Turn it on

In SToV-Pro: the account menu (the gear), **AI Assistants**, and turn on the switch. It stays on until you turn it
off there or press **Stop** in the tab bar, which shows who is working. You must be signed in.

## 2. Add it to your AI app

The window's **Other AI apps** has each setup to copy (`setup_texts()` in `ai_connector.js`). All of them run the helper
with SToV-Pro's own program, so Node needn't be installed. The website's AI page (`documentation/AI.php`) has the
same steps for users.

- **Claude Desktop:** press **Add to Claude** and choose Install in the window Claude opens. If you added Sound to
  Vision by hand before (`claude_desktop_config.json`), take those lines out first, or Claude has its tools twice.
- **ChatGPT and Codex:** `codex mcp add sound-to-vision --env … -- <program> <helper>`, run in Terminal, or the same in
  the ChatGPT app's Settings, MCP servers (STDIO). Both read `~/.codex/config.toml`. An open OpenAI bug
  (openai/codex#38162) says local tools may not reach ordinary ChatGPT chats yet: Codex works.
- **Claude Code:** `claude mcp add --scope user …`, run in Terminal.
- **Gemini CLI:** `gemini mcp add --scope user -e … sound-to-vision <program> <helper>`, run in Terminal.
- **VS Code (GitHub Copilot, Agent mode):** a `servers` entry with `"type": "stdio"`, pasted into MCP: Open User
  Configuration.
- **Cursor, LM Studio and others:** the `mcpServers` lines (Cursor: `~/.cursor/mcp.json`; LM Studio: Program, Install,
  Edit mcp.json, and a model that supports tools).

Any model works, but planning, drawing and reactive code need a frontier model for good results; small local models
(qwen3:8b, Apple's on-device model, December 2026) manage single changes only.

After an update of SToV-Pro with new tools, press **Add to Claude** again (the other apps start the helper from
SToV-Pro itself, so they get new tools on their own).

## 3. Things to ask

- *"What's in my Sound to Vision project?"*
- *"Add a circle in the middle, from 0 to 8 seconds, and make its size pulse with the music."*
- *"Put the photo on the stage for the first 10 seconds and show it through the circle."*
- *"Add loops over each of my four photos that repeat for ever, on MIDI notes 60, 62, 64 and 65."*
- *"Draw a sunset of simple shapes and make the sun pulse with the bass."* (a graphic, which you can edit in the Build tab)
- *"Make a pixel-art cat that bobs to the beat."*
- *"Draw a neon jellyfish, put it in the middle, and make it pulse with the music."*
- *"Make a visual of rings that burst outwards on each bass hit, and put it behind everything."*
- *"Read my spiral visual and make a version that's green and spins with the hi-hats."*
- *"Give the jellyfish a glitch that jumps with the bass."*
- *"Import ~/Downloads/badge.png and put it in the top right corner."*
- *"Have each photo slide in from the left with a bounce, a second apart."*
- *"Add a title that fades in, in Futura, and put these lyrics along the bottom at these times: ..."*
- *"Look at the stage at 4 seconds. Is the text readable?"*

Each change is one undo step in SToV-Pro (Cmd+Z), or ask Claude to undo. The **AI** tab, in the project editor and
the Reactive Editor, has more requests to copy, for the timeline, graphics and reactive visuals, and opens these
settings.

## While it works

From its first edit the editor is locked: you can watch, scroll and change tabs, but clicks, dragging, keys and Play do
nothing (`scripts/agent/lock.js`). Looking (reading the project, guides, stage pictures) locks nothing.

- **Pause** (tab bar) gives you the editor; the assistant's edits are refused, and it's told to wait, until **Continue**.
  Then tell it to go on.
- It unlocks when the assistant says it has `finished`, 45 seconds after its last call (from 10 seconds, a click takes it back), or when you press **Stop**.

## Pictures made by Claude

`import_image` takes a picture three ways:

- **A drawing as SVG** (nothing to download, so the one for Claude Desktop chats). Claude writes the drawing as
  text and SToV-Pro draws it to a PNG, transparent where nothing is drawn. Self-contained and still: no linked
  pictures, web fonts, scripts or animation. Good for shapes, logos, icons, scenes and lettering, not photos.
- **A file on this Mac** (best). Claude Code saves its pictures here, so it can pass the path. A picture made in a
  Claude Desktop or claude.ai chat is in Claude's online workspace: download it, then give Claude its path.
- **The picture in the call,** as base64. Claude has to write it out character by character, so small ones only.

## Known limits

- **Not yet tried:** the Install window in Claude Desktop; the copied lines from a signed, built app (macOS won't run
  an unsigned one; they're tested from the repo); any AI app but Claude Code (ChatGPT, Codex, Gemini CLI, VS Code,
  Cursor and LM Studio follow their documented formats, which the tests check, but haven't been run against SToV-Pro).
- **Stage pictures:** the bridge converts their colours to sRGB (within about 20 of 255). The cause is in `stov_swift`:
  `textureToNSImage` redraws the picture in the display's colours, for Export Stage too. The renderer saves them to the
  Desktop; the bridge removes the file it made at once. Better: a Swift option to save it elsewhere (`exportStagePng`).
- **Projection Mapping** is a website filter only: SToV-Pro's renderer doesn't have it, though its Filters tab lists it.
- **Stop** ends the connection; an edit already under way finishes.
- **Not yet as tools:** importing video or audio, saving, rendering, and stovpy scripts. In
  a reactive visual: lists that grow, color and text variables, and bitwise nodes (a visual that has them can be read,
  or says why not, but not made again).
- **Tested** end to end: `tests/e2e/test_ai_connector.py`, 42 tests, through the helper as an AI app talks to it.

## Found in SToV-Pro's renderer (`stov_swift`)

The compiler and checker keep Claude's visuals clear of all of these, on older builds too.

**Fixed** in `stov_swift` (needs the native module rebuilt; tests: `GraphRunTests`):

- Long chains ended the app: each step ran from inside the one before, and some 170 used up the stack. Now run as a list.
- Break ended every later loop in the frame, and Continue in a For Loop never ended.
- A Set with a typed value (not wired) set 0. Curves and polygons with typed lists drew nothing.
- Nodes' ids were 6 characters, so in large graphs two could be the same and read each other's values.

**Not changed:** a graph made by hand, or by the built-in AI, can still meet these.

- `drawEllipse` ends the app for a circle whose width and height are both negative (a square root).
- Pop Back and Pop Front on an empty array end the app. So does a not-a-number or infinite size, angle, border, seed,
  `If` value or array position.
- See-through shapes cut into what's under them: in a reactive visual, half see-through green over solid blue lets a
  quarter of what's behind the visual show (measured). `GraphicsCore.swift:227` blends alpha with `.sourceAlpha`; `.one`
  is right, but would change how every see-through shape looks (to match the website).
- A While Loop has no limit. The Bitwise nodes are spelled "bitewise", so they aren't found. For Each isn't there.
