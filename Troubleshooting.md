# Troubleshooting

Work down the list — the first two fix most things.

---

## The card does not appear at all

**"Custom element doesn't exist: decluttering-card-plus"**

1. **Hard refresh.** <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>, or
   <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> on a Mac. Browsers cache dashboard
   resources aggressively and this is the single most common cause.
2. **Check the resource is registered.** *Settings → Dashboards → ⋮ → Resources*. There
   should be an entry for `decluttering-card-plus.js` with type **JavaScript module**.
3. **Check the file is actually served.** Open the resource URL directly — e.g.
   `http://homeassistant.local:8123/local/decluttering-card-plus.js`. You should get
   JavaScript, not a 404.
   - A 404 for a `/local/` URL usually means `config/www` did not exist when Home Assistant
     started. Restart Home Assistant.
4. **Check the console** (<kbd>F12</kbd>). The card announces itself on load:
   ```
    DECLUTTERING-CARD-PLUS
      Version …
   ```
   If that line is missing, the file is not being loaded at all.

The general Lovelace plugin guide is also worth a read:
[Troubleshooting Lovelace plugins](https://github.com/thomasloven/hass-config/wiki/Lovelace-Plugins).

---

## `[[something]]` appears on the card

A placeholder with no value is left in place, so you see the literal text — or Home
Assistant complains about an unknown entity called `[[light]]`.

![A card showing a raw placeholder where the room name should be](images/unsubstituted-variable.png)

*`[[light]]` was given a value and `[[room]]` was not, so the room name is still the
placeholder. Here the instance passed `Room`, and the template asks for `room`.*

Causes, in order of likelihood:

1. **Typo.** The name in the template and the name in `variables` must match exactly, and
   they are case sensitive. `[[Light]]` ≠ `[[light]]`.
2. **No default and nothing passed.** Add it to the template's `default`.
3. **A word after the bar that is not a transform.** `|slug`, `|upper`, `|lower`, `|title`,
   `|kebab`, `|trim` and `|capitalize` are transforms, as are `|replace:`, `|prefix:`,
   `|suffix:`, `|max:` and `|map:` with an argument. Anything else after the bar is not
   recognised, and nothing is substituted — one unknown word leaves the whole placeholder
   alone rather than applying half the chain. See
   [Variables](Variables#asking-for-a-variable-in-a-different-shape). From v2.0.0 the
   template editor [says so while you write](Visual-Editors#placeholders-that-will-not-work-v200),
   with the step you probably meant.

> **Let the editor tell you.** If the template
> [describes its variables](Describing-Variables), the card editor names the ones with no
> value and no default, and the ones you have set that the template never reads — which
> catches both the typo and the missing value before you go looking.

> Seeing `[[light]]` with *"Unknown entity selected"* **inside the template editor** is
> expected — that editor is looking at the raw template. See
> [Visual Editors](Visual-Editors).

---

## "The template … doesn't exist"

The name could not be found on this dashboard.

![The card editor showing "No template exists with this name" under the template field](images/missing-template.png)

*The editor says so under the template field, and the preview gives the name it looked
for — quicker than reading the red card on the dashboard.*

- **Check the spelling** against the template's name.
- **Check where you defined it.** `decluttering_templates` must be at the **root** of the
  dashboard config, level with `views:` — not inside a view.
- **Check which dashboard.** Templates are per dashboard. A template on your main dashboard
  is invisible to your tablet dashboard unless you
  [borrow it](Sharing-Templates-Between-Dashboards).
- If the message mentions `decluttering_templates_from`, the borrowed dashboards were read
  and did not contain it either. Check the console for
  `could not read the dashboard "…"`, and check the URL path against
  *Settings → Dashboards* — it is the path in the address bar, not the title.

---

## "You must define one card, badge, element, or row in the template"

A template must contain **exactly one** of `card`, `badge`, `row`, `element`.

```yaml
# ❌ two content keys
my_template:
  card:
    type: tile
  row:
    entity: sensor.x
```

```yaml
# ❌ none - the content is at the wrong level
my_template:
  type: tile
  entity: sensor.x
```

```yaml
# ✅
my_template:
  card:
    type: tile
    entity: sensor.x
```

---

## "The list of variables must be an array of key and value pairs"

`variables` (and `default`) must be a **list**. Every entry needs a leading `-`.

```yaml
variables:
  - light: light.kitchen
  - room: Kitchen
```

---

## Invalid YAML around a variable

```yaml
entity: [[light]]      # ❌
entity: '[[light]]'    # ✅
```

A `[` at the start of a value begins a YAML list, so an unquoted placeholder that is the
whole value is a syntax error. Inside a longer string it is fine unquoted.

---

## A number is being treated as text

Make sure the placeholder is the **entire** value:

```yaml
grid_options:
  columns: '[[cols]]'          # ✅ whole value - stays a number
```

```yaml
grid_options:
  columns: 'col-[[cols]]'      # ❌ part of a string - becomes text
```

See [Variables](Variables#value-types).

---

## My CSS does nothing

Almost always because the selector cannot cross a shadow boundary.

```yaml
style: |
  ha-card { border: 2px solid red; }       # ❌ never matches
```

```yaml
style: |
  :host {
    --ha-card-border-color: red;
    --ha-card-border-width: 2px;
  }                                        # ✅
```

Style Home Assistant cards through **CSS custom properties**. Full explanation and a table
of what does and does not reach the card: [Styling](Styling).

---

## Changes to a borrowed template are not showing

Borrowed dashboards are read **once per page load** and cached. After editing a template on
the source dashboard, **refresh the browser** on the dashboards that borrow it.

See [Sharing Templates Between Dashboards](Sharing-Templates-Between-Dashboards).

---

## "gave up substituting variables after 10 passes"

A variable refers to itself, directly or through a chain:

```yaml
default:
  - name: '[[name]] light'     # ❌ refers to itself
```

```yaml
default:
  - a: '[[b]]'
  - b: '[[a]]'                 # ❌ cycle
```

Break the loop by introducing a separate name:

```yaml
default:
  - label: '[[name]] light'    # ✅
  - name: Kitchen
```

---

## "… is already registered by something else, skipping it"

Another card owns that type — normally the original `decluttering-card` running alongside
this one. Everything still works, but you are getting the other card's behaviour for
`custom:decluttering-card`. Remove the original: see
[Migrating from decluttering-card](Migrating-from-decluttering-card).

---

## "Could not retrieve the lovelace configuration."

The card could not find the dashboard configuration to read templates from. This happens
where there is no normal Lovelace dashboard around the card — some kiosk and embedding
setups, for example. Casting is handled.

---

## A templated card is the wrong size in a sections view

Set `grid_options` inside the template's `card`, not on the
`custom:decluttering-card-plus` instance. The card reports the wrapped card's options to
the layout, so they belong with the card they describe. See [Cards](Cards).

Before v1.10.0, cards that should have sat side by side could come out full width, every
other one in a section of tiles. The layout sometimes asked for the size before the card
had one. Update rather than setting `grid_options` on every card to work around it.

---

## A picture-elements marker is in the wrong place

Positioning (`top`, `left`) goes on the **instance**, in the `elements:` list. Appearance
goes in the template. Both are called `style`, which is confusing — [Elements](Elements)
has a table.

Remember that Picture Elements positions by the top-left corner. Add
`transform: translate(-50%, -50%)` to centre on the point.

---

## `for_each` renders nothing, or refuses

| Symptom | Cause |
| --- | --- |
| Nothing renders, no error | The list is empty. That is deliberate — an empty `for_each` renders nothing rather than failing |
| *for_each needs a template that defines a card* | The template defines a `row`, `badge` or `element`. Only cards can be stacked |
| Every copy looks the same | The items are not overriding what you think. A value in the card's own `variables:` is shared; an item's own value wins over it |
| The copies are stacked, not side by side | `columns` is absent or `1` |

See [Repeating a Template](Repeating-a-Template).

---

## A variable is set but nothing uses it

The card editor says *"This variable is set here but never used by the template"*.

The template does not contain `[[that_name]]` anywhere that gets substituted. Usually a
typo, or a leftover from an older version of the template. It is a warning, not an error —
an unused value does no harm beyond the confusion.

The mirror image, *"This variable is declared but never used in the template"*, appears in
the template editor for a declaration with no matching placeholder.

Note that a placeholder sitting inside the value of a variable **nothing refers to** is
never substituted, so it does not count as used. See
[Describing Variables](Describing-Variables#warnings).

To find every card on the dashboard doing this, open a template card's editor and look at
**Dashboard health** on the Where used tab
([Variables nothing reads](Visual-Editors#variables-nothing-reads-v200), v2.0.0+). If the
name changed in the template, [Rename a variable](Visual-Editors#renaming-a-variable-v200)
changes it in the cards too.

---

## The tab stops responding when a dashboard loads (v1.2.0+)

A template whose card uses **that same template** has no natural end: every level builds
the next one before any of them reach the page, so nothing in the layout ever gets the
chance to stop it.

From v1.2.0 the card refuses instead, and names the path round the loop:

> The template "room_tile" uses itself (room_tile → room_tile), which would never finish. A
> template cannot contain a card that uses it.

> These templates use each other in a loop (a → b → a), which would never finish. One of
> them has to stop using the next.

The fix is always the same: one of them has to stop calling the next. If you meant to nest
a *different* template, check the name — it is easy to paste a card and forget to change it.

On an older version, the only way out is to edit the dashboard's YAML somewhere other than
that tab: another device, the file editor, or the raw configuration editor reached before
the view loads.

## "Did you mean …?" (v1.2.0+)

A template name that does not exist now offers the closest one that does:

> The template "room_tiel" doesn't exist … Did you mean "room_tile"?

Usually that is a typo, or a template that was renamed. If the name you wanted is on
another dashboard, list that dashboard in
[`decluttering_templates_from`](Sharing-Templates-Between-Dashboards).

## Working out what a card actually built (v1.2.0+)

The editor's **Result** view shows this, but not when the card only misbehaves on a phone,
or in a view whose editor is awkward to reach. `debug: true` puts it on the dashboard
instead of the card:

```yaml
type: custom:decluttering-card-plus
template: room_tile
variables:
  - entity: light.hall
debug: true
```

![A card showing the configuration it built instead of the card](images/debug.png)

Anything still written as `[[name]]` there is a variable nothing gave a value to.

### As YAML: `debug: yaml` (v1.13.0+)

`debug: yaml` shows the same thing as YAML, which is easier to hold up against a card you
know works, or to paste straight back into a dashboard:

```yaml
type: custom:decluttering-card-plus
template: room_tile
variables:
  - light: light.living_room
  - room: Lounge
  - control: toggle
debug: yaml
```

![A card showing the configuration it built as YAML](images/debug-yaml.png)

The text can be selected and copied out of any card now, including one inside a card that
handles taps itself, such as button-card. On a picture element the debug view covers the
card from its top-left corner and scrolls, rather than being cut off by the card around it.

### In the browser console: `debug: console` (v1.13.0+)

`debug: console` leaves the card looking as it should and writes how it was built to the
browser console instead. Open the developer tools (F12) and look for a collapsed
`decluttering-card-plus:` entry. It lists:

- every variable, and where its value came from: the card, a `let:`, a default, the view,
  or the card around it
- what each placeholder turned into
- which options an empty variable took out
- the finished config, and how long building it took

A template card nested inside logs an entry of its own, labelled with the templates it sits
in, so you can see what each level was given. This one is a tile inside a `room_stack`
template, handed its room and icon with `inherit_variables`:

```text
▸ decluttering-card-plus: "light_tile" built in 0.4 ms (inside room_stack)
    Variables, and where each came from:
      light   light.living_room   this card
      room    Living Room         handed down
      icon    mdi:sofa            handed down
    Placeholders, and what each became:
      [[light]]        light.living_room
      [[room|upper]]   LIVING ROOM
      [[icon]]         mdi:sofa
      [[control?]]     nothing, so the option is taken out
    Taken out because a variable was empty: features[0].type ([[control?]] was empty), …
    Built: {"type":"tile","entity":"light.living_room","name":"LIVING ROOM","icon":"mdi:sofa"}
```

The time covers building the config, not Home Assistant drawing the card afterwards.

#### Telling cards apart: `name:` (v1.14.0+)

Ten cards from one template all log under its name. A card or its template can have a
`name:`, filled in with the card's own variables; a card's beats its template's. A card
nested in a logging card also says where it sits. With `name: '[[camera]]'` on a `camera`
template and `name: '[[ele_name]] button'` on the `ele_button` elements inside it:

```text
decluttering-card-plus: "back_yard" [camera] built in 0.1 ms
decluttering-card-plus: "but1 button" [ele_button] built in 0.2 ms (inside "back_yard" [camera], at elements[0])
decluttering-card-plus: "but2 button" [ele_button] built in 0.1 ms (inside "back_yard" [camera], at elements[1])
decluttering-card-plus: "back_yard" [camera] in full, with the cards inside it built
```

#### The whole card at once (v1.14.0+)

Each nested card builds after the card around it, once Home Assistant creates it, so the
outer entry shows its nested cards as the decluttering cards they are. The outermost card
waits for them and then logs one more entry, the last line above, with every nested card
replaced by what it built. A nested card that never builds - hidden, not shown yet, or in
error - is left as written and listed underneath, after a few seconds.

`debug: true` and `debug: yaml` log too, on top of showing what was built on the card.
Nothing inside a card showing its debug view is built, so those log only the one level.

### To send to someone else: `debug: report` (v2.0.0+)

The console entries read well in the developer tools and badly anywhere else, so asking for
help used to mean screenshots of collapsed objects. `debug: report` leaves the card looking
as it should, logs the same as `debug: console`, and adds a panel underneath holding all of it
as one Markdown text, with **Copy** and **Download** buttons, ready to paste into an issue or
a forum post:

```yaml
type: custom:decluttering-card-plus
template: door_camera
variables:
  - light: light.hallway
  - title: Front door
  - snapshot_url: http://admin:hunter22@192.168.1.40/snapshot.jpg?token=9f8e7d6c5b4a
  - stream_url: https://my-house.duckdns.org:8443/front
debug: report
```

It starts with the versions of the card, Home Assistant and your browser, then what the card
ended up as, then each build folded away under its own heading, with the template as written,
its variables, placeholders, warnings and result, the cards inside it included. If `strict:`
refuses the card, the reason comes first. Put it on the outermost card: a card inside it is in
its report already.

A card inside that takes a while to build, such as a camera card waiting on its stream, is
filled in when it arrives *(v2.3.1+)*: the report updates itself rather than showing the
card still unbuilt. Passwords, tokens, codes, pins, `Authorization` headers, coordinates,
webhook paths and MAC addresses are taken out before it is shown, but read it before you post
it anyway.

Each `with:` and `repeat:` fill gets a section of its own *(v2.3.2+)*, under the build it
belongs to: the item template's values as they ended up, and its own placeholders, with fills
inside fills nested below. `debug: console` logs the same.

#### Reading it on the card (v2.1.0+)

![The debug report opened on the card, formatted: the versions table, then the card as built](images/v210-debug-report.png)

*The camera card above, with Show the report opened.*

**Show the report** opens it on the card formatted, the way GitHub shows it once it is pasted
into an issue: the versions as a table, and the card as built straight under them, open. Each
build after that is folded, so the report stays short until you want the detail; click one to
open it. **Show the Markdown** switches to the text that Copy and Download give you, and
**Show it formatted** switches back.

Before v2.1.0 the report started with each template as written and the end result was at the
bottom. Now the first thing anyone reading it sees is the card that was actually built, which
is usually what the question is about.

Passwords, tokens, IP addresses, email addresses and hosts that could be recognised are
replaced before the text is shown: the value of any variable named like a secret
(`password`, `api_token`, `client_secret`, `webhook_id` and the like) wherever it turns up,
secret-looking keys in the configs, credentials and hosts in URLs, and the common token
formats. It cannot know every shape a secret takes, and entity ids, names and everything else
are left as they are, because they are usually what the problem is about, so read it through
before you post it.

#### What was taken out (v2.1.0+)

![The end of the card as built, with <redacted-host> and <redacted-credentials>@<redacted-ip> in the URLs, and the build below it folded](images/v210-debug-report-folded.png)

*The as-built card, with the address and the stream's host taken out, and the build folded under it.*

Each value that is taken out is marked with what it was, so the report still makes sense to
whoever reads it: `<redacted-ip>` for an IP address, `<redacted-host>` for a host name,
`<redacted-email>` for an email address, `<redacted-token>` for something in a known token
format, and `<redacted-credentials>` for the user name and password in a URL. A secret value,
or the value of a variable named like one, is plain `<redacted>`. A URL keeps its shape, so
`http://<redacted-credentials>@<redacted-ip>/snapshot.jpg` still says the camera wants a login
and an address, which may be the whole problem.

#### Leaving everything in: `redact: false` (v2.1.0+)

![The top of a report with redact: false, saying nothing has been taken out and not to post it anywhere public](images/v210-debug-report-unredacted.png)

When it is the real value you need to see, in your own report and for your own eyes, add
`redact: false` beside `debug: report`:

```yaml
type: custom:decluttering-card-plus
template: door_camera
debug: report
redact: false
```

Nothing is taken out, and the report says so at the top, in the panel and in the text itself,
so a copy cannot be mistaken for a safe one later. Keep it to yourself, and take the line out
again before you share a report with anyone.

## Making the warnings stop a card instead (v1.2.0+)

Nothing here normally stops a card rendering — a template can be edited after the cards
that use it, so a card that looks wrong now may be right in a moment. If you are building a
template for other people, you may want the opposite:

```yaml
type: custom:decluttering-card-plus
template: room_tile
strict: true
```

![A card refusing because a variable has no value](images/strict.png)

## "… is being repeated 50 times on one card" (v1.2.0+)

A console warning, not an error. A registry sweep that matches half the house builds half
the house, which reads as a broken dashboard rather than a big one. If it was deliberate,
ignore it; if not, [narrow the repeat](Repeating-a-Template#narrowing-what-it-matches-v120)
or put a `limit` on it.

## Still stuck

Open an issue at
[tempus2016/decluttering-card-plus/issues](https://github.com/tempus2016/decluttering-card-plus/issues)
with:

- your template definition and the card that uses it,
- what you expected and what you got,
- anything from the browser console (<kbd>F12</kbd>), or better, the card's
  [`debug: report`](#to-send-to-someone-else-debug-report-v200),
- your Home Assistant version and how you installed the card.
