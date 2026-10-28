# Sharing a Template

[Sharing Between Dashboards](Sharing-Templates-Between-Dashboards) covers reusing your own
templates across your own dashboards. This page is about handing one to somebody else — a
forum post, a Discord message, a gist — and taking one somebody hands you.

A template card's visual editor has a **Share** tab. The top half writes the template out as
YAML; the bottom half takes YAML in. Below that, templates other people have posted can be
browsed and installed without copying anything *(v1.15.0+)*.

![The Share tab of the template editor](images/share-tab.png)

---

## Exporting

Open the template card in the editor, go to **Share**, and copy what is in the Export box.
**Copy to clipboard** does it in one click.

### As a file (v2.1.0+)

![The end of the Export box, with Copy to clipboard, Download and Copy as a post under it](images/v210-share-export.png)

**Download** saves the same text as a `.yaml` file named after the template, `room_tile.yaml`,
for sending as an attachment or keeping a copy of beside your backups.

A template is only ever as portable as the things it is built from, and YAML on its own cannot
tell you what those are — so the export says, in comments:

```yaml
# Requires these custom cards: custom:mushroom-template-card
type: custom:decluttering-template-plus
template: room_tile
default:
  - entity: sun.sun
card:
  type: custom:mushroom-template-card
  entity: "[[entity]]"
includes:
  my_button_base:
    type: custom:decluttering-template-plus
    template: my_button_base
    card:
      type: button
```

![The Share tab export box, with the called template carried under includes](images/editor-export-includes.png)

What that tells the recipient:

- **Custom cards they need installed.** This one will not render without Mushroom.
- **The other templates it calls come with it** *(v1.6.0+)*, under `includes:`, and so do the
  templates *those* call, and the ones it is built on with `extends:`. A bundle arrives working rather than with a note about what else to
  find. Before v1.6.0 an export carried exactly one template and named the rest in a comment;
  anything that still cannot be found is named that way now.

Those lines are ordinary YAML comments. They can be pasted back in as they are, and Home
Assistant ignores them.

A template's `description:` and its
[variable declarations](Describing-Variables) travel with the export, so a template that
describes itself arrives self-documenting — whoever imports it gets the same labels, helper
text and entity pickers you do. Worth doing before sharing one.

> The exported block keeps its `type:`, so it is also just a card. Anyone can paste it straight
> into a view in the raw configuration editor instead of using the Share tab at all.

---

## Importing

Paste what you were given into the Import box and press **Import**.

![The Import box, empty, with Open a file and Import under it](images/v210-share-import.png)

Or *(v2.1.0+)* press **Open a file** and pick a `.yaml` (or `.json`) file someone sent you.
It is read into the Import box, so you can see what it is before you press **Import**, and
it goes through the same checks as a paste.

- It **replaces the template card you are editing**, so start from a new *Decluttering Template
  Plus* card unless you mean to overwrite an existing one.
- **Nothing is written to your dashboard until you save the card**, in the usual way. Cancel and
  nothing happened.
- If the incoming template has the **same name** as one you already have, the editor says so and
  waits for you to press Import a second time. Two templates sharing a name means only one of
  them is ever used, so this is deliberately a two-step.
- Or press **Import as a copy** *(v1.6.0+)*, which takes the next free name — `room_tile_2` —
  and leaves the one you already had untouched. Useful when you want to compare the two
  rather than choose blind.

If the paste is not a template at all, or is not valid YAML, the editor says that instead of
importing anything.

### A paste is checked like a shared post (v2.0.0+)

![The Import box with a pasted garage template, warning that it calls cover.open_cover, and an Import anyway button](images/v200-import-risks.png)

*A pasted template that opens the garage when pressed: the first press says so, the second imports it.*

