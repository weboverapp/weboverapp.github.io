# WebOver

A replacement for `HtmlWindowsOverlay.exe` built on the modern **WebView2** engine (Microsoft Edge / Chromium, updated together with Windows).

- A transparent full-screen window over your game; clicks pass through.
- A local server at `http://localhost:{port}/` serves the program's own pages `webover.html` and `reward-animations.js` (they live next to the exe; other files in the program folder — tokens, settings — are never exposed) and the `Content` folder.
- `Content` holds only your files: `videos/`, `images/`, `sounds/`, `web/`, `scripts/`. Rewards take videos from `videos`, images and gifs from `images`, sounds from `sounds`; lists and `rewards.json` store file names only — the program adds the folder by file type.
- Several layers: local html files and external URLs (see `data\overlay.json`).
- Audio/video autoplay without a click.
- `console.log` and JS errors of all pages are written to `data\overlay.log`.

## Program folder
- Next to the exe: the program itself (`WebOver.exe`, `webover.html`, `reward-animations.js`, `overlay-scripts.js`, `script-host.html`, `gsap.min.js`, `widget-board.html`, `player-control.html`, `now-playing.html`) and your `Content` folder.
- **`data`** — everything the program creates: `overlay.json` (layers, ports, screen; created with defaults on the first start), `settings.json` (language, cache settings), `widgets.json`, `rewards.json`, `scripts.json`, `twitch_token.dat`, `overlay.log`, the browser data `WebView2Data` (website sign-ins, cookies, cache; older versions also had `WebView2Data-Stream` — it is deleted automatically), and `lang` (your own translation fixes, if any).
- **Reset:** close WebOver and delete (or empty) the `data` folder — the next start is like the very first one. `Content` isn't touched.
- Files of older versions that lay next to the exe are moved into `data` automatically on the first start.

## Layer size and position
A layer in `data\overlay.json` can be a string (full screen) or an object:
```
{ "url": "https://...", "right": 40, "top": 40, "width": 800, "height": 600, "zoom": 0.8 }
```
`left/top/right/bottom/width/height` — numbers (pixels) or CSS strings (`"50%"`, `"calc(50% - 400px)"`); `zoom` — scale.
The page treats this frame as its screen: anything centered ends up in the middle of the frame.

## Running
`WebOver.exe` (needs the .NET 8 Desktop Runtime and the WebView2 Runtime — Windows 11 has it). Only one copy runs at a time — starting it again quietly exits.

