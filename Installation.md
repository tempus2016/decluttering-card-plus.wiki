# Installation

## Requirements

- Home Assistant 2024.7 or newer, with a Lovelace dashboard. The Marketplace (HACS) will not
  offer the card below that.
- [Badges](Badges) need the **sections** view type, so Home Assistant 2024.8 or newer.

You do **not** need `card-mod`, `lovelace-card-templater` or any other helper — see
[Styling](Styling).

## Option 1 — Marketplace (recommended)

1. Open **Settings → Marketplace**.
2. Search for **Decluttering Card Plus**.
3. Click **Install**.
4. Reload your browser with a hard refresh (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>,
   or <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> on a Mac).

The Marketplace registers the dashboard resource for you.

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=tempus2016&repository=decluttering-card-plus&category=lovelace)

### Home Assistant older than 2026.11

Before 2026.11 the Marketplace was HACS, a separate install with its own entry in the sidebar.
Open **HACS**, search for **Decluttering Card Plus**, click **Download** and hard refresh, or
use [this link](https://my.home-assistant.io/redirect/hacs_repository/?owner=tempus2016&repository=decluttering-card-plus&category=lovelace).
If you already installed the card through HACS, upgrading Home Assistant moves it into the
Marketplace for you, and it keeps updating from there.

## Option 2 — manual

1. Download every `.js` file attached to the
   [latest release](https://github.com/tempus2016/decluttering-card-plus/releases/latest).
   From v2.4.0 the card comes as several files: `decluttering-card-plus.js`, which is the one
   you register, and the pieces it loads beside it - the editors and each translation are
   their own files, so a dashboard only downloads what it shows.
2. Put them all in `<config>/www/` on your Home Assistant machine. This fetches the lot:

   ```bash
   cd /config/www
   curl -s https://api.github.com/repos/tempus2016/decluttering-card-plus/releases/latest \
     | grep -o 'https://[^"]*\.js"' | tr -d '"' | xargs -n1 curl -sLO
   ```

   The pieces' names change with every release, so the old ones can be deleted after an
   update: anything named `decluttering-card-plus.<something>-<code>.js` that the new release
   did not bring.

3. Register it as a dashboard resource.

   **In the UI:** *Settings → Dashboards → ⋮ → Resources → + Add resource*, URL
   `/local/decluttering-card-plus.js`, type **JavaScript module**.

   **In YAML mode**, in your `ui-lovelace.yaml`:

   ```yaml
   resources:
     - url: /local/decluttering-card-plus.js
       type: module
   ```

4. Hard refresh your browser.

> **`/config/www` is served at `/local`.** If you have just created the `www` folder,
> restart Home Assistant — the static path is only registered at startup, so until you do
> the file will 404.

## Confirming it loaded

Open your dashboard, press <kbd>F12</kbd> and look at the browser console. The card
announces itself:

```
 DECLUTTERING-CARD-PLUS
   Version 2.9.0
```

The number is whichever version you installed.

You can also check the card picker. Edit any dashboard, click **+ Add card** and search
for *declutter*:

![The card picker filtered to declutter: the two compatibility entries, Decluttering Card Plus, the health card with its preview, Decluttering Template Plus, and a published template called House light](images/card-picker.png)

You should see five entries:

| Entry | What it is |
| --- | --- |
| **Decluttering Card Plus** | Use a template. This is the one you will add most often. |
| **Decluttering Card Plus: health** *(v2.9.0+)* | A card listing every card on the dashboard with something to look at. See [The Health Card and Badge](Health). |
| **Decluttering Template Plus** | Define a template as a card. |
| **Decluttering Card (compatibility)** | Alias so existing `custom:decluttering-card` config keeps working. |
| **Decluttering Template (compatibility)** | Alias for existing `custom:decluttering-template` config. |

The sixth tile in the picture, *House light*, is a template marked `publish:`; a fresh
install has none of those yet.

The two compatibility entries only appear when the original `decluttering-card` is **not**
installed — see [Migrating from decluttering-card](Migrating-from-decluttering-card).

**Decluttering Card Plus** is in the **+ Add badge** dialog of a sections view too, since the
same card serves badges. Once you have templates, any marked
[`publish:`](Visual-Editors#listed-as-a-card-of-its-own-publish-v1140) *(v1.14.0+)* gets an
entry of its own in the picker as well.

If nothing shows up at all, go to [Troubleshooting](Troubleshooting).

## Next

→ [Quick Start](Quick-Start)
