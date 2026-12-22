# Release pipeline on the Mac mini: plan

From a design made on the MacBook to a published link and a YouTube video pointing at it.
Status: **all built and committed** (2026-12-16). Web repo: `live/release.py`, `live/qr.py`,
`live/end_card.py`, `live/youtube.py` and their tests (bb497666); SToV-Pro: `tools/release_render.py`,
`tools/read_qr.swift`, `tests/e2e/app_session.py` (5b8349a). Checked on the Mini: a visual (widescreen and
Short) and a project rendered with their branding, the end card's QR code read back from the video; the
whole chain up to the review; publish as a dry run with the real `stov-publish` profile. **Not yet done
for real:** a publish, and an upload (it needs the Google Cloud setup and your sign-in, section 7).
Questions for you are at the end.

```
MacBook                         Mac mini (a Claude session, step by step)
-------                         -----------------------------------------------------------------
export design  ──►  release   1 wrap      visual: wrap_visual.py   project: writes <code>.json
+ song (visual)     folder    2 render    SToV-Pro, test mode; globe, banner and end card as clips
+ release.txt                 3 draft     youtube.md: title, description (with the link), tags
                              4 REVIEW    stops: you watch the video, edit youtube.md, say go (approve)
                              5 publish   live/publish.py  (S3 + CloudFront, profile stov-publish)
                              6 upload    YouTube Data API v3, resumable, private
                              7 link      once it's public: the link page's video
```
Publishing moved after the review (it was before the render): nothing goes out before you've seen the
video. The plain run (`release.py <folder>`) does 1-3 and stops; 4-7 are each named.

## 1. The release folder

Proposed: **`~/Documents/stov-releases/`** on the Mini, which the MacBook already sees as
`/Volumes/dominicwaithe/Documents/stov-releases/`. Outside every git repo (videos are large), one
folder per release, named as you like:

```
stov-releases/
  bass-rings/
    Bass Rings.json        the Reactive Editor's Export   (a visual)   — or —   promo.stov (a project)
    song.wav               a visual's music (or none: a demo track, release.txt says which)
    release.txt            optional: a few lines from you (name, about, Short or widescreen, notes for the description)
    release.json           the manifest (the pipeline writes it; you can read it)
    youtube.md             the drafts you review and edit
    out/                   everything made: bass-rings.json, bass-rings-qr.svg/png, qr-card.png, render .mp4, logs
```

`stov-releases/` made 2026-12-16 (you agreed); `release.py` makes each release's `out/`.

## 2. The manifest: `release.json`

One per release; every step reads it, does its part and writes back its result, so any step can be
rerun (`--redo <step>`) without redoing the others, and a step that's done is skipped.

```json
{
  "kind": "visual",                       // or "project"
  "design": "Bass Rings.json",            // the file you exported
  "name": "Bass Rings", "about": "…",     // the link page's name and line
  "code": "bass-rings",                   // set by wrap; the link is https://soundtovision.com/v/bass-rings
  "link": "https://soundtovision.com/v/bass-rings",
  "music": {"file": "song.wav"},          // a visual's: a file here, or {"demo_track": 1}
  "render": {"shape": "widescreen",       // or "short"
             "size": [1920, 1080], "fps": 30, "codec": "h264",
             "start": 0, "end": null,     // seconds; null: the whole project / song
             "end_card": {"seconds": 5}, "banner": {"from": 4, "seconds": 6},
             "corner_globe": {"opacity": 0.4}, "file": null},
  "youtube": {"title": "…", "description": "…", "tags": ["…"],
              "privacy": "private", "category": "1", "approved_sha256": null,
              "video_id": null, "url": null},
  "steps": {"wrap":    {"status": "done", "at": "2026-12-16T14:02", "out": ["out/bass-rings.json", "…"]},
            "publish": {"status": "done", "at": "…", "replaced": false},
            "render":  {"status": "failed", "at": "…", "error": "…", "log": "out/render.log"},
            "draft": {"status": "pending"}, "review": {"status": "pending"},
            "upload": {"status": "pending"}, "link": {"status": "pending"}}
}
```

One command, in the web repo:

```
python3 live/release.py ~/Documents/stov-releases/bass-rings            # the next steps, up to review
python3 live/release.py <folder> status                                 # where it stands
python3 live/release.py <folder> approve                                # after you've said go
python3 live/release.py <folder> upload | link                          # the rest
python3 live/release.py <folder> --redo render                          # one step again
```

