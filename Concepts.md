# How It Fits Together

What the pieces are called, what each one is for, and where to read more. This page does not
teach any one thing in detail; it is the map. If you have used the card for a while and keep
hunting for where something lives, the [table at the end](#where-to-find-things) is for you.

```mermaid
flowchart TB
  subgraph lender["A lending dashboard, or the library"]
    lent["decluttering_templates: lent to every dashboard that borrows"]
  end
  subgraph dash["Your dashboard"]
    tpl["decluttering_templates:<br/>room_light, written once, with placeholders<br/>for the light and the room"]
    def["default: in the template<br/>decluttering_defaults: on the dashboard, a view or a section"]
    steps["Steps reshape a value as it goes in:<br/>title, slug, area, friendly_name, add"]
    c1["Card: template room_light<br/>variables: the kitchen light"]
    c2["Card: template room_light<br/>variables: the bedroom light"]
    rep["Card: template room_light<br/>for_each_from: every light"]
    b1["A tile for the kitchen"]
    b2["A tile for the bedroom"]
    bn["A tile per light"]
  end
  lent -. borrowed with decluttering_templates_from .-> tpl
  tpl --> c1 --> b1
  tpl --> c2 --> b2
  tpl --> rep --> bn
  def -. fill what a card leaves out .-> c1
  def -.-> c2
  steps -.-> tpl
```

One template, written once at the top; cards that name it and give it values; defaults for what
a card leaves out; steps that reshape a value on its way in; a repeat that fans one template
out over everything Home Assistant knows; and a dashboard that lends its templates to the
others. The rest of this page takes those one at a time.

---

## Templates and the cards that use them

Everything starts with two things:

- a **template**: a card (or badge, row…) written once, with `[[placeholders]]` where the
  details go;
- a **card that uses it**: `custom:decluttering-card-plus`, naming the template and giving
  the values to put in the placeholders.

```yaml
decluttering_templates:          # the template
  room_light:
    card:
      type: tile
      entity: '[[light]]'
      name: '[[room]]'

# ...and on a view, a card that uses it
type: custom:decluttering-card-plus
template: room_light
variables:
  light: light.kitchen_ceiling
  room: Kitchen
```

When the card builds, it takes the template, fills every placeholder, and shows what comes
out, exactly as if you had written the tile yourself. Change the template and every card
using it changes.

More: [Quick Start](Quick-Start), [Defining Templates](Defining-Templates),
[Using Templates](Using-Templates).

---

## Where templates live

| Where | Written as | Good for |
| --- | --- | --- |
| The dashboard's `decluttering_templates:` | YAML in the raw configuration editor | The usual place: every template in one block |
| A template card | `custom:decluttering-template-plus` on a view, shown only in edit mode | Editing a template visually, next to the cards using it |
| Another dashboard | `decluttering_templates_from:` names it | One set of templates for several dashboards |
| The library dashboard | a dashboard at the path `decluttering-templates` | Templates every dashboard gets without asking |

Templates you install from the shared collection or the built-in examples end up in one of
the first two. More: [Defining Templates](Defining-Templates),
[Sharing Templates Between Dashboards](Sharing-Templates-Between-Dashboards),
[Sharing a Template](Sharing-a-Template).

---

## What a template can build

A template holds exactly one kind of thing, named by its key, and that decides where a card
using it can go.

| Key | Builds | A card using it goes |
| --- | --- | --- |
| `card:` | a card | anywhere a card goes |
| `badge:` | a badge | in a view's `badges:` |
| `row:` | a row | in an Entities card's `entities:` |
| `element:` | an element | in a Picture Elements card's `elements:` |
| `group:` | several cards (or badges), laid out as if each were written there | anywhere a card goes |
| `item:` | a block for a list inside another template | nowhere on its own: `[[name|with:…]]` and `[[name|repeat:…]]` use it |

The same `custom:decluttering-card-plus` type is used in every one of those places. More:
[Cards](Cards), [Badges](Badges), [Rows](Rows), [Elements](Elements),
[List Entries](List-Entries).

**Strategies** are different: they are not templates, but they build whole sections, badges
or views from a description, repeating some of them. A view strategy writes a view; a section
strategy writes one section of a sections view; a dashboard strategy writes a whole dashboard.
Templated cards inside them work as usual. More: [Repeating Sections and Badges](Repeating-Sections).

One more kind, `dashboard:`, holds a whole dashboard: its title, its views and the cards in
them. A dashboard strategy's `page:` names it, and the dashboard becomes what it builds. More:
[Page Templates](Page-Templates).

---

## Where values come from

A placeholder's value can come from several places. They have different jobs:

| Written | Key | Who sets it | Can the card change it? | Use it for |
| --- | --- | --- | --- | --- |
| on the card | `variables:` | whoever adds the card | it is the card | what differs from card to card: the entity, the room |
| in the template | `default:` (or `defaults:`) | the template's author | yes | a sensible value when the card says nothing |
| in the template | `let:` | the template's author | no | values worked out from the others: `light.[[room\|slug]]_ceiling` |
| on the dashboard, a view or a section | `decluttering_defaults:` | whoever owns the dashboard | yes | house-wide choices: the accent colour, this view's room |
| on the dashboard, a view or a section | `decluttering_let:` | whoever owns the dashboard | no | values worked out the same way for every card |

One more key looks similar but is not a value at all:

| Written | Key | What it is |
| --- | --- | --- |
| in the template | `variables:` | **declarations**: a description of each variable (its label, the control the editor shows, whether it is required). Not values |
| on the dashboard | `decluttering_variables:` | declarations shared by every template |

So `variables:` means *values* on a card and *descriptions* in a template. A declaration can
carry a `default:` of its own, which counts as a default.

The same template, with a value from each place:

```yaml
decluttering_templates:
  room_tile:
    card:
      type: tile
      entity: '[[light]]'
      name: '[[room]] light'
      color: '[[accent]]'
    default:
      - accent: amber               # the template's author: when nothing else says
    let:
      light: light.[[room|slug]]    # worked out from room; nothing overrides it

views:
  - decluttering_defaults:
      accent: teal                  # this view's choice, nearer than the template's
    cards:
      - type: custom:decluttering-card-plus
        template: room_tile
        variables:
          room: Kitchen             # the card: what differs from card to card
      - type: custom:decluttering-card-plus
        template: room_tile
        variables:
          room: Bedroom
          accent: purple            # the card beats every default
```

![Two tiles from one template: Kitchen light in teal from the view's default, Bedroom light in purple from the card](images/concept-values.png)

*The kitchen takes the view's teal, which is nearer than the template's amber. The bedroom card
says purple itself. Both lights were worked out by `let`.*

When several give the same name a value, the order is: `let` first (nobody can override
it), then the card's `variables:`, then defaults, the nearest first (section, view, template,
dashboard). The full order is on [Placeholder Reference](Placeholder-Reference#which-value-wins).

More: [Variables](Variables), [Describing Variables](Describing-Variables).

---

## Placeholders and steps

A placeholder is `[[name]]`. Steps after a bar change what it gives:

| You want | Write | Gives |
| --- | --- | --- |
| the value as it is | `[[room]]` | `back garden` |
| the value reshaped | `[[room\|title]]` | `Back Garden` |
| a stand-in when nothing is set | `[[room\|default:Somewhere]]` | `Somewhere` |
| the option gone when nothing is set | `[[icon?]]` | no `icon:` key at all |
| something Home Assistant knows | `[[light\|area]]` | `Kitchen` |
| a little arithmetic | `[[index\|mul:12]]` | `36` |
| a yes or no | `[[compact\|bool]]` | `true` |

Steps run left to right and chain: `[[light|friendly_name|upper]]`. Every step, with an
example of each, is on [Placeholder Reference](Placeholder-Reference). To see what a chain
gives without touching a dashboard, use
[Try a placeholder](https://tempus2016.github.io/decluttering-card-plus/playground.html).

More: [Variables](Variables).

---

## Repeating

Four ways to get many of something from one template. The first three use the same
`for_each` and `for_each_from` keys; the fourth, `repeat:`, reads a variable holding a list
or a `for_each_from` mapping.

| You want | Use | Where it goes | Page |
| --- | --- | --- | --- |
| a card per item, in one card's space | `for_each` / `for_each_from` on a `custom:decluttering-card-plus` card | anywhere a card goes | [Repeating a Template](Repeating-a-Template) |
| a section or a badge per item | a view strategy | a view's `strategy:` | [Repeating Sections and Badges](Repeating-Sections) |
| a whole view per item | a dashboard strategy | the dashboard's `strategy:` | [Repeating Sections and Badges](Repeating-Sections#a-view-per-item-the-dashboard-strategy-v200) |
| an entry per item inside a card's own list (rows of an Entities card, buttons of a stack) | `[[name\|repeat:list]]` | in the template's content | [List Entries](List-Entries) |

`for_each` repeats over a list you write out. `for_each_from` repeats over what Home
Assistant knows: entities matching a pattern, areas, devices, floors, labels, the
dashboard's views, or a list a Jinja template works out. Each copy is given values of its
own (`entity`, `name`, `area`, `index`…). Every key is on
[Repeat Reference](Repeat-Reference).

A repeat is worked out when the card builds, and again when Home Assistant's registries
change (entities, devices, areas, floors, labels, categories). It is not live on every state change; for that, see
[`rebuild_on`](#when-the-card-builds).

---

## Variations without a new template

| You want | Use | Page |
| --- | --- | --- |
| one card slightly different from the template | `card:` (or `badge:`…) on that card, laid over what it builds | [Using Templates](Using-Templates#changing-one-card-without-a-new-template-v1120) |
| a family of templates sharing most of their content | `extends:` on the template | [Defining Templates](Defining-Templates#a-template-built-on-another-extends-v180) |
| a different template depending on the entity's domain | `template_by_domain:` on the card | [Using Templates](Using-Templates#a-template-per-domain-template_by_domain-v200) |
| an option on only when a variable says so | `[[x\|if:other]]`, `[[x?]]`, `[[x\|bool]]` | [Variables](Variables#keeping-a-value-only-while-another-variable-says-so-if-v1120) |
| a card that hides itself | Home Assistant's `visibility:` on the card | [Visibility](Visibility) |
| a template inside a template | a `custom:decluttering-card-plus` in the template's content, with `inherit_variables: true` to pass everything down | [Defining Templates](Defining-Templates#templates-inside-templates-inherit_variables-v1130) |

---

## When the card builds

The card fills in its template when the dashboard loads, when you edit it, and when what it
reads from Home Assistant's registries changes (an entity renamed, a device moved to another
area). It does **not** build again on every state change: a tile shows a live state because
the tile reads it, not because the template was filled in again.

When a template needs to change shape with a state (show a different card when the house is
in Away mode), list that entity in `rebuild_on:` on the card, and read it with
`[[input_select.house_mode|state]]`. More:
[Following an entity's state](Variables#following-an-entitys-state-rebuild_on-v200).

---

## Tools

| Tool | What it does | Page |
| --- | --- | --- |
| The card editor | Pick a template and fill in its variables with proper controls | [Visual Editors](Visual-Editors) |
| The template editor | Edit a template, see where it is used, rename, share, check the dashboard's health | [Visual Editors](Visual-Editors) |
| Template builder | Paste cards you already have and get the template they are copies of | [Trying It Out](Trying-It-Out) |
| Try a placeholder | See what each step of a chain gives, in the browser | [Trying It Out](Trying-It-Out) |
| `debug:` on a card | Shows or logs what the card built and where every value came from | [Troubleshooting](Troubleshooting#working-out-what-a-card-actually-built-v120) |
| The health card and badge | List every card on the dashboard pointing at a missing template or leaving a variable unset | [Health](Health) |

---

## Where to find things

| Looking for | Go to |
| --- | --- |
| a key you half remember | the [A to Z](https://tempus2016.github.io/decluttering-card-plus/A-to-Z.html), or the search box on the docs site |
| every key of the dashboard, a template, a declaration or the card | [Configuration Reference](Configuration-Reference) |
| every `[[placeholder\|step]]`, what it gives, what it does with an empty value | [Placeholder Reference](Placeholder-Reference) |
| every `for_each_from` key, and what each copy is given | [Repeat Reference](Repeat-Reference) |
| which value wins when several are set | [Placeholder Reference](Placeholder-Reference#which-value-wins) |
| how to write a template | [Defining Templates](Defining-Templates) |
| what goes on the card using it | [Using Templates](Using-Templates) |
| how values, defaults and `let` work | [Variables](Variables) |
| making a template easy for others to fill in | [Describing Variables](Describing-Variables) |
| a ready-made answer to a common problem | [Recipes](Recipes) |
| why something is not working | [Troubleshooting](Troubleshooting) |