**One port for everything.** On the first start the program picks a random free port (20000–29999) once and saves it as `port` in `data\overlay.json`; from then on every widget, board, program page, API and the stream audio WebSocket is served only on it (`http://localhost:{port}/…`), so addresses in OBS never change. The only other ports are the short-lived sign-in callbacks: Twitch `localhost:17563` (fixed by the registered Twitch app) and Spotify `127.0.0.1:17564` by default (Spotify requires a loopback IP, which the main server can't take without admin rights); they listen only while you sign in.

Options (same as the old exe): `--port N` (this run only), `--screen-device-name \.\DISPLAY2`, `--config path.json`, `list-screens`, `--settings` (open the Settings window right away).

## Tray (right-click)
**Settings** (or double-click the icon) — the settings window; the close button/Esc closes only the window, the overlay keeps running in the tray.
Reload layers · Screen · DevTools (per layer) · open Content / the data folder / overlay.json / overlay.log · Restart · Exit.

## Settings window
One window with tabs: **Settings**, **Widgets**, **Docks**, **Rewards**, **Scripts**, **Player**, **Simchat**. It opens on the Settings tab (later — on the last tab you had open while the program runs).
Esc closes the window unless the cursor is in a text field. It's a normal window (not "always on top"): the overlay and widgets are drawn above it, but they're click-through.

### Settings tab
General program settings.
- **Integrations** — connection plates, with the current state to the right of each:
  - **Streamer.bot** — colored when connected to its WebSocket server, gray otherwise. WebOver doesn't log in: optional authentication is fine, only "enforced" authentication makes Streamer.bot refuse requests (the status says so), outlined while searching. The address is found automatically: the last working one and `127.0.0.1:8080`, then `127.0.0.1:8888`, then the TCP ports a running `Streamer.bot.exe` listens on (each is checked to really be Streamer.bot). The found address is saved in `data\rewards.json`. Gray plate — click to enter the address manually (or go back to **Auto-detect**); right-click — the same dialog at any time. Reconnects every 3 s. Board widgets, `PlayerControl.html` and `CameraSet.html` take the address from `api/streamerbot` (unless `?host=&port=` is given in their URL).
  - **Twitch** — colored when signed in. Click — the Twitch "Authorize" page opens in the browser; after you confirm, Twitch returns to `http://localhost:17563/twitch/callback` and the program takes the token. All Twitch scopes for your own channel are requested — chat, rewards, clips, polls, predictions, moderation, etc. (the list is in `TwitchAuth.Scopes`), except `channel:read:stream_key` and `user:read:email`. Only `channel:read:redemptions channel:manage:redemptions` are required; if the token lacks anything, the log lists it — sign out and sign in again. No dialogs in the program. Right-click — sign out. Errors show as a tooltip next to the plate.
  - **Twitch through Streamer.bot** — without the own sign-in WebOver takes Twitch events from Streamer.bot (when its Twitch account is connected): it subscribes to `Twitch.RewardRedemption`, `Twitch.ChatMessage` and `Twitch.Raid` and turns them into the EventSub shape, so reward animations, chat / commands for scripts and raids work the same; raiders' names come from `GetActiveViewers`. The Twitch plate status says so. Streamer.bot never hands out its Twitch token, so what needs the own sign-in: the channel's reward list on the Rewards tab, creating / changing / turning rewards on and off (script rewards, group on/off). When WebOver is signed in itself, events come straight from Twitch and the relayed copies are skipped (no duplicates).
  - **YouTube**, **Kick** — placeholders, no integration yet; a click only toggles the plate between gray and the brand color (red / green) to preview the look.
  - **OBS Studio** — a connection to obs-websocket v5 (built into OBS 28+, default port 4455); white when connected (the status shows the OBS and obs-websocket versions). Auto mode reads OBS's own websocket settings — `plugin_config\obs-websocket\config.json` next to a running portable OBS (`portable_mode.txt` in its folder) or in `%APPDATA%\obs-studio\` — so the port, "server enabled" and the password come from OBS itself. Gray plate — click (or right-click any time) for host / port / password; the typed password is stored DPAPI-encrypted in `data\settings.json`. The status tells when OBS isn't running, its WebSocket server is off, or the password is wrong. Reconnects every 3 s.
  - **Spotify** — green when connected. Gray plate — click: a two-step dialog. 1) **Open Developer Dashboard** → create an app (any name), add the Redirect URI from the **URI** field (default `http://127.0.0.1:17564/callback`; an existing app, e.g. from Splayer for Streamer.bot, works too — put its Redirect URI into the field), tick "Web API", then paste the app's Client ID and Client secret. 2) **Open Spotify Authorization** → confirm in the browser; the program catches the answer on 127.0.0.1 (no admin rights needed), the dialog closes by itself. All Spotify scopes are requested (`SpotifyAuth.Scopes`); a repeated sign-in goes through without questions. The access token is refreshed automatically before it expires (and on any 401). Credentials and tokens: `data\spotify_token.dat`, DPAPI-encrypted. Right-click / click when connected — app settings, sign out. Spotify requires Premium for apps in development mode.
  - The Twitch app (registered on dev.twitch.tv under the program's old name "HTML Overlay") is already set up; its Client ID is built into the program (`TwitchApp.ClientId` in TwitchAuth.cs; Redirect URL `http://localhost:17563/twitch/callback`) — you don't have to enter anything.
- **Stream Overlay** and **Stream audio** — how to connect the window in OBS (see below) and the state of the stream sound (sources, buffer, empty buffers / drops).
- **Cache** — **Clear Cache** clears the browser cache right away (website sign-ins, cookies and site settings are kept); next to it — the current cache size. **Automatically clear cache older than N days** (on, 30 days by default) — at startup and then once a day removes cache entries that haven't been used for longer than N days; newer cache stays. Settings are saved in `data\settings.json`.
- **Language** — interface language: **Auto** (follows the Windows display language; English if it isn't supported) or one of English, Русский, Українська, Deutsch, Español, Français, Italiano, Polski, Português (Brasil), 日本語. The choice is saved in `data\settings.json`; the Settings window reopens in the new language right away.

### Widgets tab
Separate windows over the screen, each with its own page — like TransparentTwitchChat.
- **"+"** under the list (New Widget) — a new "Widget" window (purple frame, transparent background). Move it only by the title bar, resize by the right/bottom edge or the corner.
- The toggle to the right of the name turns the widget on/off. A disabled widget isn't shown in the overlay and its page is closed (no sound, no background work); turning it back on reloads the page; widgets that are off at startup don't load until you turn them on. A disabled widget's settings are unavailable, except Delete.
- Click a name on the left — the widget's settings on the right; double-click — rename (Enter saves, Esc cancels).
- By default the name comes from the page title after you enter a URL (for example, "YouTube"); a page without a title gets the site name. A widget renamed by hand keeps its name.
- **URL** — the widget's address (applied on Enter or when leaving the field). A file name from `Content` opens from the local server; an address without `https://` gets it added.
  You can also drag into the field a widget from the **Widgets** list on the right (the same list of `Content\widgets` files as in Docks; double-click a widget there to set it right away) or a file from Explorer: a file inside `Content` is kept as a relative path (`widgets/x.html`, served by the local server), any other file — as its full path.
- **CSS** — page style, applied right away. Default: `body { background-color: rgba(0, 0, 0, 0); }`.
- **clickthrough** (on by default) — clicks pass through the widget, you can't interact with it. Off — you can use the widget page with the mouse and keyboard (buttons, scrolling, text fields).
- **hideborder** — hide the frame and the title bar (the widget can't be moved or resized then).
- **Show in Stream Overlay** (on by default) — the widget page is drawn in the Stream Overlay window (captured by OBS) and its sound goes on stream, see below. Off — only you see and hear the widget. Switching reloads the widget page.
- **Delete** — delete the selected widget (with confirmation).
- Everything is saved in `data\widgets.json` and restored on startup.

### Docks tab
Widget docks — a replacement for the old WidgetBoard.html: several small widgets (html pages) on one dark board (dock). New docks are named Dock 1, Dock 2, …
- Docks on the left. **"+"** under the list (New Dock) — a new dock; double-click — rename; right-click — **Show as widget** (creates a WebOver widget with this board: clickable, not on stream), **Copy URL**, **Delete**.
- On the right — the board editor (the program page `widget-board.html`, next to the exe):
  - the dark board: widgets snap to a 10 px grid; move a widget by the purple bar above it, resize by the corner, **×** removes it; the board itself is resized by its bottom-right corner (the size is shown under it);
  - **Widgets** frame — all `.html` files from `Content\widgets` (subfolders too), read automatically: no manifest. Drag one onto the board or double-click it. ⟳ (or switching to the tab) rereads the folder;
  - **+ URL widget** — add any address (`https://…`; without a scheme `https://` is added) or a file from Content (`widgets/x.html`);
  - **Copy URL** — the board's address for an OBS dock / Browser Source.
- The dock page: `http://localhost:{port}/widget-board.html?board=ID` — widgets only; changes made in the editor show up there within ~1.5 s without reloading the widgets.
  The dock is scaled to fit the window keeping its proportions (a 160×100 dock fills a 1920×1080 window by height) and centered; the margins take the dock color.
  URL options: `&fit=0` — no scaling (100%); `&halign=left|center|right`, `&valign=top|center|bottom` — alignment (default — center).
- Boards are saved in `data\boards.json` (API: `GET/PUT api/boards/{id}`, `GET api/widget-files`; PUT only from the program's own pages).

### Scripts tab
Four frames — **Overlay** (your screen only), **Overlay+Stream** (your screen and on stream: runs in the Stream Overlay), **Stream** (on stream only: viewers see and hear it, you don't see it), **Unused Scripts** (off). Scripts (`.js`) from `Content\scripts` are dragged between them with the mouse; new ones show up in Unused Scripts. The layout is saved in `data\scripts.json` and applies right away, without a restart. A `scripts.json` from an older version (with only "Stream Overlay" and "Overlay") is upgraded once: its Stream Overlay scripts go to **Overlay+Stream** — they keep working as before.
- Each script runs in its own transparent full-screen iframe (`script-host.html`, a program page) inside the rewards page of the chosen overlay. Script errors and `console.log` go to `data\overlay.log`.
- A script gets: `window.gsap` (GSAP, no internet needed); `window.overlay.on('chat', chat => …)` — `{ user, login, userId, color, text, emotes: [{ id, name, url }], badges, raw }`; `window.overlay.on('reward', event => …)`; `window.overlay.target` — `'stream'` (viewers see it) or `'overlay'`; `window.overlay.streamOnly` — `true` for **Stream** scripts (on stream only).
- Saving progress: `await overlay.storage.load()` returns the script's save file `Content\scripts\{script name}.prog.json` (`null` if there is none yet); `await overlay.storage.save(obj)` writes it (`true` — saved). The program writes a `.tmp` file first and then replaces the old one, so a crash never leaves half a file. Up to 1 MB, valid JSON only; only the program's own pages can write.
- Compatibility with scripts written for Streamer.bot: `window.client.on('Twitch.ChatMessage', ({ data }) => …)` (`data.text`, `data.user`, `data.emotes[].imageUrl`) and `'Twitch.RewardRedemption'` (`data.reward.title`, `data.user_name`). Streamer.bot itself isn't needed.
- The program gets chat straight from Twitch (EventSub `channel.chat.message`), which needs the `user:read:chat` scope. Without it rewards still work, but scripts get no chat (the log says so).

## Stream Overlay (what viewers see)
A separate transparent window "WebOver — Stream" over the whole overlay screen, above the game, click-through.
Widgets with **Show in Stream Overlay** draw their page into it — at the same spot on screen. A widget has a single browser:
the page isn't duplicated, the sound doesn't double, viewers see exactly what you see. The widget's frame and title bar don't go into this window.
The widget's own window stays (empty) — mouse input goes through it when clickthrough is off.

How it works: the Stream Overlay itself is on your screen (title "WebOver — Stream (screen)"), and OBS captures another window,
"WebOver — Stream": same screen and size, fully transparent on screen (you never see it), with a live mirror of the Stream Overlay
plus the **Stream** (stream-only) scripts under it. So viewers get everything you see in the Stream Overlay, plus the stream-only scripts.
Stream-only scripts are always under widgets, rewards and Overlay+Stream scripts (the mirror is drawn above them).

OBS → Sources → **Window Capture**: window `[WebOver.exe]: WebOver — Stream`, capture method **Windows 10 (1903 and up)** (WGC),
window match priority "Window title must match". There's a hint on the Settings tab too. The window title isn't translated, so OBS always finds it.
Rewards too: the rewards page is open twice — once drawn in the Stream Overlay (its sound goes on stream) and as the regular `webover.html` layer (your screen only). A group's **show in Stream Overlay** checkbox (on by default) picks where it plays. Other layers from `overlay.json` don't go into this window.
Check **Capture Audio** in Window Capture — that's how the sound of "to stream" widgets gets into OBS (see below).

### Player tab
Three spoiler sections: `[checkbox] ▸ Title`. A click on the title (or the arrow) opens / closes the section — only you open it, every section starts closed; the checkbox turns the feature on / off, and switching it off also closes the section (a switched-off section can't be opened). Settings: `data\player.json`.
- **Now Playing widget** — while on, the program reads Windows "Now Playing" (SMTC, any player) and serves it at `http://localhost:{port}/NowPlaying/` (page `now-playing.html`): cover, artist, track, volume %. Settings: show cover, show volume, hide when nothing plays, artist / track font (family, size, bold, italic, AA — all capitals, the left-pointing lightning bolt — autoscroll, color), corner rounding 0–100 % (100 % = half of the short side, the height; default 33 %). The widget fills the browser source — set any size in OBS. Autoscroll (separately for the artist and the track): a line that doesn't fit is shown cut for 2 s, slides left until its end shows, waits 2 s and slides back — and again; it restarts when the text, font or size changes. Live preview; changes reach open widgets within half a second. Volume: Spotify — from the Spotify API (when connected), other players — their session in the Windows volume mixer (when Windows reports one). SMTC is read with raw WinRT calls (`Smtc.cs`), no extra runtime.
- **Spotify control** — available when Spotify is connected (otherwise the section is gray and the connect hint stands above it). The Spotify control widget: previous, play/pause, next, volume slider, heart (add to / remove from Liked Songs). Drag the element chips left/right to change their order; click a chip to turn the element on / off (switched-off chips are dimmed and the widget doesn't show them). **Logarithmic volume** — the same curve as Splayer for Streamer.bot. **Smooth volume** (on by default) — volume changes from the slider, commands and rewards go as a fade of the chosen duration (0–2000 ms, default 1500) in 120 ms steps, since Spotify has no fade of its own; a newer change stops the fade in progress and continues from the volume actually reached, sends are serialized so a stale step can't land after a newer one, and each send has a 5 s timeout so one hung request can't block the volume. Live preview (works for real) and **Copy widget URL**: `http://localhost:{port}/SpotifyControl/` (page `player-control.html` next to the exe). No connection (Spotify not signed in, WebOver not reachable) — everything turns gray and inactive. With no active device, Play starts the last / first available one.
- **YouTube** (the second service in the ‹ › switcher: Spotify, YouTube, YouTube Music, Yandex Music, VK Music) — WebOver's own youtube.com window in the shared Edge profile (like YouTube Music and VK Music; shortcut "YouTube (WebOver)"). It plays every video, including those YouTube Music refuses with "Video unavailable". Requests go to YouTube's own queue ("Add to queue") right after the current video and earlier requests — while a mix or playlist plays YouTube turns it into a queue and WebOver moves the request up; nothing playing — the video starts at once. Search is YouTube's video search (live streams skipped); youtube.com / youtu.be / music.youtube.com links are read by their video id; volume is YouTube's slider, the heart is the like button; playlists ("Save to playlist") need the account signed in in the window.
- **Song requests** — available when Spotify is connected. Rows **SongRequest / Next Song / Volume Up / Volume Down** (±5%): a channel points reward (pick one, or **+ Create a new reward…** — created on Twitch, SongRequest asks the viewer for text) and chat commands, comma-separated (`!sr, !songrequest`). SongRequest takes the text after the command or the reward's text — "artist song" or a Spotify track link — finds the track, adds it to the queue and, with **Also add requested songs to a playlist**, to the chosen playlist (or the one playing now). **Parse links** (experimental, off by default): a link from another service is turned into "artist song" and searched on Spotify — YouTube / YouTube Music through oEmbed (a video link ignores its `&list=…`; a playlist-only link searches the playlist title without the year and words like "Full Soundtrack"), SoundCloud through oEmbed, Yandex Music (`music.yandex.ru|com/…/track/ID`) through its public API, then the page title, VK / VK Video (`vk.com`, `vk.ru`, `vkvideo.ru`, also `…?z=video-1_2` search links) through the page title (`LinkParser.cs`). Yandex Music is region-blocked in some countries (HTTP 451), and VK answers automated requests with an anti-bot page, so VK links usually can't be read — the viewer gets a reply asking for the artist and song name. **Limit song length** (off by default, 10 minutes; 1–600): a found track longer than that isn't queued and the viewer gets a reply with its length and the limit; the length comes from the service (Spotify, Yandex Music, VK; YouTube Music from the search result or, for a link, YouTube's player data), and a track whose length is unknown is let through (a line in `data\overlay.log`). **Test Request** (field + paper-plane button, or Enter): runs a song request as if a viewer sent it — link parsing, search, the length limit, queue / playlist all apply and the song really goes to the queue — but the answer shows under the field (green — queued, red — refused) instead of going to chat; it works with song requests turned off. The answer goes to chat (Twitch directly with `user:write:chat`, otherwise through Streamer.bot). Rewards and chat come from Twitch EventSub or through Streamer.bot, like everything else.
- API for the pages: `GET api/player/control`, `POST api/player/control/{play|next|prev|like|volume?value=N}` (only from the program's own pages), `GET api/nowplaying`, `GET api/nowplaying/cover`.

### Simchat tab
A chat simulator for testing scripts without a stream. The simulation (chat stream, virtual viewers, simulated date) keeps running while the Settings window is open, also on other tabs; closing the window stops it, removes the virtual viewers and gives scripts the real date back.
- Viewer name and badge, the message field, then the platform — **Twitch / YouTube / Kick** (only one is active; the choice is saved in `data\simchat.json`) — and the send arrow (or Enter).
- Icon buttons: **+1** — a random viewer writes, **+10** — ten viewers, the parachute — a fake raid, the quote bubble — the chat stream (pale — off, purple — on), the trash can — remove the virtual viewers.
- **!c** / the speech bubble — edit the commands / messages pools; the slider between them — the share of messages vs commands. **Interval** — the chat stream speed.
- **Date** — the date scripts see; applied on Enter or when the field loses focus.
- Scripts get the message as a normal chat message with `chat.simulated = true` and `chat.platform` (`twitch` / `youtube` / `kick`); `window.client` gets `Twitch.ChatMessage`, `YouTube.Message` or `Kick.ChatMessage`.
- **Streamer.bot**: its API can't inject an incoming chat message, so every simulated message is sent to a helper action **WebOver Simchat** (DoAction). **Copy the helper action code** under the date copies its C#; the setup steps are in the code comments (create the action, Execute C# Code, Compile, tick "Precompile on Application Start"). The helper registers custom triggers (Triggers → Custom → **WebOver Simchat**): "Chat message (any platform)", per-platform messages, "Any command" and "Command: &lt;name&gt;" for every Streamer.bot command. Add these triggers to your actions next to their usual chat / command triggers — they get the usual variables (`%user%`, `%message%`, `%rawInput%`, `%input0%`, `%command%`, `%commandSource%`…) plus `%isSimulated%` = True. WebOver matches commands itself (GetCommands, the message starts with the command); a matched command shows in the log as `→ Streamer.bot: !cmd (Name)`.

### Stream Overlay sound
OBS "Capture Audio" in Window Capture hears the sound of the window's process tree, and the WebView2 browser is not part of it for Windows audio capture (even though its processes are started by WebOver.exe); muting the browser would silence any capture of it too. So the sound is taken inside the page:
- all pages run in one browser (`data\WebView2Data`). Into "to stream" widgets and the stream rewards page (every frame, iframes too) the program injects a small script: whatever the page plays — Web Audio and `<audio>` / `<video>` (YouTube included) — goes not to the speakers but over the WebSocket `ws://localhost:{port}/StreamAudio/tap` (the program's one port, with a per-run key) to WebOver.exe;
- WebOver.exe mixes the sources and plays them through the default output device itself: you hear them once, as usual, and OBS hears them in the Window Capture of `WebOver — Stream` with **Capture Audio** checked. Widgets without "Show in Stream Overlay" play as usual and never get into OBS;
- the page sends its sound from an AudioWorklet (the audio thread). Sites like YouTube forbid loading it (Content Security Policy), so for "to stream" pages — and their iframes from other sites — the CSP is bypassed through DevTools (`Page.setBypassCSP`, iframes auto-attached via `Target.setAutoAttach`). The fallback, a ScriptProcessor on the page's main thread, loses bits of sound (clicks) and is used only if that fails;
- each source has a jitter buffer: target 60 ms (at least two chunks), a new page starts with +60 ms (it loads in bursts), running dry adds +30 ms (up to +300 ms), the extra comes back down by 3 ms per second. The buffer is never cut to keep the delay: above the target the sound plays up to 0.5% faster, below it slower (inaudible); only a backlog over 120 ms above the target (a stalled page) is skipped, with a 10 ms fade out / in; after running dry the sound fades in. Statistics (sources, buffer, empty buffers / drops) are on the Settings tab and in `data\overlay.log`;
- not taken to stream (plays only locally, logged): media from other sites without CORS, and live media streams (WebRTC / camera);
- the "WebOver" volume in the Windows volume mixer changes the stream sound too; if OBS also captures Desktop Audio, this sound gets on stream twice;
- the output follows the default device and closes 5 s after the last source goes quiet;
- if the sound lags behind the picture — delay the picture: a **Render Delay** filter on Window Capture.

### Rewards tab
- Groups on the left. **Default Group** is always first and can't be renamed or deleted. **"+"** under the list (New Group) — a new group "Reward Group N"; double-click — rename; **Delete** — delete. The toggle on a group turns it on/off.
- Top right — **Twitch Rewards**: all channel rewards (icon + name); the frame grows with the number of rewards. Only free rewards are here: a reward added to a group disappears from here (a reward lives in only one group) and comes back if you remove it from the group or delete the group. Gray ones are turned off on Twitch. "Refresh" — reload from Twitch.
- Under it — the selected group's frame: toggle · icon · name · cost. Only rewards created by the program have a toggle: it turns the reward on/off on Twitch. Twitch doesn't allow changing the rest — they have no toggle. Rewards turned off on Twitch are gray.
- Next to the group name: a **color square** — the background of the group's new rewards (click — color picker: brightness/saturation square, hue bar, preset colors, a `#RRGGBB` field; applies right away, Enter/click outside closes, Esc restores the color) and **"+"** — create a reward `reward1`, `reward2`… on Twitch (the first free name), cost 1, background — the group color. It shows up in the group right away.
- All rewards in a group look the same. For rewards created by the program, the name and cost change with a **double click** on the field: Enter or leaving the field saves to Twitch, Esc cancels. Twitch doesn't allow changing rewards created in the Twitch dashboard — they're plain text.
- Adding a reward to a group: **drag** the chip from Twitch Rewards into the group frame, or **right-click** the chip → Add to "group" / Add to group ▸ any group. Right-click a row in a group — remove it from the group. For rewards created by the program, the right-click menu (both in the group and in Twitch Rewards) has **Delete reward** — deletes it from Twitch after confirmation and removes it from all groups.
- A reward deleted on Twitch stays in the group crossed out (its name and cost are remembered).
- Under the group frame — the **Animation** spoiler (with **sound** inside; files come from `Content/videos`, `Content/images`, `Content/sounds`, the list is reread when opened):
  - **show in Stream Overlay** (second row, on by default) — the group's animation, sound and text go on stream (the Stream Overlay window with its sound). Off — only on your screen, viewers neither see nor hear it.
  - **video / image / web** — linked buttons (a second click unselects). **web** — an html page from `Content/web` (except `index.html` — that's a gallery for browsing) in a transparent iframe. It gets `?user=&reward=&cost=&input=&color=` in its address (color — the group color) and, when done, sends the parent `postMessage({ webAnimation: 'done' })`; if it doesn't, it's removed after 30 s. Transition, area (fullscreen), sound and text work as with video.
  - **fullscreen** (first row, on by default) — show full screen. Uncheck it and a frame "<group> — animation area" appears on screen, like a widget's: drag by the title bar, resize by the right/bottom edge or the corner; the animation shows in the area under the title bar. The frame is visible only while the Settings window is open on the Rewards tab with this group; it hides during "Test".
  - **video** / **image** — like radio buttons, but a second click unselects (no animation). The chosen option enables its file list: videos (`webm/mp4/mov`) or images (`gif/png/jpg/webp/…`).
  - **image** has a **duration** in ms in the same row (5000 by default). A video plays to the end; images and gifs — for the set time.
  - **transition** — a separate row, works for both video and images: Fade (default), Zoom, Slide up/down/left/right, No animation. A slide leaves the same way it came in (Slide up comes in from the bottom and leaves downward).
  - File lists have checkboxes and are grouped by file type (extension). You can check several: on every reward a **random** one of the checked files is picked (for both animation and sound).
  - **sound** — a button like video/image, but switched on independently of them; a list of audio files (`wav/mp3/ogg/m4a/…`). If the group's sound is on, the video's own sound is muted.
  - **▶ Test** — play the group's animation and sound on the overlay right now, like for a real reward.
  - **text** — an independent button: a window "<group> — text" appears on screen where you type the notification text. Wherever the window is, that's where the text shows (drag by the title bar, resize by the right/bottom edge and the corner). In the title bar: **A− / A+** — font size, **B / I / U** — bold, italic, underline, the square — color; the same with Ctrl+B/I/U, Ctrl+[ and Ctrl+]. By default the text is centered in the window, both horizontally and vertically; line alignment changes with Ctrl+L / Ctrl+E / Ctrl+R. The **?** button next to "text" lists the variables. Variables: `%user%` — who redeemed the reward, `%rewardname%` — reward name, `%cost%` — cost, `%input%` — the viewer's text. The text appears and disappears together with the animation (with the same transition); without an animation it stays for the "ms" from the image row. During "Test", `%user%` is your Twitch login. The window is visible by the same rules as the area frame.
- The program gets reward events **straight from Twitch** (EventSub over WebSocket) while Twitch is signed in (the Twitch plate is colored); the log shows `eventsub: listening for reward redemptions`. Each event is passed to the overlay pages.
- Playback: `reward-animations.js` (next to the exe, loaded by `webover.html`) gets the event from the program, takes the group settings from the program (`/api/rewards`), finds the group by reward ID (or by name) and plays the animation, sound and text.
- Text variables — any field of the Twitch event by name (`%user_login%`, `%reward.prompt%`, `%redeemed_at%`…) and the short ones `%user%`, `%rewardname%`, `%cost%`, `%input%`, `%prompt%`. The **?** button next to "text" lists them. An unknown variable stays in the text as is.
- `data\rewards.json` — groups (on/off, rewards in them), the Streamer.bot address. `data\twitch_token.dat` — Twitch tokens, encrypted with DPAPI (only for this Windows user; don't share the file).

## Version and updates
- WebOver by **chirick86**. Version: `YY.MM.DD` of the release (`<Version>` in `_source/WebOver/WebOver.csproj`), the release tag is `v` + version, for example `v26.12.15`. The version shows in Settings → General → Updates and in `data\overlay.log` at every start.
- Releases: [github.com/weboverapp/weboverapp.github.io/releases](https://github.com/weboverapp/weboverapp.github.io/releases), the download page: [weboverapp.github.io/download.html](https://weboverapp.github.io/download.html) (its source is `weboverapp/`).
- At startup (3 s after the window appears) WebOver asks GitHub for the latest release. If it is newer, WebOver offers to update; the offer lists what's new in that version (the release notes, taken from `CHANGELOG.md`). The same notes for every version are on the download page (weboverapp.github.io/download.html, "What's new"). On "Yes" it copies itself to `%TEMP%\WebOver-update`, starts the copy as the updater and closes. The updater waits for WebOver to exit, downloads `WebOver.zip`, unpacks it into a temporary folder (a broken archive stops here, before anything is replaced), copies it over the program folder and starts the new `WebOver.exe`.
- What the update replaces: every program file. Never touched: `data`. `Content`: new files from the release are added, files you already have are kept.
- The updater log: `data\update.log`. If the update fails, the updater offers to open the releases page and starts whatever WebOver is in the folder.
- Settings → General → Updates: "Check for Updates" right now, and "Check for updates at startup" (`checkUpdates` in `data\settings.json`).

## Interface languages
- All interface text in the code is English and goes through `L.T("…")`; the English text is the key.
- Translations: `_source/WebOver/i18n/<code>.json` (`ru`, `uk`, `de`, `es`, `fr`, `it`, `pl`, `pt`, `ja`; `en.json` is the full key list — a template for new languages), built into the exe: `{ "English text": "translation", … }`. A missing key shows in English. `{0}`, `{1}` are placeholders and must stay in the translation.
- To fix a translation without rebuilding, put a file with the same name into `data\lang` (for example `data\lang\ru.json`): its entries override the built-in ones.
- Adding a language: a new `i18n/<code>.json` and a line in `L.Languages`.

## Source
Repository layout:
```
.claude\          Claude Code notes and skills
weboverapp\       the website weboverapp.github.io (download page, privacy policy, terms)
_source\          everything the program is built from:
    WebOver\          the C# project (WebOver.csproj, *.cs, i18n\)
    *.html, *.js      program pages that ship next to WebOver.exe
    Content\          the default Content folder that ships with the program
    README.md         this file
CHANGELOG.md      what changed in each version (the release notes)
build.ps1         builds the release archive (sets the version)
build-lite.ps1    quick local build: WebOver.exe + pages into release\, no archive, version unchanged
release.ps1       publishes it as a GitHub release, notes from CHANGELOG.md
release\          created by build.ps1: WebOver.zip
```

Changelog: every change is written to `CHANGELOG.md` (repository root) under `## Unreleased`, in sections `### Added / Changed / Fixed / Removed`, one user-facing `- ` line per change.

Release: run `build.ps1`. It sets `<Version>` in `_source/WebOver/WebOver.csproj` by itself — today's date `YY.MM.DD`, or the next free `.N` when a release of today already exists (on GitHub or as a git tag); a version that isn't released yet is kept, `-KeepVersion` leaves it as it is. Then it publishes `WebOver.exe` and puts it together with the program pages and `Content` into `release\WebOver.zip` (temporary build files go to `%TEMP%` and are removed). Then `release.ps1` publishes the archive as the GitHub release `v<Version>` (asset `WebOver.zip` — the updater and the download page look for exactly this name). The release notes are the `## Unreleased` section of `CHANGELOG.md` (or `## v<Version>` if it is already there; `-Notes` / `-NotesFile` override it); after publishing, the script renames that section to `## v<Version> — <date>` and starts a new empty Unreleased. Then it commits everything changed in this repository as `v<Version>`, tags that commit `v<Version>` and pushes both, and commits and pushes the site repository `weboverapp\` ("Site for v<Version>") if anything changed there. `-DryRun` checks everything and shows the notes without publishing; `-Replace` replaces the archive and the notes of an existing release; `-NoCommit` publishes without committing.

To run WebOver while developing, unpack `WebOver.zip` into any folder and start `WebOver.exe` there: the program needs its pages and `Content` next to the exe.