## 3. The steps

### 3.1 Wrap
- **Visual**: `live/visuals/wrap_visual.py` (its `wrap`, `check`, `code_for` and `qr_files`, imported, not
  run as a command): writes `out/<code>.json` and `out/<code>-qr.svg/png`. Name and about from
  `release.txt`, else the export's own (as the script already does).
- **Project**: nothing makes a project's `<code>.json` yet (`live/projects/README.md`). `release.py`
  writes it: `{"format": "stov-live-project", "version": 1, "name": …, "about": …}`, checked with
  `publish.py`'s `check_project`; the code from the name with `wrap_visual.code_for`; the `.stov`
  copied as `out/<code>.stov`. The QR code: the same `qr_files(link, out/<code>-qr)` (it isn't
  visual-specific; I'd move it to a small shared `live/qr.py` that `wrap_visual.py` imports, so a
  project doesn't import the visual script).
- The Mini's Pythons have no `segno` (checked): the QR code needs `pip install segno` (Playwright
  for the PNG is in `soundtovision-pro/.venv`). See question 4. Without it `wrap` fails and says so.
- Built: the end card's code (`qr-card.svg/png`: white on black, nothing under it), decoded by macOS
  Vision at 1024, 256 and 123 px wide.
- `release.txt` keys: `name`, `about`, `shape` (widescreen | short), `music` (a file, or `demo 2`),
  `notes`; lines that don't start with a key carry on the one before. A design exported again over the
  wrapped one stops the run (`--redo wrap`); a redo marks the later done steps *stale*.

### 3.2 Publish
`python3 live/publish.py visual out/<code>.json` or `project out/<code>.stov` (already built and tested;
profile `stov-publish` exists on the Mini, `aws` is `/opt/homebrew/bin/aws`, so the session runs it in a
login shell). A code already published stops the step: it never adds `--replace` itself; it asks you.
Published before rendering, so the QR code in the video works from the first view.
Built: `release.py <folder> publish [--replace]`; the plain run stops at publish after a dry run
(`--dry-run` by hand), so nothing goes out unless the step is named. The sent keys go in the manifest.

### 3.3 Render (the renderer)

**What renders.** The Swift engine (`stov_swift/Sources/stov_render`, `RenderInit.swift`,
`RenderLoop.swift`, `ProResEncoder.swift`) renders from a payload (`render_settings`,
`document_settings`, `start_arr`/`end_arr`/`num_arr`, `gen_sig_reg`/`sig_sig_reg` signal registers, the
project `data`) that **the Project Editor's JavaScript builds** (web repo
`scripts/modal/Modal_render.js`, sent as `initRender` to Swift through `pro_render`'s
`swift_gateway`). So:

- `stov_swift`'s `stov_app` (`Sources/stov_app/main.swift`) and `node_stov_swift/node_test.js`
  (`addon.runRender`) only replay a saved `render.json` payload (hard-coded paths); they can't take a
  `.stov` or a visual on their own. Building that payload outside the editor would mean porting the
  editor's signal and segment code: not worth it.
- **The way that works: SToV-Pro itself, unattended**, as its end-to-end tests already render for real
  (`soundtovision-pro/tests/e2e/test_editor.py`: `test_render_shows_the_project`,
  `test_saved_project_reopens_and_renders`). Electron from source in test mode (`STOV_TEST_MODE=1`,
  throwaway home and settings, activation skipped: `main.js:18-27`), driven by Playwright over the
  debugging port (`tests/e2e/conftest.py`, the `desktop` fixture and `DesktopApp`), with the helpers
  in `tests/e2e/editor.py`: `add_files`, `open_render`, `set_render_range`, `start_render`,
  `wait_for_render`. The renders are the real engine (`node_stov_swift` build, as `npm start`).
- StovFilm (`/Applications/StovFilm.app`) is the screen recorder for the tutorials: it films the
  screen, so it isn't used here (and recording needs the screen unlocked; rendering doesn't record).

**The script**: `soundtovision-pro/tools/release_render.py <release folder>`: reads the manifest,
starts the app as the `desktop` fixture does (its start-up code moved from `conftest.py` into a
module both use: `tests/e2e/app_session.py`), then in the Project Editor:

