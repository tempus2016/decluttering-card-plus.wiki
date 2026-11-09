# Styling

The `style` option injects CSS, with your variables substituted into it. That means a
template can expose its colours and dimensions as variables, and each instance can look
different without `card-mod` or any other helper.

```yaml
decluttering_templates:
  fancy_room:
    card:
      type: tile
      entity: '[[light]]'
      name: '[[room]]'
      features:
        - type: toggle
    style: |
      :host {
        --ha-card-border-color: [[accent]];
        --ha-card-border-width: 2px;
        --ha-card-border-radius: 18px;
      }
    default:
      - accent: '#2E5EA8'
```

```yaml
- type: custom:decluttering-card-plus
  template: fancy_room
  variables:
    - light: light.living_room
    - room: Living Room

- type: custom:decluttering-card-plus
  template: fancy_room
  variables:
    - light: light.kitchen
    - room: Kitchen
    - accent: '#c2410c'
```

![Three cards with blue, orange and red borders from one template](images/styling.png)

The first card takes the default blue, the second overrides `accent` to orange. The third
in the screenshot uses instance-level `style`, below.

---

## Read this first: what CSS can reach

This is the part that trips everyone up, and it is worth two minutes.

Your CSS is injected into the **wrapper's** shadow root. Home Assistant's cards each live
in a shadow root of their own, nested inside that. CSS does not cross a shadow boundary, so
an ordinary descendant selector cannot reach into the card.

```
decluttering-card-plus            <- your CSS is injected here
└─ hui-card                       <- reachable
   └─ hui-tile-card               <- reachable
      └─ #shadow-root
         └─ ha-card               <- NOT reachable by a selector
```

| Selector | Reaches the card? |
| --- | --- |
| `ha-card { border: 2px solid red; }` | ❌ **No.** `ha-card` is inside the card's own shadow root. |
| `:host { --ha-card-border-color: red; }` | ✅ **Yes.** Custom properties inherit through shadow boundaries. |
| `:host(.decluttering-container) { opacity: 0.5; }` | ✅ Yes — styles the wrapper itself. |
| `hui-card { outline: 2px dashed red; }` | ✅ Yes — `hui-card` is in the wrapper's shadow root. |

**So: style with CSS custom properties.** That is the supported, forward-compatible way to
change a Home Assistant card's appearance, and it is what the examples here use.

> If you have seen `ha-card { … }` in older documentation for this card, that is why it
> appeared to do nothing.

## Useful custom properties

A starting set — Home Assistant has many more, and cards define their own.

| Property | Effect |
| --- | --- |
| `--ha-card-background` | Card background |
| `--ha-card-border-color` | Border colour |
| `--ha-card-border-width` | Border width (`0` removes it) |
| `--ha-card-border-radius` | Corner rounding |
| `--ha-card-box-shadow` | Drop shadow |
| `--primary-text-color` | Main text |
| `--secondary-text-color` | Secondary text |
| `--state-icon-color` | Icon colour |
| `--mdc-icon-size` | Icon size |

To find others, inspect the card in your browser's dev tools and look at the custom
properties on `ha-card`.

---

## Where `style` can go

### On the template

Applies to every instance:

```yaml
decluttering_templates:
  soft_card:
    card:
      type: entity
      entity: '[[entity]]'
    style: |
      :host {
        --ha-card-border-width: 0;
        --ha-card-box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
      }
```

### On the instance

Applies to that one card. Handy for a one-off tweak without touching the template:

```yaml
- type: custom:decluttering-card-plus
  template: room_light
  variables:
    - light: light.bedroom
    - room: Bedroom
  style: |
    :host(.decluttering-container) {
      --ha-card-border-color: var(--error-color);
      --ha-card-border-width: 2px;
    }
```

**Both at once** is allowed. The template's CSS is injected first, the instance's after it,
so the instance wins on equal specificity.

Variables are substituted into both. On a repeating card the CSS is filled once, from the
card's own `variables:`, not once per copy, so a copy's values do not reach it.

