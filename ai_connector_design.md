# Sound to Vision AI connectors: design (draft 2)

Let people's own AI assistant (Claude, and any other that supports MCP) work directly in Sound to Vision: read
a project, add and change clips, connect them to the music, play it, look at the result and adjust. That's the
hands-on loop that makes working with Claude in this repo so much more powerful than the built-in AI's one
request and one answer.

**Decided so far**

- **A Sound to Vision account is needed to connect.** Every connected user signs up, so the connectors are a
  sign-up channel as well as a feature.
- **Built to the open MCP standard, not for one AI.** Nothing in the servers is specific to Claude. Packaging
  and directory listings are per app; the servers are the same.
- **The user's AI does the thinking, on their own plan.** The connectors spend no SToV tokens. The built-in AI
  that tokens paid for is gone from the app (December 2026): both AI tabs (the project editor's and the Reactive
  Editor's, `aiTab.js`) now say what an assistant can make in each part of SToV, with requests to copy, and in
  SToV-Pro show whether assistants are on and open their settings. The website's token balance, packs, free
  credits, docs and terms are still there, to decide separately, as is `stov_nodejs`'s server.
- **All the work happens on the user's computer.** In SToV-Pro, or in their open editor tab (with the render app
  for videos). Their media never leaves their machine; the website only passes messages along (section 5).

Edit freely: this is for deciding before any code is written. Open questions are collected at the end.

---

## 1. Two connectors

| | **SToV-Pro connector** (local) | **Website connector** (remote) |
|---|---|---|
| Where the work happens | Inside SToV-Pro on the user's Mac | In the user's open editor tab on soundtovision.com (and the render app, for videos) |
| What the AI works on | The project open in the app, live | The project open in the tab, live |
| How it connects | A local MCP server; the AI app starts a small helper that talks to SToV-Pro | A remote MCP server address on soundtovision.com, which relays each call to the open tab |
| Sign-in | The account already signed in to SToV-Pro | OAuth: SToV's own sign-in or sign-up page |
| Sees the result | Yes: a picture of the stage at any moment | Yes: a picture from the tab's stage |
| Needs open | SToV-Pro | The editor tab; the render app for videos |
| AWS | None | The existing Elastic Beanstalk site and a little DynamoDB (5.4) |
| Build first? | **Yes.** Most pieces exist. | Second. It needs the OAuth layer and the relay. |

---

## 2. Shared foundation: an editing layer in the editor

Both connectors should call the same small, stable set of editor operations, not reach into the editor's
internals the way the test and filming scripts do (`window.__stov`, clicking buttons, typing into boxes).

**New module: `scripts/agent/` in the web repo** (built into SToV-Pro as usual). Each operation:

- takes plain JSON and returns plain JSON: ids, times in seconds, values; never DOM elements or live objects;
- goes through the same code paths as a person's edit, so the panels, the timeline and SToV-Pro's renderer stay
  in step;
- is **wrapped in the undo history** (`project.history.hold()` / `release()`), so anything the AI does can be
  undone with Cmd+Z, one step per tool call;
