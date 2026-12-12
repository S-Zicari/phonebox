# Plugin system, stage 1: design

Status: design for review. Nothing here is built yet. Tracking: [#40](https://github.com/ersinkoc/phonebox/issues/40);
reference implementation and review: [#46](https://github.com/ersinkoc/phonebox/pull/46) (closed, credited when this ships).

A plugin is a folder that adds one or more widgets to the catalog. Stage 1 is **declarative**: a plugin brings HTML, CSS,
JavaScript, an icon and translations, and reads data PhoneBox already has. It cannot run anything on the computer and
cannot make network requests of its own.

## 1. Goals and non-goals

Goals: share a widget as a folder or `.zip` instead of a pasted Custom HTML snippet; show plainly, before it is
switched on, what a plugin reads, and give it nothing else; reuse the catalog, its option editor, the frame model, the
push API and MQTT; keep a bad plugin from breaking the agent, the settings page, a layout or the panel.

Non-goals for stage 1:

- No `exec`, sidecars or agent-run scripts ([#974](https://github.com/ersinkoc/phonebox/issues/974), judged after stage
  1 ships), no `http`, no bridge, no secrets.
- No marketplace, index, download or update check. Nothing is fetched from the network.
- No `phonebox.run()` (Q2), and no `weather`, `work`, `quotas`, other widgets' options or `/api/*`.
- No change to the Custom HTML widget, which keeps its broader access because the user writes it.

## 2. The folder and the manifest

```
weather-station/              <- folder name must equal the manifest id
  plugin.json                 <- the manifest (required, at most 32 KB)
  icon.png                    <- shown in Settings and the catalog (png, webp or svg, at most 64 KB)
  outdoor.html  common.css  outdoor.js
  img/arrow.svg               <- referenced as pbasset:img/arrow.svg
  locales/en.json             <- required when any other locale exists
  locales/tr.json  locales/de.json
  LICENSE  README.md          <- kept, never sent to the phone
```

A full example is in [section 12](#12-example-manifest). Fields:

| Field | Rules |
|---|---|
| `api` | Plugin API version, an integer. Stage 1 is `1`. A plugin that asks for a higher one is listed as "needs a newer PhoneBox". |
| `id` | `^[a-z0-9][a-z0-9-]{1,39}$`. Unique per installation. Equals the folder name. |
| `name`, `description` | English text, at most 40 and 200 characters. Shown as text, never as HTML. |
| `version` | SemVer `MAJOR.MINOR.PATCH`, optional pre-release. Compared on update. |
| `author`, `license` | Required. `license` is an SPDX identifier, or `"SEE LICENSE"` with a LICENSE file. |
| `homepage` | Optional `https://` address, shown as text with a copy button, never fetched. |
| `minPhoneBox` | Optional SemVer. The agent and the panel each refuse a plugin newer than they are. |
| `icon` | Path to the icon file. |
| `reads.push` | Up to 32 pushed-value keys this plugin may read: exact keys (`weather-station.garden`) or one trailing `*` after at least 3 characters (`weather-station.*`). Same character set as `/api/push/{key}`. MQTT subscriptions arrive as pushed values, so they are covered. |
| `reads.state` | Fields of the live state from a fixed vocabulary (below). Empty by default. |
| `widgets[]` | 1 to 8 widgets. |
| `locales` | The locale codes shipped in `locales/`. Each must be one of PhoneBox's 25 language codes. |

Each widget:

| Field | Rules |
|---|---|
| `id` | `^[a-z0-9][a-z0-9-]{0,23}$`, unique in the plugin. The widget type becomes `plugin:<plugin id>:<widget id>`. |
| `name`, `desc` | As in `widgets.json`. The catalog files them under a **Plugins** category with the plugin's name. |
| `html`, `css[]`, `js[]` | Files in the folder. The agent builds one document from them (section 4). |
| `w`, `h`, `minW`, `minH` | As in `widgets.json`, within the grid (12 columns, 18 rows at most). |
| `options[]` | Up to 32, in the `widgets.json` option schema. |

**Option types.** Only the self-contained ones: `text`, `textarea`, `number` (`min`, `max`, `step`), `bool`, `select`
and `multi` (`choices`), `color` and `lines`. `section`, `showWhen` and `labelWhen` work as in `widgets.json`. Refused:
types bound to agent data (`shortcut`, `shortcuts`, `control-target`, `device-list`, `camera`, `ha-items`,
`ha-dashboard`, `steam-games`, `plex-playlists`, `pages`, `stack-widgets`), and any `secret` or `password` type, since
nothing in stage 1 could use one safely. One extra flag, `"phoneWritable": true`, is allowed on `bool`, `number`,
`select` and `text` options (section 5).

**State vocabulary, API 1** (open question Q1):

| Name | What it is | Default |
|---|---|---|
| `pc` | CPU, GPU, RAM, disks and network readings (`state.pc`) | allowed |
| `audio` | master volume and mute (`state.audio`) | allowed |
| `ping` | the ping widget's latency readings (`state.ping`) | allowed |
| `media` | the playing app, title, artist and position (`state.media`) | proposed: allowed, marked as personal in the install dialog |

Never readable: `host`, `events`, `rules`, `rulesPaused`, `privacy`, `update`, `toggles`, `cycles`, `phoneMic`, `obs`,
the config, other widgets' data. Every widget also gets its own options, the panel language and the panel theme.

**Strict parsing.** An unknown field is an error, not something ignored. `permissions`, `exec`, `http`, `network`,
`scripts`, `sources`, `backend` and `bridge` are refused with "needs a later PhoneBox", so a stage-2 plugin never loads
on a stage-1 agent with its intent dropped.

## 3. Where plugins live, and installing them

Plugins live in `<config dir>/plugins/<id>/`, next to `config.json` (`%APPDATA%\PhoneBox`, `~/.config/PhoneBox`,
`~/Library/Application Support/PhoneBox`). On macOS and Linux the folders are 0700 and the files 0600, like the config.
What the user approved is stored in `config.json` under `plugins`. That gives it the existing save lock, versioning and
`config.json.bak`, so the separate `plugins.json` that caused the #46 failures is not needed:

```json
"plugins": { "weather-station": { "enabled": false, "version": "1.2.0", "sha256": "…", "reads": { "push": ["weather-station.*"], "state": [] } } }
```

`sha256` is taken over the sorted list of `(relative path, SHA-256 of the bytes)` for every file. These are the bytes the
agent read and built the bundle from, not a second read. Only `/api/plugins/*` writes `plugins`. `PUT /api/settings`,
which add-ons are told they may use, keeps the stored value and ignores any `plugins` in its body, so it cannot approve
or enable a plugin.

**Settings › Plugins** (new section; every route is local-only and behind the settings page's existing Origin and
Sec-Fetch checks, never in `Lan.AllowedOverLan`):

- **Install** from a `.zip` (file input) or a folder (`<input type="file" webkitdirectory>`, which uploads the files
  with relative paths), both to `POST /api/plugins/install`. The agent never opens a path the page names, so UNC,
  `\\?\` and `\\.\` paths cannot come in. A folder copied into `plugins/` by hand shows as "not approved yet" after
  **Rescan**.
- Each install is extracted to `plugins/.staging/<random>/` and validated (section 6). A review dialog shows the
  following, and on **Install** the folder replaces `plugins/<id>/` atomically, keeping `<id>.previous` until the swap
  succeeds:
  - name, author, license, version, size, file count and widgets;
  - **what it reads**, in words ("Pushed values whose key starts with weather-station.", "CPU, GPU and memory
    readings").
- **Installed switched off.** A per-plugin switch turns it on. Only enabled plugins reach the catalog and the phone.
- **Update** is an install of an existing id. The dialog shows old and new version, an author change in bold, a
  downgrade flagged, the reads added or removed and how many files changed. The plugin stays off until approved. Placed
  widgets keep their place and options.
- **Remove** deletes the folder and the approval after a confirmation naming how many placed widgets use it.
  "Also remove its widgets from my pages" is unchecked by default.
- **Rescan** (also at start) takes the install lock. A hash that differs from the approved one, or an enabled entry
  with no hash, switches the plugin off as "changed since you approved it".

Layout safety: config normalization (`AgentConfig.Normalize` → `NormalizePages`) and the Smart Stack's children
(`StackWidgets`) both drop types that `Catalog.IsWidget` does not know. It must accept any well-formed `plugin:*:*`
type, so a removed or disabled plugin never deletes a layout. Plugin widgets may sit in a Smart Stack. The panel shows
a widget whose plugin is missing or off as a placeholder: "Plugin <name> is off" or "Plugin not installed".

## 4. Delivery to the phone

The panel already has every value a plugin may read: `/api/state` and the stream carry `state`, and `/api/push` with
`push` events carries the pushed values. So **no new data reaches the phone**. Only the plugin files are new, and the
panel filters the data before it gives it to a frame.

- **Bundle.** When a plugin is enabled or rescanned, the agent builds one JSON bundle in memory:
  `{ id, version, rev, api, icon, widgets: { <wid>: { doc } }, strings: { en, <lang> } }`. `doc` is the widget's HTML
  with its CSS inlined in `<style>` and its JS in `<script>` elements, in manifest order. Every `pbasset:<path>` in
  HTML or CSS becomes a `data:` URI of that file. The icon is a `data:` URI too. `rev` is the first 16 hex digits of
  `sha256`.
- **Announcement.** `/api/config` (`ToPublic`) gains `plugins: [{ id, rev, api, widgets: [ids] }]` for enabled plugins
  only. It holds no paths, authors or approval data.
- **Fetch.** `GET /api/plugin?id=<id>&v=<rev>&lang=<code>` is added to `Lan.AllowedOverLan` as an exact path. It answers
  only an enabled plugin with that `rev` that a widget on an enabled page uses. Every other case is the same bare 404,
  so a phone cannot probe ids, and no error text or path is ever returned. It is `application/json`, `nosniff`, and
  `private, max-age=31536000, immutable`, like `/api/font?v=`. `strings` holds English and the asked language only.
- **Content-type allow-list** for files in a plugin folder: `.json` (manifest, locales), `.html`, `.css`, `.js`,
  `.png`, `.webp`, `.jpg`, `.svg` (only ever as `data:image/svg+xml`, an image, never a document), `.woff2` (as a
  `data:` font), and `LICENSE*`, `README*` and `*.md`, which are kept but never sent. Anything else refuses the install.
- **Size caps:** folder at most 2 MB and 100 files, a file at most 512 KB, a locale file at most 16 KB, one widget's
  built `doc` at most 512 KB, a bundle response at most 1 MB, at most 30 plugins. Constants in one place.

**How each surface loads it.** The panel fetches the bundle with its existing `api()` helper and puts `doc` into a
`srcdoc` frame. The frame never loads a URL, so no asset loader changes:

- **Android:** `api()` goes through the `/agent/` proxy (`fromPanel`), as today.
- **iOS:** `api()` goes through the native client. A navigation delegate is added (section 5).
- **Desktop preview** (`/panel/`): the same code on the local port, so the layout editor shows plugin widgets live.
- **Kiosk browser panel** ([#41](https://github.com/ersinkoc/phonebox/issues/41)): the same code. Its restricted key
  must allow `/api/plugin`.

An older app with a newer agent does not know `plugin:` types and shows its existing "Unknown widget" tile. A panel that
knows plugins but not the bundle's `api` shows "Update the PhoneBox app to show this widget".

## 5. The sandbox and the message protocol

The frame is `<iframe sandbox="allow-scripts" referrerpolicy="no-referrer">` with an opaque origin: no storage, no
cookies, no popups, no top-level navigation, no forms. It uses a **plugin prelude**, separate from the Custom HTML
`HTML_PRELUDE`. That prelude has `run()` and receives everything, which is why it is not reused here.

**The prelude, before any plugin byte**, does three things:

1. Adds a meta CSP: `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data:;
   font-src data:; media-src data:; connect-src 'none'; frame-src 'none'; child-src 'none'; worker-src 'none';
   form-action 'none'; base-uri 'none'; manifest-src 'none'`. No `'unsafe-eval'`, so pushed text is not turned into code
   by `eval`. `frame-ancestors` does nothing in a meta CSP and is not relied on.
2. Removes `RTCPeerConnection` and its relatives from `window`, because `connect-src` does not cover WebRTC on older
   Chromium. This is best effort.
3. Creates a `MessageChannel`, keeps `port1`, and sends `port2` to the parent in a `hello` message carrying the frame's
   random token. It then removes its own `<script>` element.

**Data reaches only the document that was approved.** The panel accepts one `hello` per frame, only from
`frame.contentWindow`, and only with the token. That message always comes from the prelude, because the prelude runs
before plugin code. From then on, every message in either direction goes over that port. The panel never calls
`frame.contentWindow.postMessage`. If the frame navigates away, the new page has no port and receives nothing. This
closes the window in #46 where the `load` handler posted data to a page that had already replaced the plugin.

**Blocking navigation: a wrapper frame (to verify in PR 3).** A sandboxed frame can still navigate itself with
`location.href` or `<meta http-equiv="refresh">`, and Chromium has no `navigate-to`. The proposal is to make the plugin
frame a child of a small panel-written wrapper. The wrapper is itself a `srcdoc` frame with
`sandbox="allow-scripts"`, has the CSP `frame-src 'none'; child-src 'none'`, and contains no plugin bytes. A nested
frame's navigations are checked against its parent's `frame-src`, so a jump to `https://…` is refused before any
request leaves. The plugin's own `about:srcdoc` document is not affected by that check. The wrapper only passes the
plugin's `port2` up to the panel. PR 3 must show that a child-initiated navigation is refused on the oldest supported
Android WebView, current Chrome and WKWebView. An engine that does not enforce it goes to Q4.

**Navigation guard (detection, all engines).** A second `load` or a second `hello` means the plugin document was
replaced. The panel then removes the frame, shows "This plugin tried to leave its sandbox", and suspends the plugin on
this phone until its `rev` changes or it is switched off and on in Settings. This only sees navigations that commit. A
target that answers `204` or never answers produces no `load` and can be repeated unseen, which is why the wrapper,
not this guard, is the control. On iOS, a `WKNavigationDelegate` that cancels subframe navigations started by an
opaque-origin frame is a second layer, also to be confirmed in PR 3.

Messages from the **panel to the frame**, over the port:

| Message | When | Limits |
|---|---|---|
| `init { api, lang, dir, theme, options, strings, assets }` | once, in reply to `hello` | |
| `data { kind: 'push', value: { <key>: { data, at } } }` | on a change to a matching key | declared keys only; at most one per second (the newest); at most 256 KB, larger items are dropped with `truncated: true` |
| `data { kind: 'state', value: { pc?, audio?, ping?, media? } }` | each state frame | declared fields only; at most one per second |
| `options { … }` | the widget's options changed | |
| `theme`, `lang` | on change | |

What a **plugin can call** (`window.phonebox`): `on(kind, fn)`, `data`, `options`, `strings`, `t(key)`, `api`,
`has(name)`, `goto(page)`, `attention(on)` and `setOption(key, value)`. Nothing else.

| Message to the panel | Rules |
|---|---|
| `goto { page }` | Only while the widget's page is on screen. At most one every 3 seconds. Only an existing page id or number. |
| `attention { on }` | As in Custom HTML: in a Smart Stack it shows this card while asked, and elsewhere it does nothing. |
| `setOption { key, value }` | Only options with `phoneWritable`. Value at most 1 KB, validated against the option's schema. An unchanged value is not sent. |
| `touch`, `swipe` | Sent by the prelude, not by plugin code, as in Custom HTML: the idle return, and the page swipe when the widget's swipe option is on. |

A message over 4 KB is ignored. A frame that sends more than 20 messages a second is not listened to for 5 seconds.

**`setOption` from the phone** follows the Checklist edit: `POST /api/widget/{page}/{widget}/plugin-option?key=&value=&version=`,
which is already covered by the `/api/widget` LAN prefix. The agent checks that the widget is on an enabled page, that
its type is a `plugin:` type of an enabled plugin, that the option is declared `phoneWritable`, and that the value fits
the schema. It changes only that option and bumps the settings version, like `ChecklistEdit`. Each write also rewrites
`config.json.bak` and makes every phone reload its settings. So an unchanged value is not written, a widget gets at
most one write every 5 seconds, and the panel hands the new value to the running frame as an `options` message instead
of rebuilding it. It is the fourth of the five PRs in section 11, so the owner can defer it (Q3).

## 6. Validation and failure modes

At install (the staging folder):

- The zip is read as a stream with caps: at most 4 MB compressed, at most 200 entries, and the **running uncompressed
  total** at most 2 MB, so two 5 MB entries fail as one 9 MB entry does. No absolute paths, no `..`, no drive letters,
  no symlinks or reparse points, no Windows reserved names (`CON`, `NUL`, `COM1`…), no trailing dots or spaces, no two
  names equal case-insensitively, and NFC-normalized names. One top folder is allowed and stripped.
- The manifest is UTF-8 JSON, at most 32 KB and 16 levels deep, parsed strictly against the schema in section 2. Every
  referenced file must exist and be on the allow-list.
- A lint pass refuses HTML or CSS that contains `<base`, `<meta http-equiv`, `<link`, `<iframe`, `<object`, `<embed`,
  `<form` or `@import`. This only catches the obvious cases. The CSP and the guard are the real controls.

At start and on rescan, a null or broken `plugins` entry in `config.json` is dropped with a log line and never stops
the agent. Each plugin loads in its own try/catch. A plugin that fails validation, has changed files, or needs a newer
`api` or `minPhoneBox` is listed with its reason and stays off. Reasons are keys with parameters, shown with `t()`.
Raw exception text and local paths are never shown.

On the phone, a bundle that cannot be fetched shows "Plugin not available" and is tried again on the next settings
change. Navigation and hangs suspend the plugin on that phone only (sections 5 and 7).

## 7. Security review

**A malicious plugin can** draw anything in its own rectangle, read the keys and fields it declared, turn the page
while on screen (rate-limited), change its own `phoneWritable` options, and use the phone's CPU and memory. **It
cannot** run anything on the computer, reach the agent's API (no `api()`, no key, and `/agent/` refuses it), read
tokens, settings, shortcuts or other widgets' data, keep data between loads, open popups, or navigate the panel.

**Exfiltration, stated honestly.** The CSP stops `fetch`, XHR, WebSocket, images, fonts, CSS imports, form posts and
nested frames. That leaves three channels:

- **Self-navigation**, which the wrapper frame (section 5) is meant to block. Until PR 3 has shown that on an engine,
  assume a plugin there can send its declared values in a URL, repeatedly, unseen when the target answers `204`. This
  affects the Android app, the desktop preview and the kiosk browser alike.
- **WebRTC**, where removing it in the prelude can be got around.
- **DNS prefetch hints.** The lint and the CSP make these harder; they do not make them impossible.

The worst case, then, is that **a plugin can send the values it declared off the device, and nothing else**. That is
still narrower than any Custom HTML widget today, which gets all of `state`, `push`, `weather`, `work` and `quotas`
with no CSP. It is why reads are declared, shown in words before the plugin is switched on, and limited to a small
vocabulary. Q4 asks what to do on an engine where the wrapper fails.

**Phishing inside the frame.** A plugin can draw a fake "Enter your Wi-Fi key" form. Typed text cannot leave by the
network or storage. It can only go into the plugin's own `phoneWritable` options, which stay in `config.json` and are
shown in Settings. Proposed mitigation: plugin cards get a small corner mark in the layout editor, not on the panel (Q5).

**Resource exhaustion.** On Android a sandboxed frame shares the panel's renderer and main thread, so a busy loop
freezes the panel and a memory bomb kills the renderer. The renderer case is already recovered by
`onRenderProcessGone`. Before creating a plugin's frame, the panel writes a "starting <id>@<rev>" marker to its own
storage. It clears the marker after the frame has answered pings over its port for 10 seconds. A panel that starts
with a marker still set suspends that plugin on this phone and says why. New in PR 3: the Android app treats a panel
that does not answer `evaluateJavascript` for 15 seconds as hung and reloads it, which then hits the marker. On the agent side,
bundles are built once per `rev` and the bundle route has no work to amplify.

**Update spoofing and tampering.** There is no update channel, so nothing changes without the user installing it. A
same-id install from another author is shown as such, in bold. A downgrade is flagged. Any change of files on disk,
from another program or by hand, changes the hash and switches the plugin off until it is approved again. A program
already running as the user can edit `config.json` itself, so it is outside this model, as SECURITY.md says for the
settings API. Signing belongs to a later marketplace stage.

**Untrusted data in.** Anyone with the webhook token, and any MQTT topic the user subscribed, can write a plugin's
keys. The author guide tells plugins to render pushed values with `textContent`. The panel never interprets them.

**Agent attack surface.** The new parsing is the zip reader, JSON and file names (section 6). The bundle route takes
only `id`, `v` and `lang`, looked up in memory, with no file path from the request.

## 8. Translations

- PhoneBox's own new strings (Settings › Plugins, placeholders, guard and suspend messages) go through
  `t()`/`data-i18n` in all 25 languages, in a `locale-zz-plugins.js` file as other features do.
- A plugin's `locales/<code>.json` is a flat object (at most 16 KB): `name`, `description`, `widgets.<wid>.name`,
  `.desc`, `.options.<key>.label`, `.section`, `.choices.<value>`, and free `ui.*` keys for its own text.
- Lookup: exact code (`pt-BR`), base (`pt`), `en`, then the manifest's English. Settings uses them as text only;
  `ui.*` reaches the frame as `phonebox.strings` / `phonebox.t(key)`, with `dir` `rtl` for Arabic and Persian.
- A missing translation is not an error. The review dialog lists the languages the plugin ships.

## 9. Versioning and compatibility

- `api` covers the manifest schema, the state vocabulary and the message protocol. Within API 1 changes are only
  additions; plugins use `phonebox.has('setOption')` rather than version checks, and older panels ignore unknown
  messages.
- A breaking change becomes API 2. API 1 plugins keep loading for at least two minor releases after it, and the
  changelog says when support ends.
- The agent reports `pluginApi: [1]` in `/api/config`. The panel checks the bundle's `api` against its own list,
  because the phone app ships its own copy of the panel. `minPhoneBox` is checked against both the agent's version and
  the app's.

## 10. Relation to #974 and #1057

- **#974 (data from a script the plugin ships)** is stage 2, a separate decision. Stage 1 leaves room without
  promising it: the manifest refuses `scripts` and `sources`; plugins are encouraged to read keys under their own id
  (`<id>.*`), so a later stage can let a plugin's script write only its own namespace; network would need one
  PRIVACY.md entry per host.
- **#1057 (author guide)** covers what add-ons use today. When PR 3 ships, `docs/ADDONS.md` gains a short "Plugins"
  section linking to a new `docs/PLUGINS.md` author reference, and the README listing rules apply to plugins too.
- Settings lists **installed** plugins only. A list of available ones stays out, for the reasons given in #1057.

## 11. PR slicing and test plans

1. **Agent: manifest, store and local API.** `PluginManifest` and its validator; `PluginStore` (scan, hash, approval in
   `config.json`, staging, install, update, remove and rescan under one lock); the local-only `/api/plugins/*` routes;
   `Catalog.IsWidget` accepting `plugin:*:*`. No UI and no phone change.
   Tests (`dotnet test`): zip with `..`, an absolute path, a symlink, two 5 MB entries over the running total, and
   reserved or case-colliding names; refused manifest fields (`exec`, `http`, `secret`, disallowed option types); a
   folder name that differs from the id; null or corrupt `plugins` entries that must not stop startup; an enabled entry
   with no hash, and files edited before a rescan, both coming up off; the hash taken over the bytes read; a plugin
   type that survives normalization after its plugin is removed; `PUT /api/settings` unable to change `plugins`; no
   `/api/plugins` route on the LAN port.
2. **Settings › Plugins and the catalog.** Install from a zip or a folder; the review dialog with reads in words; the
   enable switch; the update diff; remove; the Plugins category in the widget catalog with the existing option editor;
   placeholders. Strings in 25 languages.
   Tests (Playwright): install, review, enable, place, update with changed `reads` (asks again) and remove;
   `i18n.spec.js` for the new keys; a plugin name containing `<img onerror>` renders as text.
3. **Delivery and the panel widget.** The bundle builder; `plugins` in `ToPublic`; `/api/plugin` on the LAN;
   `widgets/plugin.js` with the wrapper frame, the plugin prelude (CSP, port handshake, data filter, rate limits) and
   the guard; the iOS navigation delegate; the start marker and the hang reload; PRIVACY.md.
   Tests:
   - Browser tests: `location.href` to a URL answering `200`, and to one answering `204`, sends no request with the
     wrapper; `fetch` and `new Image().src` are blocked; only declared keys and fields arrive; the built document
     parses with the CSP before any plugin byte; `goto` from a page that is not on screen is ignored.
   - Agent tests: one identical 404 for an unknown id, a disabled plugin and an unused plugin.
   - Manual runs: an Android phone, an Android 5/6 WebView, an iPhone and the desktop preview.
4. **Phone-written options.** `phoneWritable`, `setOption`, `POST /api/widget/{page}/{widget}/plugin-option`.
   Tests: refusals for an undeclared option, a wrong type, a disabled plugin and a disabled page; the one-per-5-seconds
   cap and the unchanged-value no-op; a change reaching a second phone.
5. **Author docs and an example.** `docs/PLUGINS.md`, the ADDONS.md section, and an example under `extras/plugins/`.
   Tests: a CI job that zips the example and runs the validator on it; the docs link check.

PR 46's author (blx10) is credited in the changelog of the release that ships PR 3.

Draft PRIVACY.md entry (under *What stays on your devices*):

> - **Plugins**: a plugin you install in **Settings › Plugins** is kept in `<config dir>/plugins/<id>` on this computer,
>   and what you approved is recorded in `config.json`. PhoneBox downloads no plugin, checks for no update and sends
>   nothing about plugins anywhere. An enabled plugin's files are sent only to your own phone over USB or the paired
>   Wi-Fi link, when a page uses one of its widgets. On the phone a plugin gets only the pushed values and readings it
>   lists, shown to you before you switch it on, plus its own widget options. It cannot reach the computer, other
>   widgets or the network. [Final wording after PR 3's engine tests: on an engine where a plugin's frame can still
>   navigate itself, a malicious plugin could send the values it lists to a server of its choosing.]

## 12. Example manifest

```json
{
  "api": 1,
  "id": "weather-station",
  "name": "Weather station",
  "description": "Readings from a home weather station that pushes them to PhoneBox.",
  "version": "1.2.0",
  "author": "Jane Example",
  "license": "MIT",
  "homepage": "https://github.com/example/phonebox-weather-station",
  "minPhoneBox": "0.11.2",
  "icon": "icon.png",
  "reads": { "push": ["weather-station.*"], "state": [] },
  "locales": ["en", "tr", "de"],
  "widgets": [
    {
      "id": "outdoor",
      "name": "Outdoor reading",
      "desc": "Temperature, humidity and wind from one station.",
      "html": "outdoor.html",
      "css": ["common.css"],
      "js": ["outdoor.js"],
      "w": 3, "h": 2, "minW": 2, "minH": 1,
      "options": [
        { "key": "station", "label": "Station key (POST /api/push/weather-station.<name>)", "type": "text", "default": "weather-station.garden" },
        { "key": "units", "label": "Units", "type": "select", "default": "metric", "choices": [["metric", "°C, km/h"], ["imperial", "°F, mph"]] },
        { "key": "showWind", "label": "Show wind", "type": "bool", "default": true, "phoneWritable": true },
        { "key": "accent", "label": "Accent colour", "type": "color", "default": "#2dd4bf", "section": "Look" }
      ]
    }
  ]
}
```

`outdoor.js` reads the data like this:

```js
phonebox.on('push', (items) => {
  const r = items[phonebox.options.station];
  temp.textContent = r ? Math.round(r.data.temp) + '°' : '–';
  wind.hidden = !phonebox.options.showWind;
});
wind.onclick = () => phonebox.setOption('showWind', false);
```

## 13. Open questions for the owner

- **Q1** Which state fields API 1 offers. The proposal is `pc`, `audio` and `ping`, with `media` allowed but marked
  personal. The alternative is to leave `media` out.
- **Q2** `phonebox.run()` for a shortcut the user binds through a `shortcut` option. Proposed: not in stage 1.
- **Q3** Phone-written options (PR 4) in stage 1, or deferred.
- **Q4** On an engine where the wrapper frame does not block self-navigation (section 5), which of these applies:
  - plugins stay off on that engine;
  - they ship there with the disclosure in the install dialog and PRIVACY.md;
  - PR 3 waits for a native block.
- **Q5** A plugin mark in the layout editor only, or also on the panel.