## Host classes

The wrapper element carries a class you can target:

| Class | On |
| --- | --- |
| `decluttering-container` | Card, row and element templates |
| `decluttering-badge` | Badge templates |
| `decluttering-card` | Card templates only |
| `decluttering-fit-contents` *(v1.1.0+)* | A card set to `fit: contents` |
| `child-card-hidden` | The wrapped card has hidden itself, through its `visibility` conditions or as a `conditional` card, or `on_error: hide` is hiding it. The wrapper hides with it, so it leaves no gap |
| `decluttering-report` *(v2.0.0+)* | A card set to `debug: report`, which shows the report panel under the card |
| `decluttering-many` *(v2.9.0+)* | A row or element entry that repeats, where the rows or elements it built take the slot and the wrapper has no box of its own |

```css
:host(.decluttering-container) {
  display: flex;
  justify-content: center;
}
```

For badges the wrapper deliberately takes up no space in the badge row, so there is nothing
to paint on the host — style the badge through custom properties instead.

## Variables in CSS

Anything in the CSS string is substituted, so whole rules can be parameterised:

```yaml
decluttering_templates:
  themed:
    card:
      type: tile
      entity: '[[entity]]'
    style: |
      :host {
        --ha-card-background: [[bg]];
        --ha-card-border-radius: [[radius]];
      }
    default:
      - bg: var(--card-background-color)
      - radius: 12px
```

```yaml
variables:
  - bg: '#1e293b'
  - radius: 24px
```

Note that a variable's value can itself be a CSS function such as `var(--card-background-color)`.

## When a card comes out spread across the row (v1.1.0+)

A card that sizes itself — a `custom:button-card` given a width, say — is narrower than the
share of a row this card is handed, and sits at the left of it. Three of them in a
`horizontal-stack` end up evenly spread instead of packed together, which is not what the
same three cards do on their own.

`fit: contents` takes this card out of the layout, so the card inside becomes the stack's
own child and lays out exactly as it would without any of this:

```yaml
type: custom:decluttering-card-plus
template: nav_button
fit: contents
```

| `fit` | Result |
| --- | --- |
| absent, or `box` | Keeps a box of its own — how it has always worked |
| `contents` | Gives that box up |

The same three buttons both ways, from a template that gives its `custom:button-card` a width:

```yaml
decluttering_templates:
  nav_button:
    card:
      type: custom:button-card
      name: '[[name]]'
      icon: '[[icon]]'
      styles:
        card:
          - width: 120px
```

```yaml
type: horizontal-stack
cards:
  - type: custom:decluttering-card-plus
    template: nav_button
    fit: contents
    variables:
      - name: Home
      - icon: mdi:home
  - type: custom:decluttering-card-plus
    template: nav_button
    fit: contents
    variables:
      - name: Lights
      - icon: mdi:lightbulb
  - type: custom:decluttering-card-plus
    template: nav_button
    fit: contents
    variables:
      - name: Heating
      - icon: mdi:radiator
```

![Two rows of the same three buttons: without fit they sit spread across the row, with fit: contents they sit together at the left](images/style-fit.png)

*Without `fit` each button sits at the left of a third of the row. With `fit: contents` the
stack lays the buttons out itself, so they sit together.*

**It is not the default, and cannot be.** A card with no box of its own has nothing for
`style` to paint on: `:host(.decluttering-container) { border: ... }` simply stops showing,
and the card editor warns if you set both. The `height: 100%` this card normally carries
stops applying too, which matters for a card sized against its container.

Everything else is unaffected — cards in a grid, in a sections view, and cards that fill
the width they are given all lay out identically either way. Reach for it when a stack comes
out looking spread out, and leave it alone otherwise.

A card hidden by its [`visibility`](Visibility) conditions still disappears completely
either way, leaving no gap in the row.

---

## Spacing repeated copies (v1.2.0+)