- checks its inputs and fails with a sentence the AI can act on ("No clip `abc12`. The project's clips are:
  ..."), never silently.

This layer is worth having on its own. It can be tested in the browser suite like the rest of the editor, and
the built-in AI could later use it for small changes instead of replacing the whole timeline.

---

## 3. The tools

Names and shapes are a first draft. Times are in seconds, positions in stage pixels (the project's page size),
and every tool that changes the project returns the changed clip(s) as `get_clip` would.

### Reading

| Tool | Takes | Returns |
|---|---|---|
| `get_project` | none | Page size, length, frame rate, background; audio clips; visual clips (id, nickname, type, asset, start, end, layer, position, size, mask); loops; signals in use. A summary, not the raw project file. |
| `get_clip` | `clip_id` | Everything about one clip: its properties, how each is driven (fixed, keyframes, signal or trigger), keyframes, filters, mask. |
| `list_assets` | `kind?` (photo, video, shape, text, reactive, pixel art, audio), `search?` | The library: id, name, kind, size, and where it came from (built in, imported, made). |
| `list_signals` | none | The signals a property can follow: the music's (Signal Mix, channels, bands), the programmed ones (sine, ADSR...), MIDI. |
| `get_stage_image` | `time?`, `width?` | A PNG of the stage at that moment (now, if no time), drawn by the SToV renderer. **The AI's eyes**: SToV-Pro uses its renderer's `exportStagePng`; the website, the render app on the user's computer (5.3). |

### Building

| Tool | Takes | Returns |
|---|---|---|
| `add_clip` | `asset_id`, `start`, `length`, `layer?`, `x?`, `y?`, `width?`, `height?`, `nickname?` | The new clip |
| `update_clip` | `clip_id`, any of: `start`, `length`, `layer`, `x`, `y`, `width`, `height`, `rotation`, `alpha`, `colour`, `nickname` | The clip. Not the position, size, rotation or alpha of a clip with keyframes: `set_keyframes`. |
| `remove_clip` | `clip_id` | The removed clip's summary |
| `set_keyframes` (built) | `clip_id`, `keyframes`: list of `{time, x?, y?, width?, height?, rotation?, alpha?, easing?}` | The clip's keyframes, all replaced: a clip has one list of times, with every property at each. What one doesn't give is worked out from those that do. |
| `set_text` (built) | `clip_id`, `number?`, `add?`, `remove?`, and any of `text` (with `[t=2]` times), `font`, `size`, `weight`, `colors`, `x`, `y`, outline, shadow, background... | The clip's texts, as the Text tab sets them |
| `draw_graphic` (built) | `shapes` (rectangle, circle, triangle, iso_triangle, arc, poly, curve, pixels: full pixels on the graphic's canvas, with colour, alpha, rotation, border, hole, gradient), `clip_id?` (a graphic to draw again), `canvas?`, and for a new one `add_clip`'s place and time | A graphic: the Empty Graphic's shape clip, drawn by SToV itself, so a picture needs no reactive visual. A new one's canvas is its size (drawn one to one). Checked before anything is made (`scripts/agent/graphic.js`, the rules of stovpy's `Design`). `get_clip` gives a graphic's shapes back the same way. The user edits them in the Build tab. |
| `connect_to_signal` | `clip_id`, `property`, `signal`, `gain?`, `range?`, `mode?` (follow or trigger) | How the property is driven now |
| `disconnect_property` | `clip_id`, `property` | The property, back to its fixed value |
| `set_mask` | `clip_id`, `mask_clip_id` or `null` | Both clips' mask settings |
| `list_filters` (built) | `filter?` | The filters, and each one's settings: kind, range, default |
| `set_filter` (built) | `clip_id`, `filter`, `on?`, `position?`, `settings?`, `signals?` (settings that follow a signal) | The clip's filters, in order. A clip has at most one of each; one is turned off, not removed, as in the Filters tab. |
| `get_guide` (built) | `topic`: graphics, reactive, nodes (every reactive node, apart from the rest as it is long), keyframes or text | For reactive, the script language, an example, the palettes and design advice (from `stov_nodejs`'s `script_prompt.txt`), and every node, from `node_schema.json`. |
| `make_reactive` (built) | `script`, `name?`, `asset_id?` (one made this way, to replace), `from?` (the one it's a changed copy of) | The asset. A p5.js-style JavaScript script, parsed and compiled to an ordinary graph, never run (below). The user can open it in the Reactive Editor. |
| `get_reactive` (built) | `asset_id` | Any reactive visual as a script: the user's own, a built-in one, or the AI's. |
| `set_loops` | list of `{start, end, count, midi_note?, midi_pc?}` | The loops |
| `import_image` (built) | one of `svg` (a drawing as SVG text, with `width?`: drawn to a PNG in the editor, nothing in it run or fetched), `path` (a PNG on the user's Mac) or `data` (a PNG as base64); `name?` | The new library asset, for `add_clip`. SToV-Pro only. PNGs only, 20 MB and 8192 px a side at most; the app keeps its own copy; the same picture again is the same asset. Other media (video, audio): not yet; the person imports, as now. |
| `set_project` | any of: `length`, `page_size`, `background`, `audio_asset_id` | The project summary |
| `build_from_script` | a **stovpy** Timeline script | The whole project, replaced (one undo step). For large arrangements, where one script beats fifty tool calls; it's what the built-in AI's server already runs. |

**Reactive scripts** (`scripts/agent/` in the web repo). The built-in AI (`stov_nodejs`) has the model write a short
Python script, which it compiles to a graph; the connector does the same in JavaScript, so it needs no Python, server or
WebAssembly. `script_parse.js` reads the script; `script_compile.js` compiles it (from `script_compiler.py`);
`graph_build.js` lays it out; `graph_check.js` checks the finished graph and puts in the guards that keep SToV-Pro's
renderer running; `script_read.js` (with `formula.js`) turns any graph back into a script (from `graph_to_script.py`).
The two compilers are separate, so a new node or palette must be added to both. Compared with `stov_nodejs`'s
`compare_graphs.js`, frame by frame: the same script in both languages draws the same, and 13 of the 14 built-in visuals
read and compiled again draw exactly the same (Doom Fire draws different random numbers).

### Playing and saving

| Tool | Takes | Returns |
|---|---|---|
| `play` / `pause` / `seek` | `time?` | The play point |
| `undo` / `redo` | none | What was undone or redone, and the clips it changed |
| `save_project` | `name?` | Saved as a person saves: SToV-Pro, to its project folder; the website, the tab's own Save, on the user's computer. Returns where. |
| `render_video` | `range?`, `resolution?`, `fps?` | When finished, where the video is. SToV-Pro renders itself; the website renders through the render app on the user's computer. |

### What the AI is told

An MCP server teaches the AI in several ways; none of them on its own is enough.

1. **Instructions**, sent once when it connects (the AI app adds them to the conversation, much like a system
   prompt): how SToV thinks (assets; clips on a timeline; properties fixed, keyframed or driven by signals), the
   units, and the working loop: *read the project, change it, look at the stage, adjust*. Kept short: they're in
   every conversation, used or not.
2. **Tool descriptions**, read every time it chooses a tool: what each does, and each field's type, range and
   meaning in a sentence. Most of the practical know-how goes here.
3. **Results that teach:** errors the AI can act on (*"No room on layer 0 from 2 to 6 s: clip abc12 is there.
   Leave out the layer for a free one."*), and pictures of the stage to check its own work.
4. **`get_guide(topic)`**, a tool returning a fuller guide on a topic (masks, loops, signals, text, keyframes,
   "pulse to the beat"...). Tools work in every MCP app, so this is the dependable way to give deeper knowledge
   on demand.
5. **Resources:** the same guides offered as MCP resources, for AI apps that let the AI or the user open them.
   Not relied on alone: some apps only show them for the user to attach.

The tutorials' narration scripts (`tutorialNN_narration.md`) are a tested explanation of each feature: the
starting point for the guides. Testing with a second AI app (section 7) checks that these are enough.

---

## 4. SToV-Pro connector (local)

### 4.1 How the AI app reaches the running app

AI desktop apps start a local MCP server as their own small process and talk to it over its standard input
and output. They can't attach to an app that's already running. So:

1. **SToV-Pro listens on `127.0.0.1` only**, on a fixed port, for MCP messages, and only while the user has
   turned the connector on (Settings: *Let AI assistants use Sound to Vision*).
2. **A small helper**, shipped inside the app, is what the AI app starts. It forwards messages to SToV-Pro, and
   proves it's allowed to with a secret SToV-Pro writes to the user's Application Support folder (other
   programs on the network can't reach it; other users on the Mac can't read the secret).
3. **In SToV-Pro**, the Electron main process (`main.js`) receives each tool call and runs it in the editor
   window through the editing layer (section 2), and through the Swift renderer (`swiftAPI.apiComm`) for the
   stage image, play and render.

If SToV-Pro isn't running, the helper's tools answer *"Open Sound to Vision Pro, then try again."*

### 4.2 Account and licence

SToV-Pro already signs in through Cognito (PKCE) and keeps the sign-in and the licence state
(`main.js`, `activation`).

- **Signed in:** the tools work.
- **Not signed in:** every tool answers *"Sign in to Sound to Vision to use it with your AI assistant"*, and
  SToV-Pro brings its sign-in window to the front. The AI passes the message on; nothing fails silently.
- **Open question:** account only, or a Pro licence too (see the end).

SToV-Pro's sign-in still goes through Cognito's own page, with the confusing "First Name" and "Name" boxes. The
website's new form fixed that for the site; SToV-Pro's sign-up could open the same form (section 5.1).

### 4.3 Installing it

- **Claude Desktop:** a one-click extension file (`.mcpb`), offered from SToV-Pro's settings.
- **Other AI apps:** the same helper, added with a few lines of their configuration. SToV-Pro's settings show
  the lines to copy, per app.

### 4.4 What makes it feel live

- Every change shows in the app straight away, as if a person did it.
- A small banner in SToV-Pro while an AI is connected (*"Claude is working on this project"*), with a Stop
  button that turns the connector off.
- Undo works on everything the AI did, step by step.

---

## 5. Website connector (remote)

### 5.1 Sign-in and sign-up (the reason to build it)

The MCP standard uses OAuth for remote servers: when someone adds the connector, their AI app sends them to a
sign-in page and gets a token back. Two things matter:

- **The sign-in page should be ours**, the new form (Google, or first name, surname, email and password, then
  the code), not Cognito's own page. That's the page every connected user sees, and the one that makes them an
  account.
- **AI apps expect to register themselves** with the server (OAuth dynamic client registration) and to use
  PKCE. Cognito doesn't offer self-registration.

So: **a thin OAuth layer on soundtovision.com** (`/oauth/authorize`, `/oauth/token`, `/oauth/register` and the
standard metadata), which:

1. shows our sign-in window (sign in, or create an account) on `/oauth/authorize`;
2. signs the person in to Cognito behind it, as the site does now (`regular_login.php`, `signup.php`, Google);
3. issues the AI app its own tokens for the connector, tied to the Cognito user, short-lived and revocable from
   the account page (*Connected AI apps: Claude, connected 1 December. Disconnect*).

The account page gets that new section, so people can see and remove connections.

### 5.2 The work happens in the open tab: the server relays

AI apps call a remote connector from their own servers (claude.ai's, for example), so the connector's address
has to be on soundtovision.com, not the user's computer. But nothing heavy needs to happen there: the user's
open editor tab does the work, as SToV-Pro does for its connector.

1. The AI app sends a tool call to `soundtovision.com/mcp`, with the user's connector token.
2. The server puts it in that account's queue.
3. **The open editor tab**, checking in while the connector is in use, picks it up and runs it with the editing
   layer (section 2): the same code as SToV-Pro's connector.
4. The tab sends the result back; the server returns it to the AI app. If no tab answers within a few seconds,
   the tool answers *"Open soundtovision.com and keep the editor open, then try again."*

So the website connector is **live too**: the person watches the changes happen in their tab, with the same
banner and Stop button as in SToV-Pro (4.4), and undo works the same way.

**Which tab:** the most recent tab signed in to that account that has the connector turned on (a switch in the
editor's account menu: *Let AI assistants use this tab*). One tab at a time; a second tab asks to take over.

**Checking in:** to begin with, the tab asks the server every second or so while the connector is on (plain
PHP requests), and the server holds each AI call until the tab answers. If that proves too slow, a WebSocket
connection (Amazon API Gateway) would replace it; measure first.

### 5.3 Pictures, saving and videos: all on the user's computer

Imported pictures and videos live on the person's computer, in their browser, so the project can't be stored on
the server, and doesn't need to be:

- **`get_stage_image`:** drawn by **the SToV renderer**, so the AI sees what a render will look like, not the
  editor's preview (Pixi, which can differ). The tab asks the render app on the user's computer for one frame as
  a PNG. That needs two small additions to the render app (`stov_nodejs`, on the MacBook in
  `webpages/soundtovision/standalone_render`): a one-frame request (the renderer can already make a still: SToV-Pro's Export Stage, `exportStagePng`),
  and a reply the browser may read (today the editor sends to it with `no-cors` and reads nothing back). Until
  then the editing layer returns the editor's preview, labelled `renderer: "browser preview"`; if the render app
  isn't running, the tool says to start it. No server-side drawing either way.
- **`save_project`:** the tab's own Save, as a person saves. The project and its media stay on their computer.
  Project links (`/p/<code>`) stay as they are: something published by hand, for projects whose media is
  uploaded on purpose. The connector doesn't make them.
- **`render_video`:** the tab renders through the render app on the person's computer (`localhost:8081`,
  started by the `soundtovision://` link), exactly as the Render button does. If the render app isn't running,
  the tool says *"Start the render app from the Render window, then try again."* The video is saved where
  rendered videos go now.

### 5.4 What it needs on AWS

Nothing new; small additions to what exists:

- **The `/mcp` endpoint and the OAuth pages (5.1):** PHP on the existing Elastic Beanstalk site.
- **DynamoDB** (already used for tokens): the AI apps' registrations, the connector tokens, and each account's
  queue of calls waiting for its tab (items expire after a minute).
- **Only if checking in proves too slow:** API Gateway WebSockets (5.2).

No S3, no server-side rendering.

### 5.5 Where stovpy fits

`build_from_script` runs a stovpy script, as the built-in AI's server (`stov_nodejs`, intents `TIMELINE` /
`TIMELINE_MODIFY`) does after the model writes one. The connector can reuse that sandbox **without** the model
call: the user's AI writes the script, the sandbox returns the project, and the tab opens it (one undo step).
stovpy is in the `soundtovision-api` repo (on the MacBook, `webpages/soundtovision/python/api`); its API isn't reviewed here.

---

## 6. Counting the sign-ups

- A Cognito attribute on accounts made through a connector: `custom:signup_source` = `mcp:<app>` (the app's
  name, as it gives it when registering).
- The existing funnel events (`signup_click`, `signup_submit`, `signup_complete`) with `from: 'mcp'`.
- Per-connector usage: sessions and tool calls per account and week (counts only, no project content), to see
  whether connected users stay.

---

## 7. Staying neutral: testing with more than one AI

- Build strictly to the MCP specification, with the official MCP SDK for TypeScript (SToV-Pro's main process and
  the website's server are both Node or can call one).
- Test every release with **Claude Desktop and at least one other MCP client**: the tools, the sign-in, the
  instructions. Models differ in how well they run a long hands-on loop; the instructions may need a line or
  two that help all of them.
- Packaging and directory listings are per app; nothing app-specific goes into the servers.

---

## 8. Safety

- **Local:** listens on `127.0.0.1` only, needs the helper's secret, and is off until the user turns it on.
- **Website:** OAuth tokens that expire and can be revoked; each token reaches only its own account's open tab,
  and only while that tab has the connector turned on. The server holds calls for a minute at most and keeps no
  project content.
- **No deleting outside the project.** The tools change the open project, which undo covers; `remove_clip` is
  the only delete. Saving over an existing file or project asks for a new name unless the AI is told to replace
  it.
- **Imports:** `import_image` reads a file the assistant names, and only if it's a real PNG; it doesn't list folders.
- **Rate limits** on the website connector, per account.

---

## 9. Order of work

1. **The editing layer** (section 2), with browser tests for each operation, including undo.
2. **SToV-Pro connector prototype:** the local server in `main.js`, the helper, the reading tools,
   `get_stage_image`, then the building tools. Set up by hand in Claude Desktop, tried on a real task (*"make a
   video where my four photos pulse to the beat"*), then with a second AI app.
3. **SToV-Pro polish:** the settings switch, the banner and Stop button, the sign-in prompt, the `.mcpb` file,
   the copy-paste setup for other apps.
4. **Website: the OAuth layer** (5.1), with the account page's Connected AI apps section.
5. **Website connector:** the `/mcp` endpoint and the relay to the open tab (5.2), the tab's switch, banner and
   Stop button, then pictures and rendering through the render app (5.3).
6. **Listings** in AI apps' connector directories, and a page on soundtovision.com: *Use Sound to Vision with
   your AI assistant*.

Steps 1 and 2 are enough to know whether the loop is as good for users as it is here.

---

**Built after all:** drawing inside SToV (`draw_graphic`), at the user's request: so the assistant needn't make
everything reactive, and the user can edit the result in the Build tab. Claude's own drawing (`import_image`, SVG)
stays for detailed pictures.

---

## 10. Open questions for you

1. **SToV-Pro: account only, or a Pro licence too?** Answered by the app: it checks for a licence as it starts
   (`ensureActivated`), so the connector only checks for the account.
2. **Should the connectors ever cost tokens?** Answered: no, and the token-paid built-in AI is removed from the app.
3. **`build_from_script` from the start, or later?** It makes big arrangements quick, but it puts stovpy in
   front of every AI, and stovpy changes would need to stay compatible.
4. **Rendering video through the website connector** uses the render app on the user's computer, as the Render
   button does: should the same rules apply as for a person rendering (signed in, and so on)?
5. **A name** for the page and listings, such as *Sound to Vision for AI assistants*.
