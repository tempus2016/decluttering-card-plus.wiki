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
  templates *those* call. A bundle arrives working rather than with a note about what else to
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
  install yourself, and any template it calls that it does not bring and you do not have.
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
| Its `style` block | Custom cards it uses — they install those themselves |
| The templates it calls, under `includes:` *(v1.6.0+)* | Anything it calls that could not be found — named in a comment instead |
| A note naming custom cards it needs | |

---

## See also

- [Sharing Between Dashboards](Sharing-Templates-Between-Dashboards) — the same templates across your own dashboards
- [Visual Editors](Visual-Editors) — the rest of the editor
- [Defining Templates](Defining-Templates) — what a template is made of
