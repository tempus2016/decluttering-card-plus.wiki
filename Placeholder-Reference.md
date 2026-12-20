# Placeholder Reference

Everything that can go inside `[[ ]]`, one row each, with what it gives back. This page is
for looking something up: what a step is called, what it does with an empty value, whether
it gives a number or text. For why you would use one, and longer examples, follow the link
in each section to [Variables](Variables).

Every example on this page has been run through the card. Where a result is quoted, as in
`"5"`, it is text; unquoted numbers, `true` and `false` are real values.

> **Not sure what something does?** [Try a placeholder](https://tempus2016.github.io/decluttering-card-plus/playground.html)
> shows what each step of a chain gives out, in your browser, without touching a dashboard.

**On this page:** [How a placeholder is written](#how-a-placeholder-is-written) ·
[Text](#text) · [Text with an argument](#text-with-an-argument) · [Lists](#lists) ·
[Sums](#sums) · [In the viewer's language](#in-the-viewers-language) · [Times](#times) ·
[Colours](#colours) · [When there is no value](#when-there-is-no-value) ·
[Yes or no](#yes-or-no) · [Asking Home Assistant](#asking-home-assistant) ·
[List entries](#list-entries) · [Names every build is given](#names-every-build-is-given) ·
[What comes out: text or a real value](#what-comes-out-text-or-a-real-value) ·
[Which value wins](#which-value-wins) · [Limits](#limits)

---

## How a placeholder is written

```yaml
name: '[[room|trim|title|default:Somewhere]]'
#       └─┬┘ └──────────┬─────────────────┘
#     variable   steps, run left to right
```

| Form | What it does | Example | Result |
| --- | --- | --- | --- |
| `[[name]]` | The variable's value | `entity: '[[light]]'` with `light: light.hall` | `light.hall` |
| `[[name\|step]]` *(v1.1.0+)* | The value, passed through one or more steps, left to right | `'[[room\|slug\|upper]]'` with `room: Back Garden` | `BACK_GARDEN` |
| `[[name?]]` *(v1.1.0+)* | Optional: with no value, the key it sits on is removed (see [below](#when-there-is-no-value)) | `name: '[[label?]]'` with nothing set | the `name` key is gone |
| `[[!name]]` *(v1.1.0+)* | Escaped: written out as the text `[[name]]`, never substituted | `content: 'Type [[!entity]]'` | `Type [[entity]]` |
| `[[a.b]]` *(v1.2.0+)* | A key inside a variable that holds a mapping, up to three keys down | `'[[room.light]]'` with `room: {light: light.hall}` | `light.hall` |
| `[[a.chosen]]` *(v2.6.0+)* | What a [`choose` selector](Variables#what-a-choose-selector-picked-chosen-v260) picked: the value under the key its `active_choice` names. A real `chosen` key wins | `'[[dims.chosen]]'` with `dims: {active_choice: Ratio, Ratio: '16:9'}` | `16:9` |
| `[["text"]]` *(v2.8.0+)* | Quoted: the text itself, never a variable of that name. Single or double quotes. Empty quotes `[[""]]` are a gap, so a `default:` or `?` after it acts | `'[["Kitchen"\|upper]]'` | `KITCHEN` |
| `[[a.[[b]]]]` *(v1.15.1+)* | A key picked by another variable: the inner placeholder is filled first | `'[[colours.[[level]]\|default:grey]]'` with `colours: {error: red}`, `level: error` | `red` |

Rules that apply to every placeholder:

- **Steps run left to right**, each one working on what the last one gave. A step that asks
  Home Assistant reads its value as an entity id, so it goes before anything that reshapes it:
  `[[entity|friendly_name|upper]]`, not `[[entity|upper|friendly_name]]`.
- **The `?` goes last**, after every step: `[[room|slug?]]`.
- **No spaces round the bar.** `[[room | slug]]` is not a placeholder, and neither is one with
  a misspelt or upper-case step: the card leaves it exactly as written, so you can see it.
- **An argument runs from the colon to the next `|` or `]]`.** It can hold spaces and colons
  (`default:mdi:home` is fine), but never `|`, `[` or `]` written as text. There is no escape
  character. A whole placeholder can stand in as the argument (`default:[[room]]`,
  `add:[[offset]]`), because it is filled in first.
- **Quotes round an argument are taken off** *(v2.8.0+)*, so `default:"two words"` gives
  `two words`. That works on `default:`, `contains:`, `if:x=`, `join:`, `split:`, `prefix:`,
  `suffix:`, `max:`, `find:` and `replace:`; `map:` keeps its quotes. Quoted text still
  cannot hold `|`, `[` or `]`, and a quoted name cannot be made optional with `?`.
- **A `?` written against the closing brackets is always the marker**, never part of an
  argument: `[[who|prefix:Mr ?]]` is an optional `who` with `Mr ` in front.
- **Placeholders work in keys too**, not only values: `'[[key]]': on`.
- **Name a variable anything** except with `[`, `]` or `|` in it, starting with `!` or
  ending with `?`. Spaces and dots are allowed, though a dot reads as a lookup into a mapping
  first.
- **A placeholder nothing fills is left as written**, and the browser console says which.
  That is on purpose: `[[room]]` showing on a card is far easier to spot than a blank. See
  [Unresolved placeholders](Variables#unresolved-placeholders).

More: [Writing placeholders](Variables#writing-placeholders),
[Value types](Variables#value-types).

---

## Text

Each of these does one fixed thing to text. A number or `true`/`false` is shaped as its
text, a `null` as empty text *(v3.0.0+; before, the word `null`)*, and an empty value stays empty. A mapping or a list is
refused: the placeholder is left as written, because uppercasing JSON would only garble it.
The result is always text.

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `slug` | Lower case; every run of anything but a letter a to z or a digit becomes one `_`, trimmed from the ends | `'light.[[room\|slug]]'` with `room: John's Back Garden` | `light.john_s_back_garden` |
| `kebab` *(v1.1.0+)* | As `slug`, with `-` | `'[[room\|kebab]]'` with `room: Back Garden` | `back-garden` |
| `upper` | Upper case | `'[[room\|upper]]'` with `room: Hall` | `HALL` |
| `lower` | Lower case | `'[[room\|lower]]'` with `room: Hall` | `hall` |
| `title` | First letter of every word upper case, the rest lower case | `'[[room\|title]]'` with `room: back GARDEN` | `Back Garden` |
| `capitalize` *(v1.3.0+)* | First character upper case, everything else left alone | `'[[room\|trim\|capitalize]]'` with `room: '  living room'` | `Living room` |
| `trim` *(v1.3.0+)* | Whitespace removed from both ends | `'[[room\|trim]]'` with `room: '  Hall  '` | `Hall` |

`slug` and `kebab` keep only the letters a to z and the digits, so an accented letter is
replaced like any other character: `Café Bar` becomes `caf_bar`, and `Café` on its own
becomes `caf`, the `_` at the end trimmed. Order matters in a chain: `[[room|slug|upper]]` gives `JOHN_S_BACK_GARDEN`, while
`[[room|upper|slug]]` gives `john_s_back_garden`, because `slug` lower-cases.

More: [Asking for a variable in a different shape](Variables#asking-for-a-variable-in-a-different-shape).

---

## Text with an argument

*(v1.4.0+, except `find:`)*

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `replace:from:to` | Every `from` becomes `to`. Leave `:to` off to delete. `from` is everything up to the first colon, so it cannot be a colon itself | `'[[room\|replace:_: ]]'` with `room: living_room_lamp` | `living room lamp` |
| `prefix:text` | `text` in front. An empty value stays empty, so `?` and `default:` still see a gap | `'[[room\|prefix:light.]]'` with `room: hall` | `light.hall` |
| `suffix:text` | `text` after; an empty value stays empty | `'[[n\|suffix: sensors]]'` with `n: 3` | `3 sensors` |
| `max:n` | At most `n` characters, the last of them replaced by `…`. Anything that is not a positive number leaves the value alone | `'[[name\|max:10]]'` with `name: Kitchen temperature` | `Kitchen t…` |
| `map:a=x,b=y` | Looks the value up in the pairs. `*=z` catches anything not named, wherever it is written. Matching is exact and case-sensitive. No match and no `*`: the placeholder is left | `'[[level\|map:low=green,high=red,*=grey]]'` with `level: high` | `red` |
| `switch:a=x,b=y,default=z` *(v2.9.0+)* | `map:` with the catch-all spelled `default=` (`*=` works too). No arm matching and no `default=`: the value is missing, so a `default:` or `or:` after it stands in | `'[[door\|state\|switch:on=Open,off=Shut,default=Unknown]]'` with the door `on` | `Open` |
| `find:text` *(v2.0.0+)* | Where `text` first appears, counting from 0, or `-1`. A real number | `'[[id\|find:car]]'` with `id: camera_1_car` | `9` |

In `map:` and `switch:`, each pair splits at its first `=`, so a result may contain `=` but
a value to match may not, and neither may contain a comma. `=none` matches an empty value:
`map:=none,*=some`.

An argument can hold a placeholder, which is filled in first *(v2.5.0+)*:
`[[room|lower|suffix:_[[kind]]]]` with `room: Hallway`, `kind: motion` gives
`hallway_motion`. Before v2.5.0 the argument stopped at the inner `]`.

More: [Transforms that take an argument](Variables#transforms-that-take-an-argument-v140),
[`find:`](Variables#turned-round-and-three-more-questions-exists-contains-and-find-v200),
[`switch:`](Variables#unless-and-switch-v290).

---

## Lists

*(v2.0.0+)*

Text is read as a list by splitting it at commas, trimming each item and dropping empty
ones. A variable that already holds a list is used as it is. These steps go first in a
chain, or straight after `split` or `to_list` *(v2.10.0+)*.

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `join` / `join:sep` | The items as one line of text, `, ` between them, or `sep`. `join:` puts nothing between | `'[[rooms\|join: / ]]'` with `rooms: [Kitchen, Hall]` | `Kitchen / Hall` |
| `split` / `split:sep` | Text made into a real list, at commas or at `sep`. Text steps after it shape each item | `'[[ids\|split]]'` with `ids: 'light.a, light.b'` | `[light.a, light.b]` |
| `first` | The first item, as text | `'[[rooms\|first]]'` with `rooms: [Kitchen, Hall]` | `Kitchen` |
| `last` | The last item, as text | `'[[rooms\|last]]'` with `rooms: [Kitchen, Hall]` | `Hall` |
| `count` | How many items, or how many keys in a mapping. Unset, `null` or empty counts as `0`. A real number | `'[[rooms\|count]]'` with `rooms: [Kitchen, Hall]` | `2` |
| `pick:field=value,out` *(v2.10.0+)* | Finds the first entry of a list of mappings whose `field` is `value`, and gives its `out` field as text. In a mapping of mappings, `key` is each entry's own key. No match, or no such field, counts as missing. Without `,out`, the whole entry as JSON. Quote a value holding a comma: `pick:name="a,b",icon` | `'[[icon_map\|pick:name=garage,icon]]'` with `icon_map: [{name: door, icon: mdi:door}, {name: garage, icon: mdi:garage}]` | `mdi:garage` |
| `where:field=value` / `where:field!=value` / `where:field` / `where:!field` *(v3.9.0+)* | Every entry of a list of mappings (or a mapping of mappings) whose `field` is `value`, is not `value`, is a yes, or is a no or missing, as a real list. `key` and `item` read as in `pick:`. Use `\|count` after it to say how many | `'[[batteries\|where:level=low\|count]]'` with `batteries: [{name: Hall, level: low}, {name: Shed, level: ok}]` | `1` |
| `to_list` / `to_list:key=k,value=v` *(v2.10.0+)* | A mapping as a list of entries, one per key, in order, the key under `k` and the value under `v` (`key` and `value` when left out). A value that is a mapping has its fields laid into the entry when `value=` is left out. A list is left as it is | `'[[detections\|to_list:key=name,value=entity]]'` with `detections: {front_door: binary_sensor.front_door}` | `[{name: front_door, entity: binary_sensor.front_door}]` |
| `to_map:key=k,value=v` *(v2.10.0+)* | A list of mappings as one mapping, keyed by each entry's `k` field, holding its `v` field, or the rest of the entry when `value=` is left out. Entries without `k` are passed over; a later one with the same key wins | `'[[icon_map\|to_map:key=name,value=icon]]'` with `icon_map` as above | `{door: mdi:door, garage: mdi:garage}` |
| `merge:other` *(v2.11.0+)* | Two lists one after the other, or two mappings key by key with `other`'s value winning. Only the top level is merged. An unset `other` leaves the value as it was; an unset value gives `other`; a list with a mapping is refused | `'[[base\|merge:extra]]'` with `base: {l1: f, l2: y}`, `extra: {l1: z, l3: a}` | `{l1: z, l2: y, l3: a}` |

After `split`, steps run on every item: `[[rooms|split|slug|join:,]]` with
`rooms: 'Back Garden, Front Door'` gives `back_garden,front_door`. `first` and `last` give
text even for a list of numbers: `[[l|first]]` on `[1, 2]` is `"1"`.

`pick:`, `where:` *(v3.9.0+)*, `to_list` and `to_map` go first in a chain; `pick:` and the list steps may follow
`to_list`: `[[detections|to_list:key=type,value=entity|pick:type=hallway_motion,entity]]`
gives `binary_sensor.hallway_motion`. `to_list`, `where:` and `to_map` as the whole value give a real
list or mapping, and a variable holding one is read by the list steps, `pick:` and `repeat:`.
A dotted name does not reach into a `to_map` result: use `pick:`. `merge:` *(v2.11.0+)* goes
first too, and can follow another `merge:`: `[[a|merge:b|merge:c]]`. A variable whose value is a
placeholder that gives a mapping, `merge:` included, is read by dotted name like a written-out
one *(v2.12.0+)*: with `icons: '[[base|merge:extra]]'`, `[[icons.cat]]` is the merged `cat`.

More: [Lists](Variables#lists-join-split-first-last-and-count-v200),
[`pick:`](List-Entries#looking-an-entry-up-by-a-field-pick-v2100),
[`to_list` and `to_map`](List-Entries#a-mapping-as-a-list-and-back-to_list-and-to_map-v2100).

---

## Sums

*(v2.0.0+)*

The value has to be a number, or text that is one (`'3'` works). Anything unusable, and
dividing by zero, leaves the value exactly as it was, with a warning in the console.
Results are real numbers, except `pad`, which is always text.

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `add:n` | Adds `n` | `'[[index\|add:1]]'` with `index: 3` | `4` |
| `sub:n` | Subtracts `n` | `'[[index\|sub:1]]'` with `index: 3` | `2` |
| `mul:n` | Multiplies by `n` | `'[[t\|mul:2]]'` with `t: 21.5` | `43` |
| `div:n` | Divides by `n`. `div:0` leaves the value alone | `'[[w\|div:1000]]'` with `w: 2500` | `2.5` |
| `mod:n` | The remainder after dividing by `n`, with the sign of the value | `'[[index\|mod:2]]'` with `index: 5` | `1` |
| `round` / `round:n` | To a whole number, or to `n` places (0 to 15) | `'[[t\|round:1]]'` with `t: 21.456` | `21.5` |
| `pad:n` | A whole number written with leading zeros to `n` characters (1 to 64), sign included. Always text | `'[[h\|pad:2]]'` with `h: 7` | `"07"` |

The number after the colon can itself be a placeholder: `[[index|add:[[offset]]]]`. Sums
chain: `[[index|sub:1|mul:12|add:4]]` with `index: 3` is `28`, and
`[[t|mul:9|div:5|add:32|round:1]]` turns `21` into `69.8`.

`round:2` gives `2.50` inside text (`'[[t|round:2]] kWh'` is `2.50 kWh`) but `2.5` as a whole
value, because a real number has no trailing zeros. Add text round it, or `pad`, when the
zeros matter.

More: [Sums](Variables#sums-add-sub-mul-div-mod-round-and-pad-v200).

---

## In the viewer's language

*(v2.9.0+)*

Both follow the language and the number format set in the viewer's Home Assistant profile.
The value has to be a number, or text that is one; anything else is left as it was, with a
warning in the console. Both give text.

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `plural:one,other` | The first word for one, the second for any other number, `0` included. Languages with more forms list more words, in the order `one`, `two`, `few`, `many`, `other`, keeping the ones the language has; a number past the last word takes the last | `'[[n\|plural:light,lights]]'` with `n: 3` | `lights` |
| `format_number` | The number with the viewer's separators | `'[[e\|format_number]]'` with `e: 12345.678` | `12,345.678` in English |
| `format_number:n` | The same, to `n` decimal places | `'[[e\|format_number:1]]'` with `e: 12345.678` | `12,345.7` |
| `format_number:currency=XXX` | As money, in the currency named by its three-letter code | `'[[p\|format_number:currency=GBP]]'` with `p: 0.28` | `£0.28` |

`[[lights|count|plural:light,lights]]` counts a list and picks the word in one go. A
`plural:` with fewer than two words, or a `format_number:` with an argument it cannot use,
leaves the value as it was.

More: [Counting and numbers in the viewer's language](Variables#counting-and-numbers-in-the-viewers-language-plural-and-format_number-v290).

---

## Times

*(v2.9.0+)*

These read a time: an ISO date such as `2026-11-07T16:17:14+00:00` (or just `2026-11-07`),
a number of seconds or milliseconds since 1970, or *(v3.4.0+)* a time with no date, such as
`14:30:00` from a `time` selector, which is read as today at that time. Anything else is left as it was, with a
warning in the console. *(v3.5.0+)* A date on its own, such as `2026-11-27`, is read as that day
where the browser is, not moved a day either way by the time zone.

| Step | What it does | Example, for `2026-11-07T16:17:14+00:00` read at about 06:20 that day | Result |
| --- | --- | --- | --- |
| `relative` | How long ago or until, in the viewer's language | `'[[t\|relative]]'` | `in 10 hours` |
| `format:pattern` | The time written to a pattern, in the browser's time zone | `'[[t\|format:dddd D MMMM, HH:mm]]'` | `Saturday 7 November, 16:17` |
| `age` | How long ago, in seconds. A real number; negative for a time still to come | `'[[t\|age]]'` | a number of seconds, below zero here |
| `age:unit` | The same in `minutes`, `hours`, `days` or `weeks` | `'[[t\|age:hours\|round:1]]'` | `-9.9` |

Pattern letters: `YYYY` `YY` `MMMM` `MMM` `MM` `M` `DD` `D` `dddd` `ddd` `HH` `H` `hh` `h`
`mm` `m` `ss` `s`, and `A` or `a` for AM or am. Anything else is written as it is, but the
letters are read wherever they appear, so keep words outside the step. A `format:` with no
pattern, or an `age:` with a unit it does not know, leaves the value as it was.
*(v3.5.0+)* `MMMM` after `D`, as in `D MMMM`, gives the month in the form the language uses after
a day number, so Polish, Russian or Czech write `27 listopada`, not `27 listopad`.

The words are worked out when the card is built and do not tick by themselves. They move
when the card builds again, which a card with `rebuild_on` does whenever a listed state
changes. A card using `relative` or `age` with nothing in `rebuild_on` gets a note in the
console.

More: [Times](Variables#times-relative-format-and-age-v290).

---

## Colours

*(v2.9.0+)*

These read a hex colour (`#1565c0`, `#fff`, with or without alpha), `rgb()` or `rgba()`, a
CSS colour name, or *(v3.4.0+)* the `[r, g, b]` list a `color_rgb` selector gives, and give hex
back, except `alpha:`, which gives `rgba()`. A theme colour gets its own treatment, below.
Anything else that is not a colour is left as it was, and the console says why.

*(v3.5.0+)* On a see-through colour, `lighten:`, `darken:` and `mix:` write `#rrggbbaa`, so
the colour keeps its alpha instead of losing it.

| Step | What it does | Example, with `c: '#1565c0'` | Result |
| --- | --- | --- | --- |
| `lighten:n` | `n` percent of the way to white | `'[[c\|lighten:20]]'` | `#4484cd` |
| `darken:n` | `n` percent of the way to black | `'[[c\|darken:20]]'` | `#11519a` |
| `alpha:n` | The colour see-through, `n` from 0 to 1 | `'[[c\|alpha:0.12]]'` | `rgba(21,101,192,0.12)` |
| `mix:other,n` | `n` percent of the way to another colour; `mix:other` is half way | `'[[c\|mix:#ff9800,50]]'` | `#8a7f60` |
| `contrast` | `#ffffff` or `#000000`, whichever reads better on the colour | `'[[c\|contrast]]'` | `#ffffff` |
| `to_hex` *(v3.4.0+)* | The colour as hex; a see-through one keeps its alpha as `#rrggbbaa` | `'[[c\|to_hex]]'` | `#1565c0` |
| `to_rgb` *(v3.4.0+)* | The colour as an `[r, g, b]` list, alpha dropped. A real list when it is the whole value | `'[[c\|to_rgb]]'` | `[21, 101, 192]` |
| `color_name` *(v3.4.0+)* | The colour's CSS name when it is exactly one, otherwise its hex | `'[[c\|darken:20\|color_name]]'` | `#11519a` |

They chain: `[[c|lighten:40|contrast]]` is `#000000`, the text colour for the lighter shade.
After `to_rgb`, the list steps read the list: `rgb([[c|to_rgb|join:,]])` writes `rgb(21,101,192)`.

### Theme colours *(v3.5.0+)*

A theme colour, `var(--primary-color)` or the bare `--primary-color` someone types into a
colour picker, has no value until the page is drawn, so the card cannot work it out. Instead
`lighten:`, `darken:`, `alpha:` and `mix:` write CSS `color-mix()` and leave the sums to the
browser, which follows the theme as it changes, a view's own theme included. A bare `--name`
is read as `var(--name)`.

| Example, with `c: --primary-color` | Result |
| --- | --- |
| `'[[c\|lighten:20]]'` | `color-mix(in srgb, var(--primary-color), white 20%)` |
| `'[[c\|darken:10]]'` | `color-mix(in srgb, var(--primary-color), black 10%)` |
| `'[[c\|alpha:0.5]]'` | `color-mix(in srgb, var(--primary-color) 50%, transparent)` |
| `'[[c\|mix:#ff9800,30]]'` | `color-mix(in srgb, var(--primary-color), #ff9800 30%)` |
| `'[[c\|mix:--accent-color,25]]'` | `color-mix(in srgb, var(--primary-color), var(--accent-color) 25%)` |
| `'[[c\|lighten:20\|alpha:0.5]]'` | `color-mix(in srgb, color-mix(in srgb, var(--primary-color), white 20%) 50%, transparent)` |

![Four tiles: one in the theme's primary colour, then the same colour through lighten:40, darken:30 and mix:--accent-color,50](images/v350-theme-colours.png)

The other colour in `mix:` can be a theme colour too, with an ordinary colour on either side:
`[[c|mix:--accent-color,40]]` on `#1565c0` gives
`color-mix(in srgb, #1565c0, var(--accent-color) 40%)`.

`contrast`, `to_hex`, `to_rgb` and `color_name` need the colour's actual value, so they pass a
theme colour through as `var(--name)`, and the console says why. A plain `[[c]]` with no step
is left exactly as it was given.

On a solid theme colour, which nearly all of Home Assistant's are, the result is the colour the
same step gives on a hex. On a see-through one, `alpha:` multiplies its own alpha rather than
replacing it, and the other three keep its alpha rather than dropping it. `color-mix()` needs
Safari 16.2, Chrome 111 or Firefox 113, the same as Home Assistant's own frontend.

More: [Colours worked out from one](Variables#colours-worked-out-from-one-lighten-darken-alpha-mix-and-contrast-v290).

---

## When there is no value

A value counts as missing when it is not set, is `null`, or is empty text. `0` and `false`
are values. With `?`, an empty mapping `{}` is missing too *(v2.6.0+)*, so `[[size?]]` with `size: {}` drops the key; without `?` it is still a value.

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `default:text` *(v1.2.0+)* | `text` when the value is missing, or when a step before it found nothing. May hold spaces and colons. Empty (`default:`) gives empty text | `'[[name\|default:Unnamed]]'` with nothing set | `Unnamed` |
| `or:other` *(v1.2.0+)* | Another variable's value when this one is missing. Chain several | `'[[name\|or:label\|default:Unnamed]]'` with `label: Hall` | `Hall` |
| `or:"text"` *(v2.8.0+)* | The text itself when the value is missing, never a variable of that name | `'[[name\|or:"Not set"]]'` with nothing set | `Not set` |
| `or:[[other]]` *(v2.8.0+)* | The same as `or:other`. With steps inside, `or:[[other\|upper]]`, it stands in with what that chain gives | `'[[name\|or:[[label\|upper]]]]'` with `label: Hall` | `HALL` |
| `[[name?]]` *(v1.1.0+)* | The key is removed when the value is missing (see the list below) | `icon: '[[icon?]]'` with nothing set | no `icon` key |
| `json` *(v1.2.0+)* | The value written as JSON text: a mapping or list kept whole, a string quoted. Only as the first step | `'[[tap\|json]]'` with `tap: {action: toggle}` | `{"action":"toggle"}` |
| `yaml` *(v2.9.0+)* | The value written as YAML text, a mapping or list as its lines. Placeholders inside it are filled in first. Only as the first step | `'[[tap\|yaml]]'` with `tap: {action: toggle}` | `action: toggle` |
| `raw` *(v2.9.0+)* | The value as it was set, before its own placeholders were filled in, and never filled in later. A mapping or list is its JSON. Only as the first step | `'[[camera\|raw]]'` with `camera: camera.[[cam_name]]` | `camera.[[cam_name]]` |

What `?` removes *(v1.1.0+; emptied blocks v1.12.0+)*:

- a key whose whole value is the placeholder;
- a list item that is only the placeholder;
- *(v3.5.0+)* a mapping entry whose key is only the placeholder: `'[[x?]]': on` with nothing
  set for `x` drops the whole entry;
- any mapping or list left empty by those removals, all the way up; a block you wrote empty
  yourself (`[]`, `{}`) is kept;
- inside longer text, just the placeholder: `'x/[[n?]]'` becomes `x/`.

Things worth knowing:

- Steps after `default:` shape the stand-in as well: `[[name|default:back garden|title]]`
  gives `Back Garden`. Steps before it only shape a real value.
- `default:` can hold a placeholder: `[[name|default:[[room]]]]`.
- `default:` and `or:` make the result text. `[[n|default:0]]` with `n: 5` gives `"5"`, not
  `5`. Leave them off a value that must stay a number or a boolean, and give the default in
  the template's `default:` list instead.
- `[[name|default:?]]` drops the key when nothing is set *(v1.13.0+)*.
- `or:` can borrow a mapping or a list *(v2.6.0+)* when the placeholder is the whole value: `block: '[[size|or:default_size]]'` puts the mapping in whole. Inside longer text it still cannot, and the gap stays. Before v2.6.0 it never could.
- A mapping or list that is set passes through `default:` and `or:` untouched *(v2.4.0+)*,
  the same as `[[name]]` on its own.

`json`, `yaml` and `raw` anywhere but first leave the placeholder as written, and the console
says why. Steps after them work on the text they give. `raw` is not `[[!name]]`: the `!`
writes the placeholder itself and never reads the value.

More: [Standing in for what nothing set](Variables#standing-in-for-what-nothing-set-default-v120),
[A variable the template can do without](Variables#a-variable-the-template-can-do-without-v110),
[Putting a mapping in on purpose](Variables#putting-a-mapping-in-on-purpose-v120),
[`raw` and `yaml`](Variables#as-written-or-as-yaml-raw-and-yaml-v290).

---

## Yes or no

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `bool` *(v1.12.0+)* | A real `true` or `false`. No: not set, `null`, `false`, `0`, an empty list or mapping, and the words `no`, `off`, `false`, `0` or empty text, in any case. Yes: anything else | `hide_state: '[[compact\|bool]]'` with `compact: 'yes'` | `true` |
| `if:other` *(v1.12.0+)* | Keeps the value only while `other` is a yes (read as `bool` reads it); otherwise it counts as missing | `'[[colour\|if:alarm]]'` with `colour: red`, `alarm: false` | missing, so left as written |
| `if:other=text` *(v1.12.0+)* | Keeps the value only while `other` is exactly `text` | `'[[colour\|if:mode=night\|default:amber]]'` with `mode: day` | `amber` |
| `if:!other` *(v2.0.0+)* | Keeps the value only while `other` is a no, or not set | `'[[note\|if:!compact?]]'` with `compact: true` | the key is gone |
| `if:other!=text` *(v2.0.0+)* | Keeps the value only while `other` is anything but `text`, not set included | `'[[colour\|if:mode!=off]]'` with `colour: teal`, `mode: auto` | `teal` |
| `unless:other` *(v2.9.0+)* | `if:` turned round: keeps the value only while `other` is a no, or not set. `unless:!other` is `if:other` | `'[[label\|unless:compact]]'` with `label: Kitchen`, `compact: true` | missing, so left as written |
| `unless:other=text` *(v2.9.0+)* | Keeps the value only while `other` is anything but `text`. `unless:other!=text` is `if:other=text` | `'[[label\|unless:mode=away\|default:gone]]'` with `mode: away` | `gone` |
| `exists` *(v2.0.0+)* | `true` when Home Assistant knows this entity id, as a state or in the entity registry. Not set or empty is `false` | `'[[sensor\|exists]]'` with `sensor: binary_sensor.hall_motion` | `true` |
| `if_exists` *(v2.5.0+)* | Keeps the entity id only while Home Assistant knows it, as `exists` reads it; otherwise it counts as missing | `- '[[sensor\|if_exists?]]'` with `sensor: binary_sensor.attic_motion`, which does not exist | the list item is gone |
| `integration_exists` *(v2.8.0+)* | `true` when the integration the value names is loaded in Home Assistant (`hass.config.components`). An integration Home Assistant lists only by platform, as `sensor.frigate`, counts too | `'[[needs\|integration_exists]]'` with `needs: frigate` | `true` once Frigate is set up |
| `if_integration_exists` *(v2.8.0+)* | Keeps the value only while that integration is loaded; otherwise it counts as missing | `'[[needs\|if_integration_exists\|or:"Frigate is not installed"]]'` with `needs: frigate` | `frigate`, or the text |
| `card_exists` *(v2.8.0+)* | `true` when the browser has that card. `custom:` in front is optional, and a name that cannot be a card is a no. A card that loads later builds the card again | `'[[popup\|card_exists]]'` with `popup: custom:bubble-card` | `true` with Bubble Card installed |
| `if_card_exists` *(v2.8.0+)* | Keeps the card type only while the browser has it; otherwise it counts as missing | `type: '[[fancy\|if_card_exists\|default:tile]]'` with `fancy: custom:mushroom-light-card` | the Mushroom card, or `tile` |
| `icon_exists` *(v2.8.0+)* | `true` when the icon's set is there: only the part before the colon is checked. `mdi` is always there; no colon is a no | `'[[icon\|icon_exists]]'` with `icon: phu:rooms-kitchen` | `true` with that icon set installed |
| `if_icon_exists` *(v2.8.0+)* | Keeps the icon only while its set is there; otherwise it counts as missing | `icon: '[[icon\|if_icon_exists\|default:mdi:help]]'` | the icon, or `mdi:help` |
| `contains:text` *(v2.0.0+)* | On text, `true` when `text` is in it. On a list, `true` when an item is exactly `text`. On a mapping, `true` when it has that key *(v2.4.0+)*. Not set is `false` | `'[[name\|contains:door]]'` with `name: Outdoor Lights` | `true` |
| `is:text` *(v3.3.0+)* | `true` when the value is exactly `text`, compared as text, so `is:3` matches the number `3`. A list or a mapping is never exactly some text, so it is `false`, and so is not set. `text` may be a placeholder: `is:[[other]]` | `'[[mode\|is:off]]'` with `mode: 'off'` | `true` |
| `not` *(v3.3.0+)* | Turns a yes or no round. After a step that answers yes or no it reverses that answer: `[[mode\|is:off\|not]]`, `[[motion\|exists\|not]]`. On its own it is `bool` turned round, so not set is `true` | `'[[compact\|not]]'` with `compact: 'yes'` | `false` |

An `if:` or `unless:` that does not hold, or an `if_exists`, `if_integration_exists`, `if_card_exists` or
`if_icon_exists` that finds nothing, makes the value missing,
so pair it with `?` to drop the key, or `default:` to use something else. Every `if:` and `unless:` in a chain has to hold,
wherever it is written. The variable `if:` reads may be dotted (`if:room.on`); the text after `=` is
compared as text, so `if:count=3` matches the number `3`.

*(v2.10.0+)* A value that is still a whole placeholder, because nothing filled it in, counts
as not set in every condition: `if:`, `unless:`, `show_if`, `hide_if` and checks. So
`if:flag` does not hold and `if:!flag` does when `flag: '[[nothing_sets_this]]'`. Before
v2.10.0 the placeholder's text counted as a yes. Button-card's `[[[ ]]]` JavaScript still
counts as text.

*(v3.3.0+)* Use `is:` to turn a comparison into a yes or no. `[[mode|if:mode=off|bool]]` looks as if it should say whether `mode` is `off`, but it gives `false` when it is: `if:` keeps the value, which is the text `off`, and `bool` reads `off` as a no. `[[mode|is:off]]` gives `true`. `is` and `not` are step names now, so a [function template](Custom-Steps) called `is` or `not` is no longer reached as a step: rename it.

An icon set that loads after the card has built is noticed at Home Assistant's next update,
not straight away. Use `if_icon_exists` rather than `icon_exists|or:`: `icon_exists` always
gives an answer, `true` or `false`, so `or:` never runs.

`bool`, `exists`, the three `_exists` steps above, `contains:`, `is:` and `not` put in a real `true` or `false` when they are the whole
value, and the word `true` or `false` inside longer text. Further steps can turn the answer
into anything: `[[compact|bool|map:true=Compact,false=Full]]`.

More: [Switching an option on and off](Variables#switching-an-option-on-and-off-bool-v1120),
[Keeping a value only while another variable says so](Variables#keeping-a-value-only-while-another-variable-says-so-if-v1120),
[`unless:`](Variables#unless-and-switch-v290),
[`exists`, `contains:` and `find:`](Variables#turned-round-and-three-more-questions-exists-contains-and-find-v200).

---

## Asking Home Assistant

These read the value as an entity id and answer from Home Assistant. When there is nothing
to give (no such entity, no area, no device) the placeholder is left as written, and a
`default:` or `or:` after it stands in. The answer is always text, and Home Assistant's
words are never read as placeholders or as another card's code.

An entity's area is its own, or its device's when it has none.

| Step | What it gives | Example, for `light.kitchen_ceiling` | Result |
| --- | --- | --- | --- |
| `friendly_name` *(v1.1.0+)* | The entity's name | `'[[entity\|friendly_name]]'` | `Kitchen Ceiling` |
| `area` *(v1.1.0+)* | The name of its area | `'[[entity\|area]]'` | `Kitchen` |
| `device` *(v1.1.0+)* | The name of its device | `'[[entity\|device]]'` | `Ceiling Light` |
| `attr:name` *(v1.1.0+)* | One of its attributes, **only** for an entity listed in the card's `rebuild_on` *(v2.9.0+)*, like `state`. A list attribute comes out as `a, b`, a mapping as its JSON *(v2.4.0+)*. `access_token` and `entity_picture` are never given out, nor anything carrying a `token=` | `'[[entity\|attr:brightness]]'` with `rebuild_on: light.kitchen_ceiling` | `"200"` |
| `floor` *(v1.2.0+)* | The name of its area's floor | `'[[entity\|floor]]'` | `Ground Floor` |
| `area_id` *(v1.2.0+)* | Its area's id | `'[[entity\|area_id]]'` | `kitchen` |
| `device_id` *(v1.2.0+)* | Its device's id | `'[[entity\|device_id]]'` | `3f9c…` |
| `domain` *(v1.7.0+)* | The part before the dot. Needs no Home Assistant, only something shaped like an entity id | `'[[entity\|domain]]'` | `light` |
| `object_id` *(v1.7.0+)* | The part after the dot, likewise | `'[[entity\|object_id]]'` | `kitchen_ceiling` |
| `labels` *(v1.7.0+)* | The names of the entity's own labels, `, ` between them. A device's labels are not included | `'[[entity\|labels]]'` | `Lights, Downstairs` |
| `icon` *(v2.0.0+)* | Its icon, set in the registry or by the integration; empty text when it has none | `'[[entity\|icon]]'` | `mdi:ceiling-light` |
| `device_class` *(v2.0.0+)* | Its device class | `'[[sensor\|device_class]]'` on `sensor.kitchen_temperature` | `temperature` |
| `manufacturer` *(v2.0.0+)* | Its device's manufacturer | `'[[entity\|manufacturer]]'` | `IKEA` |
| `model` *(v2.0.0+)* | Its device's model | `'[[entity\|model]]'` | `TRADFRI bulb` |
| `area_icon` *(v2.0.0+)* | Its area's icon; empty text when the area has none | `'[[entity\|area_icon]]'` | `mdi:stove` |
| `floor_icon` *(v2.0.0+)* | Its floor's icon; empty text when the floor has none | `'[[entity\|floor_icon]]'` | `mdi:home-floor-0` |
| `translate` *(v2.0.0+)* | Home Assistant's own word in the dashboard's language: an integration's name for a word without a dot, a translation key for one with. Never left: anything untranslated comes back as written | `'[[entity\|domain\|translate]]'` | `Light` |
| `state` *(v2.0.0+)* | Its state, **only** for an entity listed in the card's [`rebuild_on`](Variables#following-an-entitys-state-rebuild_on-v200); anything else is left, and `default:` does not cover that | `'[[mode\|state]]'` with `rebuild_on: input_select.mode` | `Away` |
| `last_changed` *(v2.9.0+)* | When its state last changed, as an ISO time, **only** for an entity in `rebuild_on`. Made for the [time steps](#times) | `'[[sun.sun\|last_changed\|relative]]'` with `rebuild_on: sun.sun` | `11 hours ago` |
| `last_updated` *(v2.9.0+)* | When its state or one of its attributes last changed, likewise | `'[[sun.sun\|last_updated\|format:YYYY-MM-DD]]'` with `rebuild_on: sun.sun` | `2026-11-07` |

`domain`, `object_id` and the steps after them chain like any others:
`[[entity|object_id|replace:_: |title]]` gives `Kitchen Ceiling` without asking Home
Assistant for a name. An entity listed in `rebuild_on` can be named directly:
`[[input_select.mode|state]]`.

`state`, `attr:`, `last_changed` and `last_updated` all read the entity's live state, so all
four answer only for an entity the card lists in `rebuild_on`. For any other they keep their
brackets and the console says so. A card whose template reads `attr:` builds again when an
attribute of a listed entity changes too, not only its state *(v2.9.0+)*. Before v2.9.0
`attr:` read any entity, once.

`translate` on a whole entity id treats it as a translation key and gives it back
unchanged, so it goes after `domain`: `[[entity|domain|translate]]`.

More: [Asking Home Assistant for a value](Variables#asking-home-assistant-for-a-value-v110),
[Following an entity's state](Variables#following-an-entitys-state-rebuild_on-v200),
[Attributes follow the same rule](Variables#attributes-follow-the-same-rule-v290).

---

## List entries

*(v2.3.0+)*

These two build whole blocks rather than text, and each has to be the only step in its
placeholder, apart from `|flat` after a `repeat:` *(v2.4.0+)*, and *(v2.10.0+)* `if:` and
`unless:` after either and `|entries` or `|registry` after a `repeat:`, *(v3.9.0+)* `|empty:name` after a `repeat:`, and *(v3.11.0+)* `|as:name` after a `repeat:`. The block is an item
template's `item:`, or a variable that holds a mapping.

| Step | What it does | Example | Result |
| --- | --- | --- | --- |
| `with:k=v,k2=v2` | The block once, filled in with those values. Values are always text | `- '[[row\|with:entity=sun.sun,name=Sun]]'` with `row: {entity: '[[entity]]', name: '[[name]]'}` | `- {entity: sun.sun, name: Sun}` |
| `with:var` | The same, with the values from a variable holding a mapping | `- '[[camera_entry\|with:front]]'` with `front: {camera_entity: camera.front}` | `- {camera_entity: camera.front, live_provider: go2rtc}`, the rest from `camera_entry`'s defaults |
| `repeat:var` | The block once per item of a list, or once per thing a [registry source](Repeat-Reference#sources) finds, spliced into the list it sits in | `- '[[row\|repeat:lights]]'` with `lights: [{entity: light.a}, {entity: light.b}]` | `- {entity: light.a, …}` and `- {entity: light.b, …}` |
| `with` *(v2.5.0+)* | The same as `with:` with nothing after the colon: the block filled in from the values the card already has, item template defaults included | `- '[[row\|with]]'` with `entity: light.kitchen` on the card | `- {entity: light.kitchen, …}` |
| `repeat` *(v2.5.0+)* | An item template repeated over its own `for_each` list or `for_each_from` source | `- '[[every_light\|repeat]]'` with `every_light: {for_each_from: {domain: light}, item: …}` | one entry per light |
| `slot` *(v2.9.0+)* | The card's own card or cards from its `slots:`, put in place; a list splices in, and `slot?` drops out when the card gives none. See [Slots](Slots) | `- '[[body\|slot]]'` with `slots: {body: {type: markdown, content: Hi}}` | `- {type: markdown, content: Hi}` |
| `repeat:var\|flat` *(v2.4.0+)* | The same, with each copy that is itself a list laid out in the outer list, so a repeat inside a repeat gives one flat list | `- '[[per_type\|repeat:detect_list\|flat]]'` | one entry per row of every copy |
| `repeat:map` *(v2.10.0+)* | Over a plain mapping, one copy per key, in order, given `key`, `value`, `entity` when the value is an entity id, and the value's own keys when it is a mapping. A mapping with a registry source's keys is still a source | `- '[[row\|repeat:detections]]'` with `detections: {front_door: binary_sensor.front_door}` | `- {entity: binary_sensor.front_door, …}` |
| `repeat:var\|if:x` *(v2.10.0+)* | Only the entries where the condition holds become copies. It reads the entry's values, then the item template's defaults, then the card's. `unless:` and comparisons work too, `\|flat` may go either side, and `index` and `count` count only what is kept | `- '[[row\|repeat:detections\|if:enabled]]'` | a copy per entry with `enabled: true` |
| `repeat:var\|entries` *(v2.10.0+)* | Reads a mapping entry by entry even when it has a registry source's keys, such as `floor` | `- '[[row\|repeat:lamps\|entries]]'` with `lamps: {floor: light.hallway, reading: light.reading_lamp}` | two copies, `key` `floor` and `reading` |
| `repeat:var\|registry` *(v2.10.0+)* | Reads a mapping as a registry source whatever its keys; refused on one with none of a source's keys | `- '[[row\|repeat:src\|registry]]'` | one copy per thing it finds |
| `repeat:var\|empty:name` *(v3.9.0+)* | When the repeat makes no copies at all (empty list, everything filtered out, every copy left out), the item template `name` once instead, filled from the card's values. Not used when an `if:` before the `repeat:` is closed or the repeat is refused | `- '[[row\|repeat:batteries\|if:level=low\|empty:no_batteries]]'` | the low rows, or one "All batteries fine" row |
| `repeat:var\|as:name` *(v3.11.0+)* | Each copy gets its entry as `name` as well as `item`, so a repeat inside the copy, whose `item` is the inner entry, can't hide it. `[[name.field]]` reads a field of a mapping entry. Refused for a name a copy already has, such as `item` or `index` | `- '[[per_type\|repeat:sub_types\|as:sub_type\|flat]]'` | inner copies read `[[sub_type]]` and their own `[[item]]` |
| `with:…\|if:x` *(v2.10.0+)* | The fill only while the condition holds, read from the `with:` values first. Otherwise there is no fill: add `?` to drop the entry | `- '[[row\|with:garage_cam\|if:enabled?]]'` with `garage_cam: {enabled: false, …}` | the list item is gone |

A variable holding a fill, `p: '[[probe|with:n=front_door]]'`, also offers the item
template's own values by dotted name *(v2.4.0+)*: `[[p.found]]`, `if:p.found`. See
[Reading what a fill worked out](List-Entries#reading-what-a-fill-worked-out-namekey-v240).

Each `repeat:` copy gets the item's keys (or `item` for a plain value, and `entity` as well
when that value is an entity id), plus `index`, `index0`, `count`, `first` and `last`.
Copies that come out empty are dropped *(v2.3.2+)*. *(v2.10.0+)* The variable after
`repeat:` may itself be a placeholder that builds the list, such as
`detection_list: '[[all_detections|with]]'`; it is filled in first.

Inside the fill, an item template's own `let:` wins, then the `with:` values, then
everything the card already had, then the item template's `default:`.

More: [List Entries](List-Entries).

---

## Names every build is given

*(v2.9.0+)*

Every build is given these, without any card setting them. A variable of the same name that
a card or template sets wins, except over `__alerts__`.

| Name | Holds | Example | Result |
| --- | --- | --- | --- |
| `__template_name__` | The template being built: the one the card names, whatever it extends | `'[[__template_name__]]'` in `room_line` | `room_line` |
| `__parent_template_name__` | The template whose card holds this template card; empty at the top | `'[[__parent_template_name__]]'` in `room_line`, used inside `room_panel` | `room_panel` |
| `__root_template_name__` | The outermost template; this one at the top | as above | `room_panel` |
| `__template_path__` | A real list, from the outermost template down to this one | `'[[__template_path__\|join: > ]]'` as above | `room_panel > room_line` |
| `__alerts__` | The template's failed [checks](Checks-and-Strict#showing-what-failed-__alerts__-v290): `all` with `count`, `highest_level` and `items`, then `info`, `warn` and `error`, each with `count` and `items` | `'[[__alerts__.error.count]]'` | `1` |

More: [Which template is building](Variables#which-template-is-building-__template_name__-and-its-family-v290),
[Checks and Strict](Checks-and-Strict).

---

## What comes out: text or a real value

A placeholder that **is** the whole value keeps its type; one inside longer text is always
text.

| The value is | As the whole value | Inside text |
| --- | --- | --- |
| text | text, even when it looks like a number (`'12'` stays `"12"`) | as written |
| a number | a number | its digits |
| `true` / `false` | a boolean | the word |
| a mapping or a list | the structure itself | its JSON |
| `null` | `null` | nothing *(v3.0.0+; before, the word `null`)* |
| empty text | empty text | nothing |

Once there are steps, the result is text, except when the last step that does something is
one of these:

| Ends in | Gives |
| --- | --- |
| `bool`, `exists`, `contains:` | a real `true` or `false` |
| `add` `sub` `mul` `div` `mod` `round` `count` `find:` `age` | a real number |
| `split`, and text steps after it | a real list |
| `with:`, `repeat:` | the filled block |
| only `if:` steps | the value untouched, mapping or list included |

`default:`, `or:` and `if:` are not counted as "the last step" after a sum, `count`, `find:`
or `split`: `[[t|round|default:0]]` is still a number when `t` is set. After `bool`,
`exists` or `contains:`, though, a `default:` or `or:` turns the answer into the text
`"true"` or `"false"`. Leave them off when an option needs a real boolean; `bool` already
answers for an unset value. `pad`, `first`, `last`, `json`, `yaml`, `raw`, `relative`,
`format:`, `plural:`, `format_number`, the colour steps and everything that asks Home
Assistant give text. So does a value passed through `default:` or `or:` alone.

More: [Value types](Variables#value-types).

---

## Which value wins

When more than one place gives the same name a value, the first in this list wins.

| | Where | Set by | Page |
| --- | --- | --- | --- |
| 1 | The template's `let:` *(v1.7.0+)* | the template | [Variables](Variables#values-the-template-works-out-for-itself-let-v170) |
| 2 | The section's `decluttering_let` *(v2.0.0+)* | the dashboard | [Variables](Variables#values-worked-out-for-a-whole-dashboard-view-or-section-decluttering_let-v200) |
| 3 | The view's `decluttering_let` *(v2.0.0+)* | the dashboard | as above |
| 4 | The dashboard's `decluttering_let` *(v2.0.0+)* | the dashboard | as above |
| 5 | `variables:` on the card (for a repeated card: the item's values, then the card's `variables:`, then `index` and friends) | the card | [Using Templates](Using-Templates) |
| 6 | The section's `decluttering_defaults` *(v1.10.0+)* | the dashboard | [Sharing Between Dashboards](Sharing-Templates-Between-Dashboards#defaults-for-one-section-v1100) |
| 7 | The view's `decluttering_defaults` *(v1.9.0+)* | the dashboard | as above |
| 8 | `default` inside a declaration in the template's `variables:`, or in a shared `decluttering_variables` declaration of the same name *(v1.13.0+)* | the template | [Describing Variables](Describing-Variables) |
| 9 | The template's `default:` list | the template | [Variables](Variables#default-values-default) |
| 10 | The template's `defaults:` list *(v2.0.0+)* | the template | as above |
| 11 | The dashboard's `decluttering_defaults` *(v1.1.0+)*; for a borrowed template, this dashboard's, then the lender's | the dashboard | [Sharing Between Dashboards](Sharing-Templates-Between-Dashboards) |
| 12 | An entity listed in the card's `rebuild_on`, standing for itself *(v2.0.0+)* | the card | [Variables](Variables#following-an-entitys-state-rebuild_on-v200) |
| 13 | An item template, standing for its block *(v2.3.0+)* | the template | [List Entries](List-Entries#item-templates-a-block-with-defaults-of-its-own) |

Within one list, the first entry for a name wins. A shared `decluttering_variables`
declaration only applies to a name the template declares itself.

In short: `let` is worked out and cannot be overridden; `variables:` on the card beats every
default; and the nearer a default is to the card (section, then view, then template, then
dashboard), the more it counts.

---

## Limits

| Limit | What happens |
| --- | --- |
| 10 passes | Substitution repeats until nothing changes, at most 10 times. A variable that refers to itself stops there, with a console warning. A chain of variables that refer to each other settles in one pass when they are listed in the order they are used, one link per pass when listed backwards |
| A template that uses itself | Refused outright *(v1.2.0+)*. See [Troubleshooting](Troubleshooting#the-tab-stops-responding-when-a-dashboard-loads-v120) |
| 3 keys down | `[[a.b.c.d]]` is as deep as a dotted name reaches. List items cannot be picked by number |
| 6 deep | `with:` and `repeat:` blocks inside each other |
| 2000 fills | `with:` and `repeat:` copies in one card |

---

## Next

- [Variables](Variables): how to use all of this, with longer examples.
- [Configuration Reference](Configuration-Reference): every key of templates, cards and the dashboard.
- [Repeat Reference](Repeat-Reference): every key of `for_each_from`, and what each copy is given.
- [A to Z](https://tempus2016.github.io/decluttering-card-plus/A-to-Z.html): every key and step in one list.