1. **Project**: unzip the `.stov` (vetted as the app's `import_vetting.js` does) into `out/project/`
   and open it as Open Project does (`#import_file_from_folder_btn`; in test mode `open-stov-project`
   takes `STOV_TEST_FOLDER_PATH` instead of a dialog: `main.js:1256`).
   **Visual**: `stovAgent.new_page({size: '16:9' | '9:16'})`, the music with `add_files(song)` (or
   `stovAgent.load_demo_track`), the export with `add_files` (SToV-Pro's Import takes a Reactive
   Editor `.json` into the Imported assets), then `stovAgent.add_clip` filling the stage for the song's
   length.
2. **The end card and the banner** (`live/end_card.py`, built; your choices, 2026-12-16): the same on
   every video, so viewers come to know the channel even if they never scan (section 6).
   - *End card*, the last `render.end_card.seconds` (5): black, **Please LIKE & SUBSCRIBE** across the
     top (SUBSCRIBE white on red), the link's QR code white on black (`out/qr-card`), the Sound to Vision
     logo, the design's name, "Scan to add it to SToV Pro Live" (a project: "Scan to open the
     project") and `soundtovision.com/v/<code>`. Widescreen: the code left, logo and text right; Short:
     stacked, all of it between 190 and 1425 px down and inside 940 px across, clear of YouTube's
     buttons. The QR code decodes (macOS Vision) from the full frame and from a quarter-size one.
   - *Banner*, from `render.banner.from` (4 s) for `seconds` (6): a dark glass strip with the logo and
     LIKE & SUBSCRIBE over the design (a transparent full frame, `out/banner.png`): lower left on
     widescreen, near the top on a Short (230 px down, below the globe).
   - *Corner globe* (your choice, 2026-12-16), the whole video up to the end card: the logo's globe,
     white at 40% opacity (`render.corner_globe`, `out/globe.png`): top right on widescreen (YouTube's
     own watermark goes bottom right), top left on a Short (YouTube's icons are top right).
   Both are added at render time only (the published design stays clean, and the project's own folder
   in `out/` is never saved back): `stovAgent.import_image` and `stovAgent.add_clip` on layers above
   every clip, then checked with `stovAgent.get_stage_image` at those times (saved as
   `out/check-*.jpg`), the QR code decoded with macOS Vision (a few lines of Swift,
   `VNDetectBarcodesRequest`: nothing to install; the MacBook's OpenCV 4.2 couldn't read even a plain
   QR code) giving the link.
3. **Render**: `open_render(resolution, fps, "mp4", "h264")`, the range, `start_render`,
   `wait_for_render` (it returns the file). Then checked with ffprobe: length, size, an audio track,
   not black (`stov_e2e.probe`, `video_frame`).

**Unattended on the Mini**: yes as the e2e tests run now: over `ssh remotelabmacmini`, under
`caffeinate -dimsu` (the Mini sleeps after a minute: a film died with "window on no display"), with
you logged in at the Mini's console (Electron opens real windows; it doesn't need the screen unlocked
as filming does, but I'll confirm that on the first test render). Port 6543 must be free: SToV-Pro
can't be open on the Mini at the same time. Disk: a 1080p h264 render is small; watch `df` for 4K
ProRes.

**Shorts vs widescreen**
| | Widescreen | Short |
|---|---|---|
| Page | 1920x1080 (16:9) | 1080x1920 (9:16) |
| Length | any | up to 3 minutes |
| End card | LIKE & SUBSCRIBE above; the code left, logo and text right | LIKE & SUBSCRIBE, the code, logo and text stacked, clear of YouTube's buttons (bottom quarter, right edge) |
| Banner | lower left | near the top |
| Corner globe | top right | top left |
| Description link | clickable | not clickable in Shorts: the QR code carries it, and a pinned comment can |

A visual on a 9:16 page: its graph has its own `screen_width/height`; the clip fills the width and is
centred (or covers the page: question 2). The Render dialog only offers 16:9 sizes (`render.ejs:291`:
1080p, 1440p, 4K); whether those follow a 9:16 page (as a scale) or a vertical size has to be added is
the first thing the build checks.

### 3.4 Draft
`release.py draft` writes `youtube.md` (and the manifest's `youtube`):

```
# Title (up to 100 characters)
Bass Rings — a music-reactive visual for SToV Pro Live

# Description
<two lines about it>

Add it to SToV Pro Live: https://soundtovision.com/v/bass-rings
(or scan the QR code in the video)

Made with Sound to Vision: https://soundtovision.com
#soundtovision #musicvisualizer

# Tags (comma separated, 500 characters in all)
music visualizer, audio reactive, sound to vision, ...

# Privacy: private
```

Written by the session from the manifest, `release.txt` and your earlier `youtube_*.md` notes here
(their style), with the link always in it: the upload step refuses a description without it.

### 3.5 Review (the stop)
The session stops after `draft` and tells you the file: `stov-releases/<release>/youtube.md` (open it
on the MacBook through the mount), with the rendered video's path to watch. You edit it, then say
**go** in the chat. `release.py approve` then reads `youtube.md` again, checks it (title length, the
link present, tags' length), stores it in the manifest and its SHA-256 as `approved_sha256`. `upload`
refuses unless the file is unchanged since approval, so nothing goes up that you haven't seen. The
session never approves without your go in the chat.

### 3.6 Upload (YouTube Data API v3)
`live/youtube.py` (plain `urllib`, no Google libraries):

- **OAuth client**: you create a Google Cloud project, enable *YouTube Data API v3*, make an OAuth
  client of type *Desktop app*, and save its JSON as `~/.config/stov-release/client_secret.json` on
  the Mini. The consent screen in *Testing* with you as a test user works, but Google expires a test
  app's refresh tokens after 7 days; *In production* (unverified, for your own use) keeps them.
- **Sign in once**: `python3 live/youtube.py signin` prints a Google address you open on the
  Mini (a loopback redirect to `127.0.0.1`, PKCE), you choose the channel and allow. Scope:
  **`https://www.googleapis.com/auth/youtube.upload` only**. The refresh token is written to
  `~/.config/stov-release/youtube_token.json` (mode 600), never printed, never in chat or git.
- **Upload**: `videos.insert?uploadType=resumable&part=snippet,status`: the session URL is kept in
  the manifest, so a dropped upload resumes (`PUT` with `Content-Range: bytes */<size>` to ask where it
  got to). `snippet`: title, description, tags, `categoryId` 1 (Film & Animation, your choice),
  `status.privacyStatus: private`, `selfDeclaredMadeForKids: false`, `containsSyntheticMedia: false`.
  The video id and `https://youtu.be/<id>` go into the manifest.
- **Quota**: 10,000 units a day per project by default; an upload (`videos.insert`) costs about 1,600:
  about 6 uploads a day (I'll check the current figure in the console's Quotas page when you set it up).
- **Unverified projects**: Google locks videos uploaded through an API project that hasn't passed its
  audit (created after July 2020) as **private**, and they can't be made public, even in Studio, until
  the project passes the *YouTube API Services audit* (a form; Google reviews it). So: upload private
  always; publish in Studio once you're happy. Until the audit passes, the first upload will tell us
  whether it's locked; if so, the fallback is that you upload in Studio by hand with the approved
  `youtube.md`, and give me the address for step 7.
- Thumbnails (`thumbnails.set`) need the `youtube` scope too, so they're left to Studio.

### 3.7 Link
`python3 live/publish.py video v|p <code> --url https://youtu.be/<id> --title "<title>"`, then the
link page is checked (publish.py does). Done once the video is public? A link to a private video
shows "unavailable" on the page: so `link` waits until you say it's public (or you say set it anyway).

## 4. Where the code goes (built)

| What | Where |
|---|---|
| Steps, manifest, drafts, review | web repo `live/release.py` (built in `live/`: no new folder) |
| YouTube sign-in and upload | web repo `live/youtube.py` |
| QR code (moved out of `wrap_visual.py`), the end card's | web repo `live/qr.py` |
| End card and banner | web repo `live/end_card.py` (built) |
| Sets: several visuals on a phone in one short video | web repo `live/release_set.py`, `live/phone.png` |
| A project's `<code>.json` | in `release.py` (and `publish.py` keeps checking it) |
| Render driver | soundtovision-pro `tools/release_render.py`, with the app start-up shared with the tests as `tests/e2e/app_session.py` |
| Tests | web repo `tests/test_release.py` (manifest, steps rerun, approve, upload against a stand-in server); soundtovision-pro `tests/e2e/test_release_render.py` (a short visual and a short project rendered with the end card, the QR decoded from a frame) |
| Docs | `live/release.py`'s docstring; a paragraph in `live/visuals/README.md` and `live/projects/README.md` |
| Secrets | `~/.config/stov-release/` on the Mini only (client secret, refresh token) |

## 5. Build order (each step tested before the next; I ask before committing, and push after)

1. `live/qr.py` + the end card's QR code; `release.py` with the manifest, `wrap` (visual and project) and
   `status`; tests. Nothing external.
2. `publish` through `release.py` (`--dry-run` first; a real publish only when you say).
3. `release_render.py`: a short test render of a visual and of a project, widescreen and Short; the
   QR read back from a frame.
4. `draft`, `approve` and the review stop.
5. `youtube.py`: sign-in (you), then one private test upload when you say.
6. `link`, then one whole release end to end.

## 6. Brand identity: suggestions

The aim (yours): every Short and video recognisably Sound to Vision, scanned or not.

1. **The same open** (chosen: the corner globe, built): the first second matters most on Shorts, so
   no intro; instead the banner early (4 s) and a small white globe in one corner for the whole video
   (40% opaque), as TV channels do. The globe is already the QR code's centre and the end card's logo.
2. **The same end**: the end card always 5 s, the same layout and words; a short sound at its start
   (a "sound logo", 1–2 s, the same every time) would make it recognisable with eyes closed. It would
   be mixed over the design's music, so you'd choose or make it.
3. **The same words**: titles in one form, e.g. `Bass Rings · music-reactive visual | Sound to Vision`,
   and the same first line and hashtags in every description (`#soundtovision` first); the draft step
   writes them so.
4. **A series**: Shorts in a playlist ("SToV visuals"), numbered (`#12`) on the end card and in the
   title, so each one points at the others; a Short can link one related video (Studio) – the
   widescreen version of the same design.
5. **Widescreen end screens**: YouTube lets a widescreen video (not a Short) end with clickable
   Subscribe and next-video buttons (Studio, the last 5–20 s). They go over the picture, so the
   widescreen card could leave them room (the code and text kept to the left half) if you'd use them.
6. **A pinned comment** with the link (clickable, unlike a Short's description): the API needs the
   wider `youtube.force-ssl` scope for that, so I'd leave it to you in Studio unless you want it.
7. **The channel's own watermark** (Studio, Branding): YouTube shows it over every widescreen video with
   a Subscribe button when clicked; the globe would do. Not shown on Shorts.
8. **Colours**: white on black with the one red, always; the designs bring their own colour, so the
   branding stays monochrome and the same.

## 7. Running a release (as built)

On the Mini, in the web repo, with SToV-Pro closed (port 6543) and you logged in at the Mini's console:

```bash
cd ~/Documents/xprojects/soundtovision
PY=../soundtovision-pro/.venv/bin/python          # (it has segno, Playwright and pytest)
$PY live/release.py ~/Documents/stov-releases/<release>            # wrap, render, draft; stops for you
$PY live/release.py ~/Documents/stov-releases/<release> approve    # after you've watched it and edited youtube.md
$PY live/release.py ~/Documents/stov-releases/<release> publish    # (publish --dry-run first, if you like)
$PY live/release.py ~/Documents/stov-releases/<release> upload     # private
$PY live/release.py ~/Documents/stov-releases/<release> link       # once you've made it public in Studio
$PY live/release.py ~/Documents/stov-releases/<release> status
```

A render takes about 20 s for a short design (a 30 s project: 25 s) and runs under `caffeinate`. Its log
is `out/render.log` and the app's `out/render-app.log`; `out/render.json` says what was checked.
`--redo <step>` does one again; a new render or draft needs approving again.

**Google Cloud setup (once, about 10 minutes, free; no billing account needed):**
1. console.cloud.google.com, the project list, **New project**: e.g. "SToV releases".
2. **APIs & Services, Library**: "YouTube Data API v3", **Enable**.
3. **Google Auth Platform** (the OAuth consent screen), **Get started**: app name "SToV releases", your
   support email, audience **External**, your contact email. Then **Audience, Publish app** (In
   production: a Testing app's sign-in expires after 7 days). It stays unverified: that's fine for your
   own use (the sign-in shows "Google hasn't verified this app": Advanced, then continue).
   **Data Access, Add or remove scopes**: only `.../auth/youtube.upload`.
4. **Clients, Create client**: type **Desktop app**, any name, Create, **Download JSON**.
5. On the Mini: save it as `~/.config/stov-release/client_secret.json`
   (`mkdir -p ~/.config/stov-release && chmod 700 ~/.config/stov-release`).
6. Sign in, at the Mini (or over Screen Sharing: the sign-in comes back to the Mini's own browser):
   `$PY live/youtube.py signin`, choose the account that owns **odlogo** (and the odlogo channel, if
   it asks), allow uploading. `$PY live/youtube.py status` says it's signed in. The token never leaves
   the Mini and isn't printed.
7. Later, to publish uploads directly: the *YouTube API Services Audit and Quota Extension Form*
   (until it passes, API uploads stay private: make them public in Studio, which works only after the
   audit; until then, upload by hand in Studio with the approved `youtube.md`, and `link` with its
   address set in `release.json`'s `youtube.url`).

**Instagram (the `reel` and `instagram` steps, after YouTube's; they need the review and publish only):**

```bash
$PY live/release.py ~/Documents/stov-releases/<release> reel        # the cut asking LIKE & FOLLOW, and instagram.md
$PY live/release.py ~/Documents/stov-releases/<release> instagram   # posts it: PUBLIC AT ONCE
```

`reel` renders `out/<code>-reel.mp4` (the same video, LIKE & FOLLOW on the banner and end card, its sound
AAC 48 kHz and its moov atom first, as Instagram asks) and writes `instagram.md`, the caption (no
clickable links on Instagram: "link in bio" for the app, and the visual's address; written once, so your edits
stay). `instagram` puts the reel on the site at `live/reels/<code>.mp4` (Instagram fetches it from a
public address) and posts it through Meta's API (`live/instagram.py`, v27.0): a container, processed,
published. There's no private stage: watch the reel first. A run cut short goes on from its container.
The token says which API: a **Unified login** token (newer apps; graph.facebook.com, the account found
with `me/assigned_instagram_accounts`) or an **Instagram login** one (older apps; graph.instagram.com).

**Meta setup (once, free), as done 2026-12-18:**
1. The Instagram account a **Business** or **Creator** one.
2. developers.facebook.com (it needs a Facebook login; Business Settings' "Connect an app ID" only links
   apps), **Create app**, use case **Manage messaging & content on Instagram**, in your business
   portfolio.
3. **Use cases, Customize, API setup with Unified login** (new apps no longer offer "with Instagram
   login"; avoid "with Facebook login", which needs a Page). Add your Instagram account (it must be in the
   business portfolio), with `instagram_basic` and `instagram_content_publish`.
4. Generate the token (choose one that never expires, if offered).
5. On the Mini: `$PY live/instagram.py save-token` and paste it (it isn't shown or printed; it's checked
   with Meta and kept in `~/.config/stov-release/instagram_token.json`, mode 600). If the token reaches
   several accounts, `save-token <username>`. `$PY live/instagram.py status` says for which account.
6. An Instagram-login token lasts 60 days and is renewed by use; a Unified-login one lasts as its
   configuration said. Posting is limited to 100 reels a day.

**Sets, the way to Instagram since 2026-12-22** (`live/release_set.py`): single visuals are too specific there, so
up to four, each released already, go in one 28 s video. A release folder with only a `release.txt`:

```
name: New Year Countdowns
set: digitalCountdown, flapBoardCountdown, watchCountdown, drammaticCountdown
about: New Year's countdowns on your iPhone, moving to your music. ...
lines: New Year's countdowns | on your iPhone
settings: Start number = 20, Duration s = 20
```

`set` names the visuals' release folders (2 to 4, tall ones). Four lines of text, 5 s each, each with another
visual playing on the phone; then each one's QR code, name and link for 2 s. `lines` replaces the first lines
(up to three, 52 characters each, `|` breaks one); the last says where the app is: "link in bio" on Instagram,
soundtovision.com/app (the App Store page) on YouTube. `start: 5` begins 5 s into the song, for a visual that
opens slowly. `settings` changes the visuals' own settings for this video only: countdowns all from 20 count
on from one to the next. The steps and commands are the same, with nothing to `publish`: SToV-Pro renders each
visual alone once (`out/plain/`, about 30 s each, kept while nothing about it changes), and ffmpeg joins them
for YouTube and again for the reel. The wording everywhere is for DJs, musicians and parties, not "reactive
asset", and Instagram captions have five hashtags.

**On a schedule** (`live/release_queue.py`): `~/Documents/stov-releases/instagram-queue.txt` has a line a
reel, `2026-12-19 18:00  constellation` (a line is the approval to post it then, public at once; `#` it
out to hold it back; the nine single reels left on 2026-12-22 are held, condensed into two sets). A launchd job (`com.soundtovision.instagram-queue`, `release_queue.py install`)
runs `release_queue.py run` at 18:00 each day, or on waking if the Mini slept through it: it posts the
earliest due reel not yet posted, one a run, logged to `instagram-queue.log`. `release_queue.py show`
lists the queue. macOS keeps background jobs out of ~/Documents, and Full Disk Access for Python didn't
let it in (Xcode's Python, by path or as Python.app), so the job opens a small applet,
`~/.config/stov-release/SToV Instagram Queue.app` (built by `install`, no Dock icon), which runs the queue;
macOS asked once to let it into Documents. Rebuilding it (only when its command changes) loses that.

**The YouTube playlist** (`playlist`, after `upload`; `live/youtube.py`): the video added to the channel's
"Sound To Vision" playlist, and a reactive visual's to "Reactive Visuals" too (found by name;
`STOV_YOUTUBE_PLAYLIST` and `STOV_YOUTUBE_VISUALS_PLAYLIST` say others), once each. A visual's
description has the "About Reactive Visuals" text (`ABOUT_VISUALS` in `live/release.py`). It needs the
`youtube` permission rather than `youtube.upload` alone, so the sign-in was redone on 2026-12-18; an
upload-only sign-in still uploads, and `playlist` says to sign in again. The nine releases so far were
added then, in release order.

**The playlist on the link pages:** every visual's page (`v.php`) links to the Reactive Visuals playlist, from
the template, so a deployment covers them all and nothing is run per release. `link` (a page naming its own
video) is optional since 2026-12-19: only when named, and nothing waits for it.

**Found while building:**
- The Mini needs `STOV_NATIVE_DIR` for the native renderer (main.js's default is the MacBook's mount):
  `release_render.py` sets it to `~/Documents/xprojects/node_stov_swift` when it's there.
- SToV draws a PNG's own part-clear white too bright (it blends as if premultiplied): the globe at 40%
  came out solid white. The globe is now drawn solid and faded by its clip's alpha. Your own pictures
  with soft white edges or glows would show the same (a renderer fix: follow-up).
- The lower-left banner covers a project's own lower titles for its 6 seconds (seen on the promo).
- SToV-Pro's checkout has no `public/dist/app.js` (the built editor): the render builds the editor from
  the web repo's `scripts/`, as the tests do, so it renders with the web repo's current code.

## Questions

1. ~~Release folder~~: made, `~/Documents/stov-releases/`.
2. **A visual's video**: what music (your own songs in the folder, or demo tracks, or both), and how
   long? On a Short, does the visual fill the width (centred) or cover the page (cropped)?
3. **The end card and banner**: 5 s for the card, over black after the design ends (not over its last
   seconds)? The banner from 4 s for 6 s, or more than once (e.g. again halfway)? Any more of
   section 6 (a sound logo, numbering, room for end screens)? The corner globe is in.
4. ~~Python package~~: done, `segno` is in `soundtovision-pro/.venv` on the Mini.
5. **Render settings by default**: 1080p 30 fps h264 for both? Or 4K for widescreen?
6. **YouTube**: the channel is **odlogo**, category **Film & Animation** (1). You have a Google Cloud
   account: for step 5 you'll make a project there (e.g. "SToV releases"), enable YouTube Data API v3,
   set up its OAuth consent screen (External, In production, only the `youtube.upload` scope) and a
   Desktop OAuth client, and save the client's JSON on the Mini; I'll write the exact clicks when we get
   there. Shall I prepare the API audit form's answers too (so uploads can be made public)?
7. **Upload and publish**: always private and you publish in Studio, then `link` runs once you say it's
   public. OK?
8. ~~Code locations~~: built where proposed (`live/release.py`, `qr.py`, `end_card.py`, `youtube.py` in the
   web repo; `tools/release_render.py` in soundtovision-pro).
9. ~~Commit step 1~~: done (0b87f199).
