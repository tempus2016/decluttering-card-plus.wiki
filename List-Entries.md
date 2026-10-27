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
same step fills in a mapping, a list entry, or a value inside a longer string.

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

The variable after `repeat:` is either a list - of mappings, or of entity ids, which give
each copy `entity` - or a source like the ones `for_each_from` takes, here every light in the
house. Each copy also knows its place: `index`, `index0`, `count`, `first`, `last`. A
registry source keeps up with the registry, as a repeated card does.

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
template and a variable is the template. What wins, from first to last: the values given to
`with:` or by the copy, then the card's own variables and the dashboard's defaults, then the
item template's `default:`.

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

- `with:` pairs are split on commas, and their values are plain text.
- A list of plain values (numbers, words) gives each copy only `item`, or `entity` when it is
  an entity id.
- Nothing can follow `with:` or `repeat:` in the chain: `[[row|repeat:lights|upper]]` is
  refused and says so.
- `repeat:` over a Jinja `template:` source is not wired yet.
- `|state` inside a copy still needs the entity in the card's `rebuild_on`.

---

## Next

- [Variables](Variables)
- [Repeating a Template](Repeating-a-Template)
