# Writing an Elmuth addon

An addon is a folder `addons/<category>/<name>/` containing an `addon.json` manifest and an entry module. Elmuth discovers it at startup, and you enable it in **Settings → Addons**. You can also install a `.zip` archive (with `addon.json` at the root) from the same page—it starts disabled. **Addons run code on the server, so only install ones you trust.**

Categories:

* `tools`: general extensions (cards, pages, automations, senders).
* `graphics`: same idea, tailored for the Graphics section.
* `playlist`: a replacement playlist engine.

> **The addon API is alpha.** It may still change before it is frozen. It is designed so that an addon only talks to `host` and uses plain JSON, keeping it portable (see [Forward notes](#forward-notes)).

## addon.json

```json
{
    "name": "my_addon",
    "category": "tools",
    "runtime": "python",
    "version": "1.0.0",
    "api": 1,
    "entry": "addon.py",
    "enabled_by_default": false,
    "requires": ["playlist", "logo"],
    "python": [{"module": "PIL", "pip": "pillow"}],
    "uses": {"tools/webhooks": "publishing on Discord"},
    "ui": {
        "navbar": {"label": "Mine", "url": "/addons/my_addon/page"},
        "graphics_tab": {"label": "Mine", "url": "/graphics/mine"},
        "dashboard": {"label": "Mine", "url": "/addons/my_addon/card"}
    },
    "settings": [{"key": "title", "label": "Title", "kind": "text", "default": "Hello"}]
}
```

* `runtime`: what executes the entry module. Only `python` is supported for now, and it is the default when omitted. Any other value is rejected with a clear error message.
* `api`: `1` for `tools` and `playlist`, `2` for `graphics`.
* `enabled_by_default`: set to `false` to start disabled (addons are enabled by default).
* `requires`: what the playout driver must be able to do (see [Capabilities](#capabilities)). If it cannot, the addon is not loaded and Settings says what is missing.
* `python`: required packages as `{"module", "pip"}`. If one is missing, Settings shows the `pip install` command to run.
* `uses`: optional companion addons; Elmuth shows a note when they are turned off.
* `ui`: where the addon appears in the UI. `navbar` adds a top-bar link, `graphics_tab` adds a tab inside Graphics. Any other key acts as a slot: a template places `{{ addon_slot('dashboard') }}` where cards belong, and the addon's `url` returns the HTML fragment for its card.
* `settings`: fields shown on the addon's Settings card. Every field has `key`, `label`, and `kind`. Supported kinds: `text`, `lines`, `list`, `number`, `integer`, `bool`, `select` (requires `options`), `time`, `color`, and `rows`. A `rows` field is a table: each item in `columns` has `key`, `label`, and `type` (`text` or `select` with `options`), and its value is a list of objects.

The manifest is validated with the same rules at startup and when installing a zip. An addon with an error is ignored, and Settings explains why.

## The entry module

```python
def register(host):  # called once at startup
    @host.route("/addons/my_addon/page")
    def page():
        return host.render("page.html", items=host.playlist("2026-12-20"))

    host.every(60, check)
```

`host` is all an addon needs from Elmuth:

| Method / Attribute | What it does |
| --- | --- |
| `host.route(rule, login=True, **options)` | Registers a page or action route (returns 404 while the addon is disabled) |
| `host.request` | The current request: `.method`, `.args`, `.form`, `.files`. `args` and `form` support `get`, `getlist`, and `in`. Uploads expose `.filename` and `.read()` |
| `host.abort(status)` | Ends the route with an HTTP status code, e.g. `host.abort(404)` |
| `host.send_bytes(content, mimetype, download_name="", as_attachment=False)` | Responds with a file |
| `host.page(template, section="", **context)` | Renders a full Elmuth page (top bar, and for `section="graphics"` the clocks and Graphics tabs passed as `tabs`) wrapping the addon's inner template |
| `host.render(template, **context)` | Renders a file from the addon's `templates/` folder as an HTML fragment (for a card or partial) |
| `host.toast(html, message)` | Returns the page with a toast message at the top |
| `host.settings()` | Returns the addon's Settings values, falling back to defaults |
| `host.data_dir` | Path to a persistent folder for the addon's data |
| `host.capabilities()` / `host.has(name)` | Returns what the playout driver can do (see [Capabilities](#capabilities)) |
| `host.playlist("YYYY-MM-DD")` | Returns the day's items: `title`, `start`, `end` (seconds), `type`, `family`, `ad`, `first_aired` |
| `host.now_playing()` | Returns the media currently on air: `source`, `title`, `type`, `family`, `remaining`, `live` (a live input uses `type: "LIVE"`) |
| `host.media_values()` | Returns `{"types": [...], "families": [...]}` known in Elmuth's media |
| `host.get_logo()` / `host.set_logo(path)` | Gets or changes the channel bug file of the playout driver |
| `host.logo_layout()` | Returns where the channel bug sits on the program: `x`, `y`, `width`, `opacity`, `canvas` |
| `host.channel_logo()` / `host.fetch_file(path)` | Returns bytes of the channel bug or of a file in channel storage |
| `host.upload_file(folder, name, content)` / `host.delete_file(path)` | Manages files in channel storage. `host.last_error` explains why an operation was refused |
| `host.permissions()` | Returns what the playout host configuration allows, or `{}` if unspecified |
| `host.every(seconds, function)` | Runs a recurring job while the addon is enabled |
| `host.log(level, text)` | Writes a line to Elmuth's logs |
| `host.use("tools/webhooks")` | Returns services exposed by another addon, or `None` if it is off |

To expose services to other addons, define `def services(host): return {"name": function}`.

## Capabilities

Elmuth can drive more than one kind of playout engine (`ffplayout` today), and they do not all support the same features. A driver declares what it can do using these capability names:

| Capability | What the driver supports |
| --- | --- |
| `playlist` | Reads playlists and what is currently on air |
| `storage` | Reads, adds, and removes files in channel storage |
| `logo` | Has a channel bug that can be read and changed |
| `graphics` | Supports manual graphic layers |
| `text` | Supports a text overlay |
| `audio` | Exposes audio settings (volume, normalization, layout) |
| `live` | Accepts live inputs |

An addon lists in `requires` what it cannot work without. When the active driver lacks a required capability, the addon is not loaded and its pages, tabs, and jobs are skipped. For optional features, call `host.has("logo")` and adapt. A `host` method whose capability is missing does not raise an error: it returns an empty value (`[]`, `{}`, `""`, `False`, or `None`) and sets `host.last_error` to `"unsupported: <capability>"`.

## Rules that keep an addon portable

* **Talk to `host` only.** Importing Elmuth modules (`planifier`, `media`, `web`, ...) works today, but they can change without notice and Elmuth logs a warning when an addon does. Importing the web framework (Flask, Jinja, Werkzeug) logs a warning too—use `host.request`, `host.abort`, `host.send_bytes`, and `host.render` instead.
* **Templates contain only inner content.** Do not extend `base.html` or include Elmuth core templates: `host.page` wraps the layout around your template, and `host.render` returns a fragment. Graphics tabs come from the `tabs` variable, not from core.
* **Data is plain JSON.** Everything crossing `host` consists of dicts, lists, strings, numbers, and booleans—never database rows or framework objects. Follow the same rule in `services` (with `bytes` allowed for files).
* **Jobs are short and repeatable.** A function passed to `host.every` must not access the request. It may run twice or be skipped, so it should be safe to re-run. Avoid long blocking waits because all addon jobs share a single thread. Elmuth logs job errors and continues.
* **Stick to the documented setting kinds**, and give every column in `rows` a `type`.
* **Declare extra libraries in `python`** (e.g., Pillow).

## Installing a zip

The archive must contain `addon.json` at its root (or inside a single top-level folder). Before writing anything, Elmuth validates the manifest and rejects archives with more than 300 files, more than 50 MB unpacked, paths escaping the addon folder, or symbolic links. It also refuses to overwrite an existing addon. Installed addons start disabled: restart Elmuth, then switch them on.

## Forward notes

The addon API is a small contract made of the manifest, routes, settings, `ui` slots, jobs, and `host` calls—with plain JSON crossing the boundary. An Elmuth written in another language can run a Python addon against this contract by launching it alongside the core and answering its `host` calls, provided the addon follows the portability rules above. Addons that import Flask or internal Elmuth modules directly cannot be moved cleanly.

## Starting from a template

`addons/tools/confetti_demo` is a small bundled addon that adds a button in Playout tools to trigger a confetti animation. It starts disabled (`"enabled_by_default": false`), defines one setting, and uses a slot, a route, and a template. To start your own, copy the folder, rename it, and update `name` in `addon.json`.

To expose a slot in an Elmuth template, drop `{{ addon_slot('playout_tools') }}` wherever addon fragments should render.