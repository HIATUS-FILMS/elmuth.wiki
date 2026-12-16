# Writing an Elmuth addon <u>(Still in early alpha)</u>

An addon is a folder `addons/<category>/<name>/` containing an `addon.json` manifest and an entry module. Elmuth picks it up at startup, and you enable it in **Settings → Addons**. You can also install a `.zip` archive (with `addon.json` at the root) from the same screen—it starts disabled. **Addons run Python on the server, so only install ones you trust.**

Categories:
- `tools`: general extensions (cards, pages, automations, senders).
- `graphics`: same idea, tailored for the Graphics section.
- `playlist`: a replacement playlist engine.

## addon.json

```json
{
    "name": "my_addon",
    "category": "tools",
    "version": "1.0.0",
    "api": 1,
    "entry": "addon.py",
    "enabled_by_default": false,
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

- `api`: `1` for `tools` and `playlist`, `2` for `graphics`.
- `enabled_by_default`: set to `false` to start disabled (addons are enabled by default).
- `python`: required packages. If one is missing, Settings tells you which `pip install` command to run.
- `uses`: optional companion addons; Elmuth shows a note if they are turned off.
- `ui`: where the addon appears in the UI. `navbar` adds a top-bar link, `graphics_tab` adds a tab inside Graphics. Any other key acts as a slot: a template places `{{ addon_slot('dashboard') }}` where cards belong, and the addon's `url` returns the HTML fragment for its card.
- `settings`: fields shown on the addon's Settings card. Supported kinds: `text`, `lines`, `list`, `number`, `integer`, `bool`, `select` (with `options`), `time`, `color`, and `rows` (a table with `columns`).

## The entry module

```python
def register(host):  # called once at startup
    @host.route("/addons/my_addon/page")
    def page():
        return host.render("page.html", items=host.playlist("2026-12-20"))

    host.every(60, lambda: host.log("INFO", "a minute"))
```

`host` gives your addon what it needs from Elmuth without wiring into internals:

| Method / Attribute | What it does |
|---|---|
| `host.route(rule, login=True, **options)` | Registers a page or action route (returns 404 while the addon is disabled) |
| `host.render(template, **context)` | Renders a template from the addon's `templates/` folder (can `{% extends "base.html" %}`) |
| `host.toast(html, message)` | Renders the page with a toast message at the top |
| `host.settings()` | Returns the addon's Settings values, falling back to defaults |
| `host.data_dir` | Path to a persistent folder for the addon's data |
| `host.playlist("YYYY-MM-DD")` | Returns the day's items (`title`, `start`, `end` in seconds, `type`, `family`, `ad`, `first_aired`) |
| `host.channel_logo()` | Returns the channel bug bytes, or `None` |
| `host.every(seconds, function)` | Runs a recurring task while the addon is enabled |
| `host.log(level, text)` | Writes a line to Elmuth's logs |
| `host.use("tools/webhooks")` | Returns services exposed by another addon, or `None` if it is off |

To expose services to other addons, define `def services(host): return {"name": function}`. Importing Flask, Pillow, and the Python standard library is safe. Importing Elmuth modules directly currently works, but isn't supported and may break across updates.

## Starting from a template

`addons/tools/confetti_demo` is a small bundled addon that adds a button in Playout tools to trigger a confetti animation. It starts disabled (`"enabled_by_default": false`), defines one setting, and uses a slot, a route, and a template. To start your own, copy the folder, rename it, and update `name` in `addon.json`.

To expose a slot in an Elmuth template, drop `{{ addon_slot('playout_tools') }}` wherever addon fragments should render.