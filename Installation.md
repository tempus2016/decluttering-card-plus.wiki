# Installation

## Requirements

- Home Assistant 2024.7 or newer, with a Lovelace dashboard. HACS will not offer the card
  below that.
- [Badges](Badges) need the **sections** view type, so Home Assistant 2024.8 or newer.

You do **not** need `card-mod`, `lovelace-card-templater` or any other helper — see
[Styling](Styling).

## Option 1 — HACS (recommended)

1. Open **HACS** in the Home Assistant sidebar.
2. Search for **Decluttering Card Plus**.
3. Click **Download**.
4. Reload your browser with a hard refresh (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>,
   or <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> on a Mac).

HACS registers the dashboard resource for you.

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tempus2016&repository=decluttering-card-plus&category=lovelace)

## Option 2 — manual

1. Download `decluttering-card-plus.js` from the
   [repository](https://github.com/tempus2016/decluttering-card-plus/blob/main/dist/decluttering-card-plus.js).
2. Put it in `<config>/www/decluttering-card-plus.js` on your Home Assistant machine.

   ```bash
   wget https://raw.githubusercontent.com/tempus2016/decluttering-card-plus/main/dist/decluttering-card-plus.js
   mv decluttering-card-plus.js /config/www/
   ```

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
   Version 2.3.2
```

with the version you installed.

You can also check the card picker. Edit any dashboard, click **+ Add card** and search
for *declutter*:

![The card picker showing all four registered card types](images/card-picker.png)

You should see four entries:

| Entry | What it is |
| --- | --- |
| **Decluttering Card Plus** | Use a template. This is the one you will add most often. |
| **Decluttering Template Plus** | Define a template as a card. |
| **Decluttering Card (compatibility)** | Alias so existing `custom:decluttering-card` config keeps working. |
| **Decluttering Template (compatibility)** | Alias for existing `custom:decluttering-template` config. |

The two compatibility entries only appear when the original `decluttering-card` is **not**
installed — see [Migrating from decluttering-card](Migrating-from-decluttering-card).

**Decluttering Card Plus** is in the **+ Add badge** dialog of a sections view too, since the
same card serves badges. Once you have templates, any marked
[`publish:`](Visual-Editors#listed-as-a-card-of-its-own-publish-v1140) *(v1.14.0+)* gets an
entry of its own in the picker as well.

If nothing shows up at all, go to [Troubleshooting](Troubleshooting).

## Next

→ [Quick Start](Quick-Start)