```yaml
type: custom:decluttering-card-plus
template: room_tile
for_each_from: { domain: light }
columns: 3
gap: 16
```

`gap` is the space between copies, in pixels. Leave it out and they sit at whatever
Home Assistant uses everywhere else, which is 8px at the time of writing.

![The same five light tiles twice, three to a row: with gap: 24 they sit well apart, with gap left out they sit at Home Assistant's usual 8px](images/style-gap.png)

*`gap: 24` above, nothing set below.*

It is not only for repeats. On a card whose template builds a `vertical-stack`,
`horizontal-stack` or `grid`, `gap` spaces the cards inside that too:

```yaml
type: custom:decluttering-card-plus
template: room_stack          # card: { type: vertical-stack, cards: [...] }
variables:
  - room: kitchen
gap: 4
```

It works by setting `--grid-card-gap` and `--stack-card-gap` on the card, which is what
Home Assistant's own grid and stack read. That matters for the reason at the top of this
page: those rules live inside *their* shadow root, where a stylesheet of yours could never
reach, and a custom property is what crosses that boundary.

## Asking for a size once (v1.2.0+)

A template that knows how much of a sections-view grid it wants can say so, instead
of every card using it repeating the same block:

```yaml
type: custom:decluttering-template-plus
template: wide_tile
grid_options:
  columns: 12
  rows: 2
card:
  type: tile
  entity: '[[entity]]'
```

A card can still override it, and either beats whatever the wrapped card would have asked
for on its own. Needs Home Assistant 2024.11 or newer, which is when `grid_options` arrived.

Both are taken exactly as written: placeholders in a template's or a card's `grid_options`
are not filled, so `columns: '[[width]]'` there reaches the layout as text. When the size
has to come from a variable, put `grid_options` inside `card:`, where placeholders are
filled like anywhere else in the card:

```yaml
type: custom:decluttering-template-plus
template: sized_tile
default:
  - width: 6
card:
  type: tile
  entity: '[[entity]]'
  grid_options:
    columns: '[[width]]'
```

*(v2.3.0+)* The size also reaches the card the template wraps, unless that card sets its own.
Some cards size themselves from it: a statistics or history graph now fills the rows it was
given instead of overflowing them.

## While a card is on its way (v2.9.0+)

A card that is not built yet, because its template is still being fetched, it is waiting for
idle time, or it is a lazy copy not yet near the screen, holds its place with a plain block at
the size it will have. [Cards](Cards#while-a-card-is-on-its-way-v290) says when that happens.
Two custom properties set its look, from a theme or from `style`:

| Property | Default |
| --- | --- |
| `--decluttering-skeleton-color` | `rgba(127, 127, 127, 0.12)`, a faint grey that works on light and dark themes alike |
| `--decluttering-skeleton-animation` | `none` |

```yaml
# themes.yaml
my_theme:
  decluttering-skeleton-color: 'rgba(46, 94, 168, 0.12)'
```

The animation property takes a CSS `animation` value. It needs keyframes the card can see,
which a theme cannot add, so most themes leave it alone. The block keeps the card's
`--ha-card-border-radius`.

The block is easiest to see on a [lazy](Repeating-a-Template#long-repeats-lazy-v200) repeat,
where every copy that has not come near the screen yet holds its place this way:

```yaml
type: custom:decluttering-card-plus
template: light_tile
for_each:
  - entity: light.living_room
  - entity: light.kitchen
  # ...twenty entries
columns: 2
lazy: true
```

![A sections view of light tiles two to a row: the first fourteen are built, the last six are plain grey blocks the size of a tile](images/style-skeleton.png)

*The copies below the fold are grey blocks at a tile's height until the page is scrolled
towards them.*

## Alternatives

`style` covers the common cases without another dependency. For anything deeper —
restyling a card's internals, `:hover` states inside a card — `card-mod` is still the right
tool, and works normally on templated cards.

---

→ [Variables](Variables) · [Configuration Reference](Configuration-Reference)
