# Cards

The most common content type. A `card` template holds any dashboard card — built in,
custom, or a stack containing others — and can be used anywhere a card goes.

```yaml
decluttering_templates:
  room_light:
    card:
      type: tile
      entity: '[[light]]'
      name: '[[room]]'
      features:
        - type: toggle
```

```yaml
type: custom:decluttering-card-plus
template: room_light
variables:
  - light: light.living_room
  - room: Living Room
```

---

## Where cards can go

Anywhere Home Assistant accepts a card:

- a view's `cards:` list
- a section's `cards:` list in a sections view
- inside `vertical-stack`, `horizontal-stack`, `grid`, `conditional`
- inside another template

## Templating a whole stack

Cards are at their most useful when the thing you are repeating is complicated. This
template is a heading plus a two-column grid — five nested levels, written once:

```yaml
decluttering_templates:
  room_summary:
    card:
      type: vertical-stack
      cards:
        - type: heading
          heading: '[[room]]'
          icon: '[[icon]]'
        - type: grid
          columns: 2
          square: false
          cards:
            - type: tile
              entity: '[[light]]'
              name: Light
              features:
                - type: toggle
            - type: tile
              entity: '[[temperature]]'
              name: Temperature
    default:
      - icon: mdi:home-outline
```

Four rooms, four uses:

```yaml
- type: custom:decluttering-card-plus
  template: room_summary
  variables:
    - room: Living Room
    - icon: mdi:sofa
    - light: light.living_room
    - temperature: sensor.living_room_temperature

- type: custom:decluttering-card-plus
  template: room_summary
  variables:
    - room: Kitchen
    - icon: mdi:silverware-fork-knife
    - light: light.kitchen
    - temperature: sensor.kitchen_temperature

# …and so on
```

![Four room summary cards, each a heading and a two-tile grid](images/overview.png)

## A set of cards as one card: `group:` (v1.14.0+)

Cards in a stack are sized by the stack, so a template holding a heading and three tiles in
a `vertical-stack` shows the tiles one under another, not two to a row as the section would.
`group:` in place of `card:` holds the cards without a stack. Each one gets the place in the
section it would have had written out on its own, `grid_options` and all:

```yaml
decluttering_templates:
  room:
    default:
      - room: kitchen
    group:
      cards:
        - type: heading
          heading: '[[room]]'
        - type: custom:decluttering-card-plus
          template: light_tile
          variables:
            - entity: 'light.[[room]]'
        - type: tile
          entity: 'sensor.[[room]]_temperature'
        - type: tile
          entity: 'sensor.[[room]]_humidity'
```

```yaml
- type: custom:decluttering-card-plus
  template: room
  variables:
    - room: bedroom
```

![The same four cards as a vertical-stack and as a group: the stack puts the two sensor tiles one under another, the group puts them side by side](images/group.png)

