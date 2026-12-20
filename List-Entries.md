# List Entries (v2.3.0+)

Some cards take a list of mappings - the cameras of an advanced-camera-card, the entities of
an entities card - where the entries differ by a value or two. A nested decluttering card
cannot sit inside such a list, because the list is the card's own configuration, not a place
for cards. Two steps fill a block of configuration in right there.

On this page:

- [A block used more than once: `with:`](#a-block-used-more-than-once-with)
- [A block per item: `repeat:`](#a-block-per-item-repeat)
- [Item templates: a block with defaults of its own](#item-templates-a-block-with-defaults-of-its-own)
- [Looking an entry up by a field: `pick:`](#looking-an-entry-up-by-a-field-pick-v2100)
- [A mapping as a list, and back: `to_list` and `to_map`](#a-mapping-as-a-list-and-back-to_list-and-to_map-v2100)
- [Two lists or mappings as one: `merge:`](#two-lists-or-mappings-as-one-merge-v2110)
- [Limits](#limits)

*(v2.9.0+)* When what goes in the list is whole cards, chosen by each card that uses the
template rather than filled in by the template, use a [slot](Slots) instead:
`'[[body|slot]]'` puts the cards a card gives under `slots:` into the list where it stands.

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

The pairs after `with:` are plain text, split on commas. A value can hold a placeholder of its
own *(v2.4.0+)*: `[[camera_entry|with:camera_entity=camera.[[room]]]]` fills `[[room]]` in
first. To pass a value that holds a comma, name a mapping variable instead:
`[[camera_entry|with:front]]`, where `front` is a mapping of the values.

That mapping variable can itself be a placeholder that makes one *(v3.8.0+)*, such as `both: '[[base|merge:extra]]'`, `'[[pairs|to_map]]'` or another item template's `'[[defaults|with]]'`. It is filled in first, as a `repeat:` source is, so `[[camera_entry|with:both]]` lays over the joined mapping. One that fills to text or a list is still refused as not a mapping.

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
here every light in the house, or *(v2.10.0+)* a plain mapping of your own. What each copy is
given depends on what it was made from:

| The item is | The copy gets |
| --- | --- |
| A mapping | Its keys, and *(v2.11.0+)* the whole mapping as `item` unless it has an `item` key of its own |
| A plain value, such as `living_room` or `5` | `item`, the value |
| Text shaped like an entity id, such as `light.porch` | `item`, and the same text as `entity` |
| A copy from a source | What [a repeated card's copy](Repeating-a-Template#what-each-copy-is-given) gets, `total` included |
| An entry of a plain mapping *(v2.10.0+)* | `key` and `value`, `entity` when the value is an entity id, and the value's own keys when it is a mapping. See [Repeating over a mapping](#repeating-over-a-mapping-v2100) |

Each copy also knows its place: `index`, `index0`, `count`, `first`, `last`. Those exist only
inside `repeat:`; a single `with:` fill has no position, so `[[index]]` there is left
unfilled. A registry source keeps up with the registry, as a repeated card does.

The entity test is on the shape of the text only: lowercase letters and underscores, a dot,
then lowercase letters, digits and underscores. Nothing checks that the entity exists, so
`light.porhc` still gives `entity`, and a domain with a digit in it does not count.

### A short body written in place (v3.3.0+)

A body that is one line of text does not need a variable of its own. Write it in quotes where
the variable's name would go:

```yaml
entities: '[["[[entity]]"|repeat:my_list]]'
```

That is the same as the two lines it replaces:

```yaml
row: '[[entity]]'
entities: '[[row|repeat:my_list]]'
```

The placeholders inside the quotes are the copy's, so `[[entity]]` is each item's entity, never
a variable of the same name on the card. Text around them stays in each copy:
`'[["sensor.[[entity]]_power"|repeat:my_list]]'`. A bang inside the body, `[[!entity]]`, means
the same as `[[entity]]` there; write `[[!!entity]]` for the brackets themselves.

`with:` takes one too: `'[["Hello [[who]]"|with:who=World]]'` gives `Hello World`, and so
does a bare `with` *(v3.5.0+)*: `'[["Hello [[who]]"|with]]'` fills it from the values the card
already has. Single quotes work as well as double ones, and anything that can follow a
`repeat:` or `with:` still can, such as `|flat` or `|if:on`. When the fill cannot be made, the
placeholder is left in the card as you wrote it.

A body that is a whole mapping, such as an entities row with an icon and a name, still goes in
a variable or an [item template](#item-templates-a-block-with-defaults-of-its-own).

### Repeating over a mapping (v2.10.0+)

A mapping that is not a registry source repeats once per key, in the order it is written.
That suits things you name yourself, such as which sensor stands for each kind of detection:

```yaml
decluttering_templates:
  detections_card:
    default:
      - detections:
          front_door: binary_sensor.front_door
          garage_door: binary_sensor.garage_door
          hallway_motion: binary_sensor.hallway_motion
      - row:
          entity: '[[entity]]'
          name: '[[index]]. [[key|replace:_: |capitalize]]'
    card:
      type: entities
      title: Detections
      entities:
        - '[[row|repeat:detections]]'
```

![An entities card titled Detections with three numbered rows: front door, garage door and hallway motion](images/v2100-repeat-mapping.png)

Each copy gets `key`, the entry's key, and `value`, what it holds. When the value is text
shaped like an entity id, the copy gets it as `entity` too, by the same test as a list item.
`index`, `index0`, `count`, `first` and `last` count the entries as they would a list's.

When a value is itself a mapping, its keys are given to the copy as well, as a list entry's
are:

```yaml
detections:
  front_door:
    entity: binary_sensor.front_door
    zone: porch
```

Here `[[key]]` is `front_door`, `[[entity]]` and `[[zone]]` are the entry's fields, and
`[[value]]` is the whole inner mapping.

#### A mapping that looks like a registry source: `|entries` and `|registry` (v2.10.0+)

A mapping with any of a registry source's keys, such as `area`, `domain`, `entities`,
`floor`, `label` or `template` (the full list is under
[Sources](Repeat-Reference#sources)), is still read as a registry source, as it was before
v2.10.0. A mapping of your own can trip over that by having one of those names as a key:

```yaml
- lamps:
    floor: light.hallway
    reading: light.reading_lamp
    bedside: light.bedroom
```

`floor` makes `[[row|repeat:lamps]]` look for every entity on a floor called
`light.hallway`. There is no such floor, so the list comes out empty. Add `|entries` after the
repeat to say the mapping is to be read entry by entry:

```yaml
entities:
  - '[[row|repeat:lamps|entries]]'
```

That gives the three lamps, with `key` as `floor`, `reading` and `bedside`. `|registry` is
the other way round: the mapping is read as a registry source whatever its keys. On a mapping
with none of a source's keys it is refused, and the console says *… has none of a registry
source's keys (area, domain, entities, label and so on), so |registry finds nothing in it*.
Each goes straight after a `repeat:`, and only one of the two.

The template editor and the [command-line lint](Command-Line-Lint) warn about a mapping that
mixes the two kinds of key:

> [[row|repeat:lamps]] repeats over lamps, which has registry source keys (floor) and other
> keys (reading, bedside), so it is read as a registry source. Add |entries to repeat over its
> entries, or |registry if a source is meant.

A variable after `repeat:` that holds none of these, such as a single word, is refused and
left as written, and the console says *… is not a list, a mapping or a registry source*.
Before v2.10.0 the message said *is not a list or a registry source*.

### Keeping only some copies: `if:` after `repeat:` (v2.10.0+)

An `if:` or `unless:` written after the `repeat:` is read for each entry, and only the
entries where it holds become copies:

```yaml
decluttering_templates:
  filtered_card:
    default:
      - detections:
          front_door:
            entity: binary_sensor.front_door
            enabled: true
          garage_door:
            entity: binary_sensor.garage_door
            enabled: false
          hallway_motion:
            entity: binary_sensor.hallway_motion
            enabled: true
      - row:
          entity: '[[entity]]'
          name: '[[key|replace:_: |capitalize]] ([[index]] of [[count]])'
    card:
      type: entities
      title: Enabled detections
      entities:
        - '[[row|repeat:detections|if:enabled]]'
```

![An entities card titled Enabled detections listing the front door as 1 of 2 and the hallway motion as 2 of 2, the garage door left out](images/v2100-repeat-if.png)

The condition reads the entry's own values first, then the item template's defaults, then
the card's values. `if:item.enabled` reads the same field as `if:enabled`. Conditions work as
they do anywhere else: `unless:enabled` keeps the garage door alone, `if:kind=door` compares,
and several in a row all have to hold. `|flat` can go before the conditions or after them.

`index`, `count`, `first` and `last` count only the copies kept, which is why the hallway is
`2 of 2` above rather than `3 of 3`.

A condition the entries do not carry is read from the card, and then it is the same for
every entry: `[[row|repeat:detections|if:show_detections]]` with `show_detections: false`
gives no copies at all, an empty list. A condition written before the `repeat:` still
decides whether the whole placeholder is built: `[[row|if:show_detections|repeat:detections]]`
is left as written while it does not hold, and with a `?` on the end it drops out.

After a `with:`, a condition reads the values given to the `with:` first. One that does not
hold leaves no fill, so add a `?` to have the entry drop out of the list:

```yaml
entities:
  - '[[row|with:door_cam|if:enabled?]]'
  - '[[row|with:garage_cam|if:enabled?]]'
```

With `door_cam: {entity: binary_sensor.front_door, enabled: true}` and `garage_cam` the same
with `enabled: false`, only the front door is listed. Without the `?` the placeholder is left
as written.

[`debug: console`](Troubleshooting#in-the-browser-console-debug-console-v1130) says how many
entries a condition left out: *[[row|repeat:detections|if:enabled]] left out 1 of 3 entries:
if:enabled did not hold*.

### A source that a `with:` or `repeat:` builds (v2.10.0+)

The variable after `repeat:` can itself be a placeholder that builds the list, such as a
`with:` of an item template whose body is a repeat. It is filled in first:

```yaml
decluttering_templates:
  detection_entry:
    item:
      type: '[[name]]'
      entity: '[[entity]]'
  all_detections:
    default:
      - source:
          - name: Front door
            entity: binary_sensor.front_door
          - name: Garage door
            entity: binary_sensor.garage_door
    item:
      - '[[detection_entry|repeat:source]]'
  built_card:
    default:
      - detection_list: '[[all_detections|with]]'
      - row:
          entity: '[[entity]]'
          name: '[[type]]'
    card:
      type: entities
      title: Detections
      entities:
        - '[[row|repeat:detection_list]]'
```

The card lists the front door and the garage door. Before v2.10.0 the `repeat:` read
`detection_list` as the text it is written as, and said it was not a list. List steps such
as `[[detection_list|count]]` read it filled in too.

### Building the source from variables (v2.4.0+)

A source's filters can hold placeholders. They are filled in from the card's variables before
anything is looked up, so one template can list a different room on each card:

```yaml
decluttering_templates:
  room_card:
    default:
      - row:
          entity: '[[entity]]'
      - in_room:
          area: '[[room]]'
    card:
      type: entities
      title: '[[room]]'
      entities:
        - '[[row|repeat:in_room]]'
```

```yaml
type: custom:decluttering-card-plus
template: room_card
variables:
  - room: Kitchen
```

![An entities card titled Kitchen listing the kitchen light and the kitchen temperature sensor](images/v240-repeat-source.png)

The same goes for any filter: `entities: binary_sensor.[[name]]_*` finds every binary sensor
whose id starts with the name the card passed.

A `repeat:` inside another repeat's copy reads that copy's values too, so the outer list can
drive the inner one. Here one card makes a block per room, each listing what is in it:

```yaml
decluttering_templates:
  rooms_stack:
    default:
      - rooms:
          - room: Kitchen
          - room: Living Room
          - room: Bedroom
      - in_room:
          area: '[[room]]'
      - room_block:
          type: entities
          title: '[[room]]'
          entities:
            - '[[row|repeat:in_room]]'
      - row:
          entity: '[[entity]]'
    card:
      type: vertical-stack
      cards:
        - '[[room_block|repeat:rooms]]'
```

![Three entities cards stacked, one each for the kitchen, living room and bedroom, each listing that room's things](images/v240-repeat-source-nested.png)

### Copies that leave themselves out (v2.3.2+)

A copy can leave itself out. When the block is an item template whose `item:` is
gated with `if:...?`, each copy whose condition does not hold drops out of the list, so
`[[camera_entry|repeat:cams]]` gives only the cameras that passed. The same goes for a single
fill marked optional: `[[camera_entry|with:camera_entity=camera.shed?]]` leaves the list when
it comes out empty, rather than putting a blank entry in.

*(v2.10.0+)* A condition reading a value that is still a placeholder, one that was never
filled in, counts it as not set. Here `on` is filled only for a room with two lights:

```yaml
decluttering_templates:
  gated:
    default:
      - on: '[[lights|if:lights=2]]'
    item: '[[name|if:on?]]'
```

With `rooms: [{name: Kitchen, lights: 1}, {name: Hallway, lights: 2}]`,
`[[gated|repeat:rooms]]` gives `[Hallway]`. Before v2.10.0 the kitchen's `on` stayed as the
text `[[lights|if:lights=2]]`, `if:on` read that text as a yes, and every copy got through.
Button-card's `[[[ ]]]` JavaScript is not a placeholder and still counts as text.

### One list from a repeat inside a repeat: `|flat` (v2.4.0+)

When each copy of a repeat is itself a list, the copies stay lists, so a repeat inside a
repeat gives a list of lists. Write `|flat` straight after the outer `repeat:` to lay every
copy out in the one list instead:

```yaml
decluttering_templates:
  detections:
    default:
      - detect_list:
          - detect_type: car
            zones: [frontporch_zone, streetparking_zone]
          - detect_type: person
            zones: [frontporch_zone]
          - detect_type: cat
      - zone_row: binary_sensor.[[item]]_[[detect_type]]_occupancy
      - per_type:
          - '[[zone_row|repeat:zones]]'
          - binary_sensor.frontporch_[[detect_type]]_occupancy
    card:
      type: entities
      entities: '[[per_type|repeat:detect_list|flat]]'
```

That gives six entities in one list: two zones and the camera for the car, one zone and
the camera for the person, and the camera alone for the cat. Without `|flat` it would be three
lists, one per type. `flat` goes one level deep, and a copy that is not a list goes in as it
is.

The cat has no `zones:`, so `[[zone_row|repeat:zones]]` gives it nothing. Inside a copy, a
repeat over a list that copy does not have gives no copies, and the
[debug report](Troubleshooting) says so. At the card's own level a missing name is still
shown as written and warned about.

### Something to show when nothing repeats: `|empty:` (v3.9.0+)

A repeat that ends up with no copies puts nothing in the list. Write `|empty:` and the name of an item template after the `repeat:` to show that template once instead:

```yaml
decluttering_templates:
  battery_row:
    item:
      entity: '[[entity]]'
      name: '[[name]] ([[level]])'
  no_batteries:
    item:
      type: section
      label: All batteries fine
  battery_list:
    card:
      type: entities
      entities:
        - '[[battery_row|repeat:batteries|if:level=low|empty:no_batteries]]'
```

When at least one battery is low you get one row per low battery. When none are, you get the "All batteries fine" row. The fallback goes in when the list is empty, when `if:`/`unless:` after the repeat leave nothing, when a list is missing inside a copy of an outer repeat, and when every copy leaves itself out. It is filled once from the card's own values, with its own defaults, but with no `item`, `index`, `count`, `first` or `last`, because there is no entry. With `|flat`, a fallback whose `item:` is a list is laid out entry by entry, as the copies would be. `empty:` can go anywhere among the steps after the `repeat:`.

It is not used when an `if:` written *before* the `repeat:` is closed (the whole placeholder stays closed), or when the repeat is refused, for example because its source is not a list. Those are still shown as errors. `empty:` after a `with:`, written twice, or naming a template that does not exist is refused. The [debug report](Debug-Report) says when the fallback went in.

### A name for the entry: `|as:` (v3.11.0+)

Inside a copy, `item` is that copy's entry. A repeat inside the copy has its own `item`, so from there the outer entry can't be read as `item` any more, and a `let:` such as `sub_type: '[[item]]'` doesn't help: a `let:` is kept as text and filled where it is used, so it reads the inner `item` too. Write `|as:` and a name after the `repeat:` to give every copy its entry under that name as well:

```yaml
decluttering_templates:
  detection:
    item:
      entity: binary_sensor.[[det]]_[[sub_type]]
      name: '[[sub_type]] on [[det]]'
  per_type:
    item: '[[detection|repeat:detectors|as:det]]'
  detections:
    card:
      type: entities
      entities: '[[per_type|repeat:sub_types|as:sub_type|flat]]'
```

![A template using as: beside the entities card it builds: sound and motion rows on cam1 and cam2](images/v3110-as-step.png)

With `sub_types: [sound, motion]` and `detectors: [cam1, cam2]` that gives four rows: `binary_sensor.cam1_sound`, `binary_sensor.cam2_sound`, `binary_sensor.cam1_motion` and `binary_sensor.cam2_motion`. `[[sub_type]]` is the outer entry in every inner copy, and any item template those copies fill can read it too.

The name holds the entry itself, as `item` does. For a list of mappings `[[room.name]]` reads a field, and for a mapping repeated entry by entry the name has `key` and `value`. A registry copy gets the name as its entity id, with `[[name.field]]` for each of its fields. `item`, `index` and the rest still work as before. Inside the copies the name wins over a card variable or an entry field with the same name.

`as:` can go anywhere among the steps after the `repeat:`, and the copy's own `if:` and `unless:` can read it: `[[row|repeat:rooms|as:room|if:room.enabled]]`. It is refused, with a warning in the console and from the template editor's checks, after a `with:` or on a plain value, when written twice, with no name, with a name that isn't letters, digits and `_` (or starts with a digit or `__`), and with a name a copy already has: `item`, `entity`, `key`, `value`, `index`, `index0`, `count`, `first`, `last` or `total`.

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
nothing after the colon, or just `[[camera_entry|with]]` *(v2.5.0+)*, to have them too.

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

### An item template with its own list: a bare `repeat` (v2.5.0+)

An item template can say what it repeats over, with the same `for_each` and
`for_each_from` a card uses. `[[name|repeat]]`, with nothing after it, then repeats it
over that. `for_each` can be a list or a placeholder that fills to one, and
`for_each_from` is filled in from the card's values first, as a
[source built from variables](#building-the-source-from-variables-v240) is:

```yaml
decluttering_templates:
  light_row:
    item:
      entity: '[[entity]]'
      name: '[[name]]'
  listed_rows:
    for_each: '[[rows]]'
    item:
      entity: '[[entity]]'
      name: '[[name]]'
  every_light:
    for_each_from:
      domain: light
    item:
      entity: '[[entity]]'
  lights_card:
    card:
      type: entities
      title: '[[title]]'
      entities:
        - '[[light_row|with]]'
        - '[[listed_rows|repeat]]'
        - type: divider
        - '[[every_light|repeat]]'
```

```yaml
type: custom:decluttering-card-plus
template: lights_card
variables:
  - title: Lights
  - entity: light.kitchen
  - name: Kitchen
  - rows:
      - entity: light.hallway
        name: Hall
      - entity: light.bedroom
        name: Bedroom
```

![An entities card: Kitchen from the bare with, Hall and Bedroom from the listed rows, then every light](images/v250-bare-with-repeat.png)

A bare `repeat` on a block with neither stays on the card as written.

A `for_each` written as a single mapping is one copy, as a card's is. *(v2.10.0+)* Add
`|entries` to repeat it once per key instead, each copy given `key` and `value` as in
[Repeating over a mapping](#repeating-over-a-mapping-v2100): with
`for_each: {front_door: binary_sensor.front_door, garage_door: binary_sensor.garage_door}`
and `item: '[[key]]'`, `[[own_map|repeat|entries]]` gives `[front_door, garage_door]`.

### Reading what a fill worked out: `[[name.key]]` (v2.4.0+)

A variable whose value is a fill, `p: '[[probe|with:n=front_door]]'`, also offers the item
template's own values as they came out for that fill: `[[p.found]]`, or `if:p.found`. The item
template does the working out and the caller decides what to do with it. Here `probe` checks
whether a sensor exists, and `sensor_row` keeps the row only when it does:

```yaml
decluttering_templates:
  probe:
    default:
      - sensor: binary_sensor.[[n]]
      - found: '[[sensor|exists]]'
    item:
      entity: '[[sensor]]'
  sensor_row:
    default:
      - p: '[[probe|with:n=[[n]]]]'
    item: '[[p|if:p.found?]]'
  sensors_card:
    default:
      - wanted:
          - n: front_door
          - n: back_door
          - n: garage_door
          - n: hallway_motion
    card:
      type: entities
      title: Sensors that exist
      entities:
        - '[[sensor_row|repeat:wanted]]'
```

![An entities card listing the front door, garage door and hallway motion sensors, with the missing back door left out](images/v240-dotted-fill-values.png)

*There is no `binary_sensor.back_door`, so its copy drops out.*

Only names something actually asks for are worked out. The template after `with:` has to be an
item template, one with an `item:`. The health panel counts `p.found` as set.

Item templates are not offered in the card editor's template picker, since there is no card
to build from one, and the health panel does not call them unused while something reads them.

---

## Looking an entry up by a field: `pick:` (v2.10.0+)

An object selector with fields saves a list of mappings, such as which icon goes with each
kind of detection. A dotted name cannot reach into a list, so `pick:` looks an entry up by one
of its fields and gives back another:

```yaml
decluttering_templates:
  detection_tile:
    default:
      - icon_map:
          - name: door
            icon: mdi:door
          - name: garage
            icon: mdi:garage
          - name: motion
            icon: mdi:motion-sensor
    card:
      type: tile
      entity: '[[entity]]'
      name: '[[detect_type|title]]'
      icon: '[[icon_map|pick:name=[[detect_type]],icon|default:mdi:help]]'
```

![Four tiles: Door, Garage and Motion with their own icons, and Lamp with a question mark because the icon map has no lamp](images/v2100-pick.png)

*Four cards, each with its own `detect_type` and `entity`. There is no `lamp` in the map, so
the last falls back to `mdi:help`.*

`pick:field=value,out` reads `[[icon_map|pick:name=garage,icon]]` as: find the first entry
whose `name` is `garage`, and give its `icon`. The answer is text. Some details:

- No entry matches, or the one that matches has no such field: the result is missing, so
  `default:` and `or:` fill it and a `?` drops it. Left standing, the console says which entry
  it looked for.
- The value to match can be a placeholder, filled in first, as `[[detect_type]]` is above.
- A value holding a comma is quoted: `pick:name="a,b",icon`.
- Leave out `,out` to get the whole entry, as JSON text inside longer text:
  `[[icon_map|pick:name=garage]]` gives `{"name":"garage","icon":"mdi:garage"}`.
- A mapping of mappings is looked through too, and there `key` is each entry's own key:
  `[[icons|pick:key=garage,icon]]` with `icons: {door: {icon: mdi:door}, garage: {icon: mdi:garage}}`
  gives `mdi:garage`.
- `pick:` goes first in the chain. Steps after it shape the answer.

### Every entry that matches: `where:` (v3.9.0+)

`pick:` gives the first entry that matches. `where:` keeps all of them, as a list:

| Written | Keeps |
| --- | --- |
| `where:level=low` | entries whose `level` is `low` |
| `where:level!=low` | every other entry, including ones with no `level` |
| `where:enabled` | entries whose `enabled` is a yes, read the way `bool` reads it |
| `where:!enabled` | entries whose `enabled` is a no, or missing |

Fields are read the way `pick:` reads them. In a mapping of mappings `key` is each entry's own key, and in a list of plain values (entity ids, say) `item` is the value itself: `where:item!=light.hall`. The value can be quoted or be a placeholder: `where:level=[[wanted]]`. Because the result is a list, the list steps work after it:

```yaml
type: markdown
content: There are [[batteries|where:level=low|count]] batteries to replace
```

That gives `0` when none match. As the whole value of a variable it is a real list, so `low: '[[batteries|where:level=low]]'` can be repeated over with `[[battery_row|repeat:low]]`. Text has no entries, so `where:` on text gives an empty list and a warning.

---

## A mapping as a list, and back: `to_list` and `to_map` (v2.10.0+)

`to_list` turns a mapping into a list of entries, one per key, in order. Named fields make it
something a card can take straight away. Here the keys become the rows' names:

```yaml
decluttering_templates:
  convert_card:
    default:
      - detections:
          front_door: binary_sensor.front_door
          garage_door: binary_sensor.garage_door
          hallway_motion: binary_sensor.hallway_motion
    card:
      type: entities
      title: From a mapping
      entities: '[[detections|to_list:key=name,value=entity]]'
```

The card receives `entities: [{name: front_door, entity: binary_sensor.front_door}, …]`.
`key=` and `value=` name the two fields, and are `key` and `value` when left out:
`[[detections|to_list]]` gives `[{key: front_door, value: binary_sensor.front_door}, …]`.
When a value is itself a mapping and `value=` is left out, its fields are laid into the entry:
`{front: {entity: binary_sensor.front_door, zone: porch}}` with `to_list:key=place` gives
`[{place: front, entity: binary_sensor.front_door, zone: porch}]`.

`to_map` is the other way round, for a list of mappings such as an object selector saves:

```yaml
- icon_map:
    - name: door
      icon: mdi:door
    - name: garage
      icon: mdi:garage
```

`[[icon_map|to_map:key=name,value=icon]]` gives `{door: mdi:door, garage: mdi:garage}`.
Without `value=`, each key holds the rest of its entry: `[[icon_map|to_map:key=name]]` gives
`{door: {icon: mdi:door}, garage: {icon: mdi:garage}}`. An entry without the key field is
passed over, and a later entry with the same key wins.

As the whole value, either gives a real list or mapping. Stored in a variable,
`as_list: '[[detections|to_list:key=type,value=entity]]'`, the result is read by the list
steps (`[[as_list|count]]`), by `pick:` (`[[as_list|pick:type=garage_door,entity]]`) and by
`repeat:`. A dotted name does not reach into it: `[[icons.garage]]` on a variable holding a
`to_map` is left as written, so use `pick:` instead.

---

## Two lists or mappings as one: `merge:` (v2.11.0+)

`merge:` joins another variable onto this one. Two lists go one after the other, and two
mappings are merged key by key, the second one's value winning where both have a key:

```yaml
decluttering_defaults:
  base: {l1: f, l2: y}
  extra: {l1: z, l3: a}
  first_rows: [z]
  more_rows: [x, y]
  options: '[[base|merge:extra]]'          # {l1: z, l2: y, l3: a}
  rows: '[[first_rows|merge:more_rows]]'   # [z, x, y]
```

Only the top level is merged: a key both hold as a mapping takes the second one whole. An
unset second variable leaves the first as it was, and an unset first gives the second. A list
merged with a mapping is refused and left as written. Steps can be chained:
`[[a|merge:b|merge:c]]`.

---

## Limits

- `with:` pairs are split on commas, then on the first `=`. Their values are plain text,
  spaces included. A pair without `=` is refused.
- A list of plain values (numbers, words) gives each copy `item`, and `entity` as well when
  the value looks like an entity id. See the table [above](#a-block-per-item-repeat).
- Nothing can follow `with:` or `repeat:` in the chain except `|flat` after a `repeat:`
  *(v2.4.0+)*, and *(v2.10.0+)* `if:` and `unless:` after either, and `|entries` or
  `|registry` after a `repeat:`. `[[row|repeat:lights|upper]]` is refused, left as written,
  and the browser console says *repeat: can only be followed by if:, unless:, flat, empty:,
  as:, entries or registry*, or after a `with:`, *with: can only be followed by if: or unless:*. A `?` on
  the end is allowed.
- `repeat:` over a Jinja `template:` source is not wired yet. It gives an empty list and says
  nothing, so the placeholder's place in the list is simply empty.
- A block that fills itself in, directly or through other blocks, is refused, and the browser console shows the loop (`a → b → a`). So is one nested more than 8 `with:`/`repeat:` levels deep: the console says how deep it sits and shows the chain of blocks that led there. So is a card that would need more than 2000 fills in one build: a `repeat:` over every entity in a large house, nested inside another, can reach that.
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
