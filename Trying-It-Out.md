# Trying It Out

Five ways to find out what to write before you build anything real: one that makes a
template from cards you already have, one that shows what a placeholder gives back, one that
builds a whole card from your templates, a page of real cards to look at, and a dashboard you
paste in to try placeholders against your own Home Assistant.

---

On this page:

- [Template builder](#template-builder)
- [Try a placeholder](#try-a-placeholder)
- [Try a template](#try-a-template-v2100)
- [Live demo](#live-demo-v350)
- [The placeholder sandbox dashboard](#the-placeholder-sandbox-dashboard)

## Template builder

**[Open the template builder](https://tempus2016.github.io/decluttering-card-plus/builder.html)**

Paste the cards you already have, the way the card editor or the raw configuration editor
shows them. A list of cards, a view or a whole dashboard all work, and cards inside stacks
are found too. It finds the ones that are copies of each other and gives back two things:
the `decluttering_templates:` block, and the cards that replace yours.

Copies are not always exact. If three tiles have an `icon` and the fourth does not, the
template gets `icon: '[[icon?]]'`, and the fourth card just does not pass one - see
[A variable the template can do without](Variables#a-variable-the-template-can-do-without-v110).
Cards it cannot make a template from are listed with the reason, and for a card that is
nearly a copy of another it says what only one of them has, which is usually the one thing
to change.

It does the same work as [Find similar cards](Visual-Editors#similar-cards-v200) in the
editor, without needing the card installed. Nothing you paste leaves your browser.

![The template builder with four tiles pasted in: it found one template, light_tile_card, with entity, name and an optional icon, and starts writing out what to paste](images/try-builder.png)

*The page's own example: four tiles, three with an icon. One template comes back, with
`icon` marked optional, and the cards to paste in their place.*

### Nothing to paste yet

The same page can write a template from a description instead. Say what it makes - cards,
badges or rows of an Entities card - and which card, tick what changes from one copy to the
next (the name, the icon, the colour, the page it opens, or any other setting by name), and
list the entities. Ticking the extras adds a `visibility` condition that hides a copy while
its entity is unavailable, `variables:` declarations so the visual editor shows a field for
each variable, or one card that repeats the template with
[`for_each`](Repeating-a-Template) instead of a card per copy.

The template and the cards are written as you answer, and under them a line for each part
saying what it is, with a link to where it is written up here.

## Try a placeholder

**[Open Try a placeholder](https://tempus2016.github.io/decluttering-card-plus/playground.html)**

Give it some variables and a placeholder, and it shows what comes out at each step of the
chain, and whether that is text, a number, true or false, or a list. For
`[[count|add:[[offset]]|mul:2]]` with `count: 3` and `offset: 2`:

| Step | Gives | As |
| --- | --- | --- |
| `count` | `3` | a number |
| `\|add:[[offset]]` | `5` | a number |
| `\|mul:2` | `10` | a number |

The type matters when the placeholder is the whole value of an option -
`columns: '[[count]]'` gets the number, not the text. Inside a longer piece of text
everything becomes text, and the page shows both. See [Value types](Variables#value-types).

![Try a placeholder with count: 3 and offset: 2 typed in and the placeholder above entered: 10 as a number for a whole value, "10" as text inside text, then count, add and mul step by step](images/try-placeholder.png)

*The example above, typed in. The chips under the placeholder box are other things to try.*

It runs the card's own code, so what it shows is what a card gets. The steps that ask Home
Assistant - `area`, `state`, `friendly_name` and the rest - read a made-up house described on
the page, because a web page has no Home Assistant: 22 entities, lights, temperature and
humidity sensors, doors and motion, in rooms on two floors, with a few labels. To try
placeholders against your real Home Assistant, use the sandbox below.

### Your own entities and item templates (v2.10.0+)

Two boxes under the result take more.

**Your own entities** adds test entities to the sample house, one entry each. `domain:` is all
an entry needs. `count: 20` makes twenty, numbered `01` to `20` wherever `[[index]]` is
written. Areas, floors and labels are found by id or by name, and made when there is none.
Tick **Only these** to leave the sample house out.

**Item and function templates** takes templates with an `item:` body, written as under
`decluttering_templates:`, so `[[name|with:...]]` and `[[name|repeat:list]]` fill in as they
do on a dashboard, with their `default:`, `let:` and `extends:`. A template with a
`function:` goes here too, and is then a step of its own.

![The two boxes on Try a placeholder: Your own entities with porch_light and two numbered porch lamps in an area called Porch, 3 of yours, 25 in the house altogether; Item and function templates with light_row, Templates here: light_row](images/v2100-try-own-entities.png)

*With `lights: {area: Porch}` as the variables, `[[light_row|repeat:lights]]` gives a list
of three: Porch lamp 01, Porch lamp 02 and Porch Light, each with its entity. The Porch area
did not exist in the sample house, so it was made.*

### Sharing an example (v2.10.0+)

The page's address follows what is in the boxes, so **Copy link**, or the address bar, gives a
link that opens the page with the same example in it. All of it is after the `#`, which your
browser never sends anywhere. [The example above](https://tempus2016.github.io/decluttering-card-plus/playground.html#placeholder=%5B%5Blight_row%7Crepeat%3Alights%5D%5D&variables=lights%3A%0A%20%20area%3A%20Porch&entities=porch_light%3A%0A%20%20domain%3A%20light%0A%20%20area%3A%20Porch%0Aporch_lamps%3A%0A%20%20domain%3A%20light%0A%20%20count%3A%202%0A%20%20name%3A%20Porch%20lamp%20%5B%5Bindex%5D%5D%0A%20%20area%3A%20Porch&templates=light_row%3A%0A%20%20item%3A%0A%20%20%20%20entity%3A%20'%5B%5Bentity%5D%5D'%0A%20%20%20%20name%3A%20'%5B%5Bname%5D%5D') is one such link.

A link can be written by hand too, for a page that wants a "try it" link:
`playground.html#placeholder=...&variables=...`, with `entities=`, `templates=` and `only=1`
as well if they are wanted, each URL-encoded.

## Try a template (v2.10.0+)

**[Open Try a template](https://tempus2016.github.io/decluttering-card-plus/try-template.html)**

Put your templates in the first box and a card that uses one in the second, and the page runs
the card's own build on them. The templates can be written with `decluttering_templates:` or
without it, or be a whole dashboard's YAML; `decluttering_defaults:` and `decluttering_let:`
beside them work as on a dashboard, and card, item and function templates all go there. The
card is as it sits on the dashboard, with its `variables:` and anything else a card takes,
such as `for_each:` or `template_by_domain:`.

It shows the YAML the card hands Home Assistant, with every card of ours inside it built too,
what the card warned about, and the [debug report](Debug-Report) `debug: report` would give.
Above that is a plain stand-in for the card editor's form, made from the template's declared
variables: each field's default worked out, the fields `show_if` and `hide_if` hide, and their
groups. Changing a field writes it into the card box and builds again; emptying it takes it
out, so its default applies.

![Try a template with the page's own example: the card editor stand-in with entity set by the card, show_name unset and building with true, name building with Kitchen ceiling, and colour and size under Looks; then What it builds, nothing to say, and the YAML Home Assistant is handed: a tile for light.kitchen_ceiling named Kitchen ceiling, colour amber, columns 6](images/v2100-try-template.png)

*The page's own first example: a light tile with a default, a `show_if` and a group.*

It reads the same sample house as Try a placeholder, and takes your own entities in a box of
its own. A state is read only for entities the card lists in `rebuild_on`, as on a dashboard,
unless you tick **Every state readable**.

To share an example, copy the link: the boxes travel in it as they do on Try a placeholder. A
big template makes a long link, and a public gist travels better. Put `templates.yaml`,
`card.yaml` and `entities.yaml` in it, any of them, or one YAML file with
`decluttering_templates:`, `card:` and `entities:` keys, and send
`try-template.html#gist=<id>`; the page also loads a gist by id or address from its **Load a
gist** box. It only reads gists, without logging in.

*(v3.5.0+)* A link with `all=1` opens with **Every state readable** ticked, and a `+` typed into
a link by hand stays a plus sign, as in `add:+1`, rather than turning into a space.

What it does not do:

- It runs the card's build, not the cards it builds: nothing is drawn, and a card of Home
  Assistant's or someone else's is only its YAML.
- `for_each_from:`, `options_from:` and a `repeat:` over a registry source read the sample
  house, not your Home Assistant, and a `for_each_from:` with a Jinja `template:` does not
  build at all.
- Steps that check what is installed know of nothing installed.
- `variables_mobile:` is not laid over, and section and view `decluttering_defaults` do not
  apply; the dashboard's do.

## Live demo (v3.5.0+)

**[Open the live demo](https://tempus2016.github.io/decluttering-card-plus/live-demo.html)**

Real cards on a made-up house, running in your browser, with the YAML they are built from
underneath. There is nothing to install first.

![The Live demo's Rooms tab: a badge per light, and a section per area with a tile for each of its entities](images/v350-live-demo.png)

The card also works inside Home Assistant's own live demo elements, `ha-embed-dashboard` and
`ha-embed-view` from `https://demo.home-assistant.io/embed.js`, on any web page. Load the card
from `https://tempus2016.github.io/decluttering-card-plus/assets/card/decluttering-card-plus.js`
after `embed.js`, and put the templates in the embedded dashboard's `decluttering_templates:`.
A lone `ha-embed-card` has no dashboard, so it has no templates either. With several embeds on
one page, they all read the first one's templates.

## The placeholder sandbox dashboard

A dashboard that is not meant to be kept: each card is a list of placeholders, each shown
as you write it and what it turns into, using values you set at the top and your own Home
Assistant. Text, numbers, lists and mappings, stand-ins for what nothing set, `if:`, and
everything you can ask Home Assistant. It needs v2.0.0 or later.

1. Make a new dashboard and open its raw configuration editor (three dots, **Raw
   configuration editor**).
2. Paste in
   [examples/playground-dashboard.yaml](https://github.com/tempus2016/decluttering-card-plus/blob/main/examples/playground-dashboard.yaml)
   and save.
3. Change the values under `decluttering_defaults` and watch the cards follow.

![The sandbox dashboard: cards titled Your values, Text, Numbers, Lists and mappings, Only while another says so, When there is nothing to give, Your turn and Asking Home Assistant, each line a placeholder as written and what it gave](images/try-sandbox.png)

*The sandbox with `entity` set to a kitchen light. Every line is a placeholder as written,
then what it turned into.*

```yaml
decluttering_defaults:
  entity: sun.sun
  text: Back Garden lights
  messy: '  hall light  '
  room_id: living_room
  number: 7
  offset: 2
  decimal: 21.456
  list: [kitchen, hall, study]
  csv: 'a, b, c'
  level: warning
  colours:
    error: red
    warning: amber
    good: green
  mode: night
  empty: ''
```

Set `entity` to one of your lights. `sun.sun` works anywhere, but it has no area, device or
floor, so those lines stay as written, which is what a placeholder does when Home Assistant
has nothing to give. Put the same entity in `rebuild_on` on the "Asking Home Assistant"
card too: `|state` only reads entities a card lists there - see
[Following an entity's state](Variables#following-an-entitys-state-rebuild_on-v200).

To try your own, edit the "Your turn" template. Each line shows what was written by
escaping it, `[[!text|upper]]`, and a placeholder inside another needs its own `!`:
`[[!count|add:[[!offset]]]]`. See [Writing `[[` and meaning it](Variables#writing--and-meaning-it-v110).

---

## Next

- [Variables](Variables) - everything a placeholder can do
- [Recipes](Recipes) - worked examples to copy