A template pasted into the Import box gets the same scan as
[one picked from the shared list](#templates-other-people-have-shared-v1150): the services it
calls when pressed, addresses outside Home Assistant, embedded web pages, JavaScript or Jinja.
When it finds anything, the first press of **Import** lists it, beside any name clash, and
**Import anyway** goes ahead. A paste with nothing to warn about is still one press.

A `source:` line in a paste, saying which shared post it came from, is taken off before
anything is kept, so a pasted template cannot claim a post it was never installed from.

---

## Templates other people have shared (v1.15.0+)

The project's GitHub has a discussion category,
[Share your templates](https://github.com/tempus2016/decluttering-card-plus/discussions/categories/share-your-templates),
for posting templates. The bottom of the Share tab reads it.

![Shared by others, with a front-door template picked: what it is, a link to the post, a warning that it calls lock.unlock, reaches an outside address and embeds a web page, and the whole template open underneath](images/share-community.png)

- **Nothing is fetched until you press Load shared templates.** Opening the editor, or the
  Share tab, never reaches the internet. The list is kept for six hours after that; **Check
  for new ones** asks again.
- **Pick one and it says what it needs** before anything happens: the templates it carries
  with it under `includes:`, which are installed alongside it, any custom cards you need to
  install yourself *(from v2.0.0 only the ones you do not have, see below)*, and any template
  it calls that it does not bring and you do not have.
- **It says what the template would do once installed** *(v1.15.1+)*: the services it
  calls when something on it is pressed, any address outside Home Assistant it reaches,
  whether it embeds a web page, and whether it carries JavaScript or Jinja, which run with
  your login. A template that does none of those shows no warning. The list is read off the
  YAML, so it is a prompt to look, not a verdict - a lock template calls `lock.unlock`
  because that is its job.
- **What it defines** opens the whole template, open from the start *(v1.15.1+)*. Nobody
  reviews what is posted, so read it before installing — **Read the post** goes to the
  discussion, where the author explains it and anyone who tried it may have said how it went.
- **A template it brings cannot take over one you borrow** *(v1.15.1+)*: `includes:` that
  clash with a name from a [dashboard you borrow from](Sharing-Templates-Between-Dashboards)
  are left out, as ones you already have here always were.
- **Install into** and the second press work as they do for the
  [built-in examples](Visual-Editors#starting-from-something-v120): a template card on this
  view, or the dashboard's `decluttering_templates:`.
- **A name you already have is never overwritten.** The button says **Install as
  room_card_2** instead, and the shared template goes in under that name. Templates it carries
  that you already have are left exactly as they are.

A post only appears if its first YAML block is a template the Import box would accept. If it
is not in the list, that is usually why. A post over 64 KB, or one whose YAML uses anchors
and aliases to balloon when read, is left out too *(v1.15.1+)*.

GitHub allows 60 requests an hour from one address without signing in, shared with anything
else on your network that asks. If you hit that, the editor says when to try again and keeps
showing the list it last fetched.

### Custom cards you do not have (v2.0.0+)

![A shared graph template warning that it needs mini-graph-card, which isn't installed](images/v200-shared-missing-card.png)

*This shared graph needs mini-graph-card, which this browser does not have.*

Before installing from the shared list or the built-in examples, the custom cards a template
is built from that this browser has no card for are named in a warning. It never blocks the
install, since installing may be the first step of setting that card up, but cards using the
template show an error until the custom card is installed.

### Checking for updates (v2.0.0+)

![Installed from shared templates: front_door has an update, with the diff of what would change and a warning that the new version calls lock.unlock](images/v200-shared-update.png)

*The post was edited after `front_door` was installed, and the new version unlocks the door on a tap.*

A template installed from a post remembers where it came from, under `source:`: the
discussion, when the post was last edited, the template's name in the post and who posted
it. Substitution never reads it. The Share tab lists the templates on this dashboard
installed that way, under **Installed from shared templates**.

**Check for updates** asks GitHub, only when pressed, and marks each one **Up to date**,
**Update available** or **No longer in the shared list**. It compares when the post was last
edited, not the content, so a template you changed after installing is not mistaken for a new
version. A post now under a different account is reported as such and offers no update.

An available update shows what would change as a diff, and the same warnings an install
gets, narrowed to what is new against your copy when anything is. **Update**, pressed twice,
replaces the template wherever it is defined. The cards using it are not touched, and any
change you made to the template itself is lost. It can be
[undone](Visual-Editors#undoing-the-last-rewrite-v200) like any other rewrite.

---

## Posting yours for everyone (v1.15.0+)

1. In the Share tab, press **Copy as a post**. It copies the template's description, the
   notes about what it needs, and the export in a YAML block — exactly what the list reads
   back.
2. Press **Open GitHub**, which starts a new discussion in Share your templates.
3. Give it a title that says what it does, paste, and add anything worth knowing.

The title is what people see in the list, so "Room card with lights and climate" works better
than the template's name. Editing the post later updates what everyone gets the next time
their list refreshes.

---

## What travels and what does not

| Travels | Does not |
| --- | --- |
| The template's `type`, name, `default` values and content | Entities it points at — the recipient's `light.kitchen` is not yours |
| Every other key it carries: `style`, `variables`, `let`, `description`, `extends` and the rest. `defaults:` goes out folded into `default:`, which every version of the card reads | Custom cards it uses — they install those themselves |
| The templates it calls or `extends`, under `includes:` *(v1.6.0+)* | Anything it calls that could not be found — named in a comment instead |
| A note naming custom cards it needs | Which shared post it was installed from, its `source:` *(v2.0.0+)* |

---

## See also

- [Sharing Between Dashboards](Sharing-Templates-Between-Dashboards) — the same templates across your own dashboards
- [Visual Editors](Visual-Editors) — the rest of the editor
- [Defining Templates](Defining-Templates) — what a template is made of