The group fills the width of its section, unless it [says otherwise](#sizing-the-group-itself-v1152),
and lays its cards out on the section's own grid, so a wider section gives them more room
the same way it would anyway. Variables reach the
cards in a group like any other content, and the group's `default:` covers the defaults for
the whole set. `for_each` repeats the whole group, one copy under another.

`cards:` can be left out and the list written straight under `group:`. This does the same
as the template above:

```yaml
decluttering_templates:
  room:
    group:
      - type: heading
        heading: '[[room]]'
      - type: tile
        entity: 'sensor.[[room]]_temperature'
```

Write it with `cards:` when you also want [`grid_options`](#sizing-the-group-itself-v1152)
on the group, since a bare list has nowhere to put them. A `group:` that is neither a list
nor has a `cards:` list gives the error *group: needs a list of cards, written under
cards:*.

On the dashboard the group is still one card: it is dragged, edited and deleted as a whole.
Outside a sections view its cards go one under another, which is where they would be in a
masonry column anyway.

When every card in a group is hidden by its `visibility`, the group hides too *(v1.15.0+)*,
so a section with nothing else in it disappears the way it would with the cards written out.
A group with no cards at all is left in place.

### Hidden cards, in edit mode (v2.1.0+)

![The Hall group in edit mode: Light and Temperature tiles, a dimmed Front door open tile, and +1 hidden outside edit mode under them](images/v210-group-edit-mode.png)

Edit mode shows every card, hidden or not, which is what lets you edit one whose conditions
are not met just now. In a group that made it hard to see what the dashboard really shows, so
a card its `visibility` hides outside edit mode is dimmed, and the group says under its cards
how many that is: here the Front door open tile only appears when the door is open. Outside
edit mode nothing changes.

A whole section can become a group template from the template editor *(v2.1.0+)*, and a
group's cards can be dragged into order there; see
[Visual Editors](Visual-Editors#declutter-a-whole-section-v210).

The same template in a view's badges is a set of badges *(v1.15.0+)* — see
[Badges](Badges#a-set-of-badges-as-one-badge-v1150).

### Sizing the group itself (v1.15.2+)

`grid_options` on the `group:` sizes the group in its section, the same way it sizes any
card. It can take variables, so a repeated group can give each copy its own width:

```yaml
decluttering_templates:
  room_tile:
    default:
      - width: 6
    group:
      grid_options:
        columns: '[[width]]'
      cards:
        - type: tile
          entity: '[[entity]]'
          grid_options:
            columns: full
```

```yaml
- type: custom:decluttering-card-plus
  template: room_tile
  for_each_from:
    domain: light
    overrides:
      light.bedroom:
        width: 12
```

![A section of light tiles from one repeated group: Bedroom takes the whole row, and Hallway, Kitchen and Living Room sit two to a row](images/group-grid-options.png)

Each copy takes half the section, two to a row, and the one overridden to 12 takes the whole
row. The `grid_options` of the cards inside the group still size them within the group.

- A group used once is sized the same way: `grid_options: { columns: 6 }` makes it half the
  section rather than all of it.
- A `grid_options` written at the top of the template, or on the card using it, sizes the
  whole card and is the same for every copy. Placeholders there are not filled, so a
  size that comes from a variable goes inside `group:`.
- Copies laid out with `columns:` go in a grid card of their own, which leaves the group's
  `grid_options` unread.

## One card, a different template per domain (v2.0.0+)

A repeated card over a mix of entities can give each kind its own template, the lights a
toggle tile and the sensors a graph, with `template_by_domain:` in place of `template:`:

```yaml
type: custom:decluttering-card-plus
template_by_domain:
  light: light_tile
  sensor: sensor_graph
  default: plain_tile
for_each_from:
  area: Living Room
```

![Light tiles with toggles, temperature graphs and plain tiles for binary sensors, all from one repeated card](images/v200-template-by-domain.png)

*Each copy picks its template by the domain of its entity.*

See [Using Templates](Using-Templates#a-template-per-domain-template_by_domain-v200) for how
the choice is made and what happens to a domain with no entry.

## Grid options in sections views

A card's `grid_options` are passed through to the layout, so templated cards size
themselves exactly as they would if you had written them inline.

Combine that with a variable and the width becomes part of the template's interface:

```yaml
decluttering_templates:
  sized_tile:
    card:
      type: tile
      entity: '[[entity]]'
      name: '[[name]]'
      hide_state: true
      grid_options:
        columns: '[[cols]]'
        rows: 1
    default:
      - cols: 6
```

```yaml
- type: custom:decluttering-card-plus
  template: sized_tile
  variables: [{ entity: sensor.solar_power, name: Solar, cols: 12 }]
- type: custom:decluttering-card-plus
  template: sized_tile
  variables: [{ entity: sensor.house_power, name: House, cols: 6 }]
- type: custom:decluttering-card-plus
  template: sized_tile
  variables: [{ entity: sensor.kitchen_temperature, name: Kitchen, cols: 4 }]
```

![One template rendered at twelve, six and four columns](images/sections.png)

`'[[cols]]'` is a whole value, so the number stays a number — see
[Variables](Variables#value-types).

This only works inside `card:`. A `grid_options` beside `card:` at the top of the template,
or on the `custom:decluttering-card-plus` card, sizes the card too and wins over the one
inside, but it is taken as written, with no placeholders filled. See
[Styling](Styling#asking-for-a-size-once-v120).

Cards that use the older layout API are supported too; whichever one the wrapped card
implements is the one that gets reported.

## Cards that resize themselves

A card set to fill its container — a tile with `vertical: true` in a fixed-height grid, for
example — measures itself against the space the layout gave it, not against the wrapper.
Templated cards behave the same as inline ones here.

## Cards that hide themselves

If the wrapped card hides itself — through `visibility` conditions, a conditional card with
no matching condition, an inline style, a stylesheet rule or the `hidden` attribute — the
wrapper collapses with it and leaves no gap in the layout.

See [Visibility](Visibility).

## Dividers

`type: divider` inside an Entities card is technically a row rather than a card. It is
handled correctly whichever key you put it under.

---

## Reference

The keys this page uses. A template can carry more (`let:`, `description:`, `name:`,
`publish:` and others), and so can the card.

| Key | Where | Description |
| --- | --- | --- |
| `card:` | template | The card configuration, with `[[variables]]` |
| `group:` *(v1.14.0+)* | template | In place of `card:`: a list of cards laid out on the section's grid, written under `cards:` or as a bare list — see [above](#a-set-of-cards-as-one-card-group-v1140) |
| `default:` | template | Fallback variable values, as a list (`- name: value`) or a mapping |
| `style:` | template | CSS to inject — see [Styling](Styling) |
| `grid_options:` *(v1.2.0+)* | template | The size in a sections view for every card using the template. Placeholders are not filled here — see [Styling](Styling#asking-for-a-size-once-v120) |
| `extends:` *(v1.8.0+)* | template | A template, or *(v2.0.0+)* a list of them, to start from — see [Defining Templates](Defining-Templates#a-template-built-on-another-extends-v180) |
| `deprecated:` *(v2.0.0+)* | template | `true`, or a message saying what to use instead — see [Defining Templates](Defining-Templates#retiring-a-template-deprecated-v200) |
| `examples:` *(v2.0.0+)* | template | Variable sets the template is checked and previewed with — see [Defining Templates](Defining-Templates#showing-how-it-is-used-examples-v200) |
| `on_error:` *(v2.0.0+)* | template or instance | A card to show, or `hide`, when building fails; the instance's wins — see [Using Templates](Using-Templates#when-a-card-cannot-be-built-on_error-v200) |
| `template:` | instance | Name of the template |
| `template_by_domain:` *(v2.0.0+)* | instance | A template per entity domain, plus `default:` — see [Using Templates](Using-Templates#a-template-per-domain-template_by_domain-v200) |
| `variables:` | instance | Values to substitute, as a list (`- name: value`) or a mapping |
| `card:` *(v1.12.0+)* | instance | Laid over what the template builds, as written; lists can be edited with `__append__` and co *(v2.0.0+)* — see [Using Templates](Using-Templates#editing-a-list-instead-of-replacing-it-v200) |
| `style:` | instance | Extra CSS, appended after the template's |
| `grid_options:` *(v1.2.0+)* | instance | The size in a sections view; beats the template's. Placeholders are not filled here |
| `fit:` *(v1.1.0+)* | instance | `contents` gives up the card's own box — see [Styling](Styling#when-a-card-comes-out-spread-across-the-row-v110) |
| `for_each:`, `for_each_from:` | instance | One copy of the template per item, or per thing Home Assistant knows about — see [Repeating a Template](Repeating-a-Template) |
| `empty:` *(v1.2.0+)* | instance | A card to show when a repeat makes no copies. Used exactly as written: placeholders in it are not filled |

Every key, with an example of each, is in the
[Configuration Reference](Configuration-Reference#customdecluttering-card-plus).

---

→ [Badges](Badges) · [Rows](Rows) · [Elements](Elements)
