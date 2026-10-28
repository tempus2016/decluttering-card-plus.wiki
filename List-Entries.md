# List Entries (v2.3.0+)

Some cards take a list of mappings - the cameras of an advanced-camera-card, the entities of
an entities card - where the entries differ by a value or two. A nested decluttering card
cannot sit inside such a list, because the list is the card's own configuration, not a place
for cards. Two steps fill a block of configuration in right there.

On this page:

- [A block used more than once: `with:`](#a-block-used-more-than-once-with)
- [A block per item: `repeat:`](#a-block-per-item-repeat)
- [Item templates: a block with defaults of its own](#item-templates-a-block-with-defaults-of-its-own)
- [Limits](#limits)

---

## A block used more than once: `with:`

`with:` fills in a block from a variable once, with the values you give it:

```yaml
decluttering_templates:
  cameras:
    default:
      - camera_entry:
          camera_entity: '[[camera_entity]]'
          live_provider: go2rtc
    card:
      type: custom:advanced-camera-card
      cameras:
        - '[[camera_entry|with:camera_entity=camera.front_door]]'
        - '[[camera_entry|with:camera_entity=camera.driveway]]'
```

The pairs after `with:` are plain text, split on commas. To pass a value that holds a comma,
or another placeholder, name a mapping variable instead: `[[camera_entry|with:front]]`, where
`front` is a mapping of the values.

The block's own placeholders are filled in from those values first, then from the card's
variables and the dashboard's defaults. A whole-value placeholder keeps its shape, so the
same step fills in a mapping or a list entry. Inside a longer string the filled block goes in
as JSON text, which is rarely what you want.

The values given to `with:` win over everything the card has worked out, including the
template's own `let:`. The block is a fresh fill, so `[[row|with:name=Hall]]` gives the row
`Hall` even when the card's template sets `let: {name: Lounge}`; outside the block,
`[[name]]` is still `Lounge`. Each value is the text as written, spaces included, so write
`with:name=Hall`, not `with: name = Hall`.

---

## A block per item: `repeat:`

`repeat:` fills the block in once per item and puts the copies into the list where the
placeholder stands, beside any entries written by hand:

```yaml
card:
  type: entities
  entities:
    - '[[row|with:entity=sun.sun,name=Sun]]'
    - '[[row|repeat:lights]]'
    - type: divider
    - sensor.kitchen_temperature
```

```yaml
variables:
  - row:
      entity: '[[entity]]'
      name: '[[name]]'
  - lights:
      domain: light
```

![An entities card: the sun from with:, then one row per light from repeat:, then a hand-written divider and sensor](images/v230-list-entries.png)

The copies take the placeholder's place as entries of the list itself, not as a list nested
inside it. In a house with two lights, the card above receives:

```yaml
entities:
  - entity: sun.sun
    name: Sun
  - entity: light.bedroom
    name: Bedroom
  - entity: light.hallway
    name: Hallway
  - type: divider
  - sensor.kitchen_temperature
```

The variable after `repeat:` is a list, or a source like the ones `for_each_from` takes,
here every light in the house. What each copy is given depends on what it was made from:

| The item is | The copy gets |
| --- | --- |
| A mapping | Its keys |
| A plain value, such as `living_room` or `5` | `item`, the value |
| Text shaped like an entity id, such as `light.porch` | `item`, and the same text as `entity` |
| A copy from a source | What [a repeated card's copy](Repeating-a-Template#what-each-copy-is-given) gets, `total` included |

Each copy also knows its place: `index`, `index0`, `count`, `first`, `last`. Those exist only
inside `repeat:`; a single `with:` fill has no position, so `[[index]]` there is left
unfilled. A registry source keeps up with the registry, as a repeated card does.

The entity test is on the shape of the text only: lowercase letters and underscores, a dot,
then lowercase letters, digits and underscores. Nothing checks that the entity exists, so
`light.porhc` still gives `entity`, and a domain with a digit in it does not count.

A copy can leave itself out *(v2.3.2+)*. When the block is an item template whose `item:` is
gated with `if:...?`, each copy whose condition does not hold drops out of the list, so
`[[camera_entry|repeat:cams]]` gives only the cameras that passed. The same goes for a single
fill marked optional: `[[camera_entry|with:camera_entity=camera.shed?]]` leaves the list when
it comes out empty, rather than putting a blank entry in.

---

## Item templates: a block with defaults of its own

When the block wants defaults, or is used on more than one dashboard, write it as a template
whose body is `item:` instead of `card:`:

```yaml
decluttering_templates:
  camera_entry:
    default:
      - live_provider: go2rtc
    item:
      camera_entity: '[[camera_entity]]'
      live_provider: '[[live_provider]]'
```

`[[camera_entry|with:camera_entity=camera.x]]` then reads the template. A name that is both a
template and a variable is the template. What wins, from first to last:

1. the item template's own `let:`
2. the values given to `with:`, or the copy's values from `repeat:`
3. everything the card has worked out: its template's `let:`, its `variables:`, the view's
   and dashboard's values, its template's defaults
4. the item template's `default:`

So an item template's `let:` is fixed for every use, and its `default:` gives way to anything
passed in.

```yaml
decluttering_templates:
  camera_entry:
    let:
      - live_provider: go2rtc          # every camera, whatever is passed
    default:
      - title: Camera                  # unless given one
    item:
      camera_entity: '[[camera_entity]]'
      live_provider: '[[live_provider]]'
      title: '[[title]]'
```

`[[camera_entry|with:camera_entity=camera.driveway,live_provider=webrtc]]` still gives
`live_provider: go2rtc`, and `title: Camera`.

A bare `[[camera_entry]]`, with no step, fills the block from the card's values alone,
without the item template's `let:` or `default:`. Write `[[camera_entry|with:]]`, with
nothing after the colon, to have them too.

An item template can `extends:` another *(v2.3.1+)*, as a card template can: the child starts
from the parent's `item:`, and a list edit such as `__append__` adds to the parent's list:

```yaml
decluttering_templates:
  camera_base:
    item:
      live_provider: go2rtc
      entities: ['[[camera_entity]]', sun.sun]
  garden_camera:
    extends: camera_base
    item:
      entities:
        __append__: [camera.shed, camera.gate]
```

`[[garden_camera|with:camera_entity=camera.garden]]` then gives `live_provider: go2rtc` and
`entities: [camera.garden, sun.sun, camera.shed, camera.gate]`.

Item templates are not offered in the card editor's template picker, since there is no card
to build from one, and the health panel does not call them unused while something reads them.

---

## Limits

- `with:` pairs are split on commas, then on the first `=`. Their values are plain text,
  spaces included. A pair without `=` is refused.
- A list of plain values (numbers, words) gives each copy `item`, and `entity` as well when
  the value looks like an entity id. See the table [above](#a-block-per-item-repeat).
- Nothing can follow `with:` or `repeat:` in the chain: `[[row|repeat:lights|upper]]` is
  refused, left as written, and the browser console says so. A `?` on the end is allowed.
- `repeat:` over a Jinja `template:` source is not wired yet. It gives an empty list and says
  nothing, so the placeholder's place in the list is simply empty.
- A block that fills itself in, directly or through other blocks, or nests 6 levels
  deep, is refused. So is a card that would need more than 2000 fills in one build: a
  `repeat:` over every entity in a large house, nested inside another, can reach that.
- A `repeat:` or `with:` inside a longer string goes in as JSON text. Stand it alone as the
  whole value, or as a list entry, to get the structure.
- `|state` inside a copy still needs the entity in the card's `rebuild_on`.

The full list of what each copy gets and what is refused is in
[Repeat Reference](Repeat-Reference#list-entries) and
[Placeholder Reference](Placeholder-Reference#list-entries).

---

## Next

- [Variables](Variables)
- [Repeating a Template](Repeating-a-Template)
