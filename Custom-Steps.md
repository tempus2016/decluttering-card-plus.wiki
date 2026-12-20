# Templates as Steps (v2.10.0+)

A template with a `function:` key is a step of your own. Where the same few steps turn up in
placeholder after placeholder, write them once as a function and call it by name, the way you
call `upper` or `friendly_name`: `[[room|temperature_of]]`.

On this page:

- [The smallest one](#the-smallest-one)
- [Parameters and defaults](#parameters-and-defaults)
- [What a function can see](#what-a-function-can-see)
- [Chaining](#chaining)
- [What comes out](#what-comes-out)
- [Names: the built-in steps win](#names-the-built-in-steps-win)
- [A function that calls itself](#a-function-that-calls-itself)
- [Writing one as a template card](#writing-one-as-a-template-card)
- [Trying one out](#trying-one-out)
- [Limits](#limits)

---

## The smallest one

```yaml
decluttering_templates:
  temperature_of:
    function: 'sensor.[[value|slug]]_temperature'
  room_tile:
    card:
      type: tile
      entity: '[[room|temperature_of]]'
      name: '[[room]]'
```

```yaml
- type: custom:decluttering-card-plus
  template: room_tile
  variables:
    - room: Living Room
- type: custom:decluttering-card-plus
  template: room_tile
  variables:
    - room: Kitchen
- type: custom:decluttering-card-plus
  template: room_tile
  variables:
    - room: Bedroom
```

![Three tiles, Living Room, Kitchen and Bedroom, each showing its room's temperature](images/v2100-steps-tiles.png)

What the step is given goes into the function as `[[value]]`. Here `[[room|temperature_of]]`
hands it `Living Room`, the function makes `sensor.living_room_temperature` of it, and that is
what the tile gets. `function:` is what the template builds instead of a card, so a function
template has no `card:`, `badge:`, `row:` or `element:`. It goes under
`decluttering_templates:` with the rest, or in a [template card](#writing-one-as-a-template-card).

A bare `[[temperature_of]]` is not the function's result: a function is only ever a step,
written after a `|`.

---

## Parameters and defaults

`parameters:` names what else the function takes, in order. `default:` gives each of them a
value for when a call leaves it out, as in any template, and `let:` works things out from them:

```yaml
decluttering_templates:
  sensor_of:
    parameters: [kind]
    default:
      - kind: temperature
    let:
      sensor: 'sensor.[[value|slug]]_[[kind]]'
    function: '[[sensor|if_exists?]]'
  room_climate:
    card:
      type: entities
      title: '[[room]]'
      entities:
        - '[[room|sensor_of]]'
        - '[[room|sensor_of:humidity?]]'
```

```yaml
- type: custom:decluttering-card-plus
  template: room_climate
  variables:
    - room: Living Room
- type: custom:decluttering-card-plus
  template: room_climate
  variables:
    - room: Kitchen
```

![Living Room with its temperature and humidity, Kitchen with only its temperature](images/v2100-steps-parameters.png)

The kitchen has no humidity sensor, so `if_exists` gives nothing and the function gives
nothing. A function that gives nothing is a gap like any other: the `?` on
`[[room|sensor_of:humidity?]]` takes the row out, and a `default:` or `or:` after the step would
stand in. The `?` inside the function, on `[[sensor|if_exists?]]`, keeps it quiet: without
it the function's own build writes a warning to the console about the missing sensor, even
though the card goes on to drop the row.

Arguments go after a colon, as with any step. Unnamed ones take the parameters in order;
named ones say which they are for. With `room: Bedroom`:

| Placeholder | Gives |
| --- | --- |
| `[[room\|sensor_of]]` | `sensor.bedroom_temperature` |
| `[[room\|sensor_of:humidity]]` | `sensor.bedroom_humidity` |
| `[[room\|sensor_of:kind=humidity]]` | `sensor.bedroom_humidity` |
| `[[room\|sensor_of:pressure\|default:none]]` | `none` |
| `[[room\|sensor_of:humidity,extra]]` | left as written |
| `[[room\|sensor_of:size=big]]` | left as written *(v2.11.0+)* |

More unnamed arguments than parameters is a mistake, so the placeholder is left as written
and the console says:

> sensor_of as a step: it takes at most 1 unnamed arguments, one for each name under parameters:

Only the names under `parameters:` can be passed by name *(v2.11.0+)*. Anything else, a typo or
a name from the function's own `default:`, is refused the same way:

> sensor_of as a step: size= is not one of its parameters (kind); add it under parameters: to
> pass it by name

So a call can change what `parameters:` offers and nothing else. A value the function keeps to
itself goes under `default:` without a parameter, or under `let:`.

A comma separates arguments, so put an argument that holds one in quotes, single or double:
`[[thing|labelled_with:"the hall, upstairs"]]`. Unquoted arguments are trimmed.

`parameters:` on a template without `function:` does nothing, and the template editor's lint
says so.

---

## What a function can see

Only what it is given: `[[value]]` (a mapping or a list as it is, see [A mapping or a list as the value](#a-mapping-or-a-list-as-the-value-v380)), its arguments, and its own `default:` and `let:`. Nothing
of the card that calls it, not even the dashboard's `decluttering_defaults`. So the same call
gives the same answer on every card that makes it.

Templates are not variables, so the dashboard's item templates and other functions are still in reach by name: a function can fill `[[row|with:value]]` or call `[[value|other_function]]`.

```yaml
decluttering_templates:
  labelled:
    function: '[[value]] in [[place]]'
  labelled_with:
    parameters: [place]
    function: '[[value]] in [[place]]'
  sees_demo:
    default:
      - thing: Lamp
      - place: Kitchen
    card:
      type: markdown
      content: |
        [[thing|labelled]]

        [[thing|labelled_with:[[place]]]]
```

The card has `place: Kitchen`, but `labelled` cannot see it, so the first line stays
`[[thing|labelled]]` and the console names the gap:

> template "labelled" uses [[place]], which nothing gives a value to, so it is rendered as
> written. Set it on the card, or give it a default in the template. To write those brackets
> on purpose, escape it as [[!place]].

The second line passes it in as an argument, and reads `Lamp in Kitchen`. When a function
needs something from the card, that is the way: make it a parameter and pass it.

A `default:` for `value` itself never wins over what a call hands in, which makes it a good
way to give the editor's [placeholder tool](#trying-one-out) something to show.

---

## Chaining

A function is a step like the others, so steps go before it, after it, and on either side of
another function. With `room: Living Room` and `rooms: Living Room,Kitchen,Bedroom`:

| Placeholder | Gives |
| --- | --- |
| `[[room\|temperature_of\|friendly_name]]` | `Living Room Temperature` |
| `[[room\|lower\|temperature_of]]` | `sensor.living_room_temperature` |
| `[[rooms\|split\|temperature_of\|join:", "]]` | `sensor.living_room_temperature, sensor.kitchen_temperature, sensor.bedroom_temperature` |

After a list step such as `split`, the function runs on each item. One function can call
another, from any template on the dashboard:

```yaml
decluttering_templates:
  temperature_name:
    function: '[[value|temperature_of|friendly_name]]'
```

`[[room|temperature_name]]` gives `Living Room Temperature`.

A function that asks Home Assistant something, as `friendly_name` and `if_exists` do, makes
the card that calls it follow the registry as if it had asked itself.

---

## A mapping or a list as the value (v3.8.0+)

A function is handed its value as it is, so a mapping or a list arrives as one, not as its JSON. Inside the function, read it with `[[value.key]]`, fill an item template from it with `with:value`, or repeat over it with `repeat:value`. With `m: {a: 1, b: 2}`:

```yaml
decluttering_templates:
  pair:
    function: '[[value.a]]-[[value.b]]'
```

`[[m|pair]]` gives `1-2`. This one turns any mapping into an HTML table for a markdown card:

```yaml
decluttering_templates:
  html_table:
    let:
      entries: '[[value|to_list]]'
      rows: '[[table_row|repeat:entries]]'
      table_row: '<tr><th>[[key]]</th><td>[[value]]</td></tr>'
    function: '<table>[[rows|join:]]</table>'
```

![A markdown card titled Desk lamp showing a three-row table: name Desk, room Study, power 40 W, made by [[both|html_table]] from two mappings joined with merge:](images/v380-function-table.png)

Inside each row, `[[key]]` and `[[value]]` are that entry's, not the mapping the function was handed. The row body can also be written in place, `'[["<tr>…</tr>"|repeat:entries]]'`, or kept as an item template of its own (`table_row: {item: '<tr>…</tr>'}`) when other templates want the same row.

The mapping a `merge:` makes goes in the same way, in the chain (`[[base|merge:extra|html_table]]`) or from a variable written as one (`both: '[[base|merge:extra]]'`, then `[[both|html_table]]`). A list goes in whole too, so `[[value|join:+]]` joins it; after `split` or `to_list` earlier in the chain the function still runs on each item. What comes out is still text, a number, or a true or false, and `[[value]]` written into text is still the JSON of the mapping.

---

## What comes out

A function hands on text, a number, or a true or false. A `function:` that builds a mapping or a
list is refused, the placeholder is left as written, and the console says:

> as_map as a step: its function: gave a mapping or a list, and a step only passes on text, a
> number, or a true or false

A result still holding a placeholder counts as nothing, so the card around it never fills that
placeholder with its own variables.

---

## Names: the built-in steps win

A function named after a built-in step is never called: `[[room|upper]]` runs the built-in
`upper`, whatever `upper:` the dashboard defines. The console says so once:

> The template upper has the name of a built-in step, so it is not used as a step. Give it
> another name to call it as one.

The template editor's lint warns about it too, and the dashboard health counts such a template
as unused, since nothing can reach it. New built-in steps arrive with new releases, so a name
of your own that is unlikely to become one, such as `temperature_of` rather than `temp`, saves
a rename later.

A step name that is neither built in nor a function is still an unknown step. The card
editor and the lint name it, and suggest a function whose name is close.

---

## A function that calls itself

Calling itself, straight away or by way of others, would never end, so it is refused:

```yaml
decluttering_templates:
  countdown:
    function: '[[value|countdown]]'
```

`[[room|countdown]]` is left as written, and the console gives the loop:

> countdown calls itself (countdown > countdown), so it gives nothing there.

Two functions calling each other are named the same way, `ping > pong > ping`.

---

## Writing one as a template card

A [template card](Defining-Templates#method-2--a-template-card) can hold a function as well:

```yaml
type: custom:decluttering-template-plus
template: humidity_of
default:
  - value: Kitchen
function: 'sensor.[[value|slug]]_humidity'
```

It shows nothing on the dashboard. In edit mode, and in its own preview, it says it is a
function, how to call it, and what its body is. Other cards call it as a step all the same:

![Edit mode: the humidity_of template card says it is a function used as a step, call it as [[value|humidity_of]], with its body; below it a humidity_tile template card and a card using it, Bedroom humidity 54%](images/v2100-steps-template-card.png)

In the template editor, **Type of thing to template** reads **Function (used as a step)**.
Picking it gives the template a `function:` to start from; picking another type takes
`function:` and `parameters:` away again.

![The template editor for humidity_of, with Function (used as a step) in the Type field and 1 on the Where used tab](images/v2100-steps-type-field.png)

**Where used** counts the templates and cards that call it as a step. Here it is one, the
`humidity_tile` template, and the tab says: *This template is used by another template:
humidity_tile. Changing it changes that one too.*

---

## Trying one out

The template editor's **Try a placeholder** (under **Tools**) runs function steps, with the
dashboard's templates to hand, as a card on the dashboard would. In `humidity_tile`, which
calls `[[room|humidity_of]]`:

![Try a placeholder with [[room|humidity_of]]: room gives Living Room from the variables, humidity_of gives sensor.living_room_humidity](images/v2100-steps-placeholder-tool.png)

Your functions are among the chips: press **…** for every step, and they come at the end.

In a function template's own editor nothing hands it a value, so `[[value]]` shows as unset.
Give `value` a `default:`, as `humidity_of` does above with `Kitchen`, and the tool shows
what the function makes of it; a real call still hands in its own.

On the docs site, [Try a placeholder](https://tempus2016.github.io/decluttering-card-plus/playground.html)
takes function templates in its **Item and function templates** box, and
[Try a template](https://tempus2016.github.io/decluttering-card-plus/try-template.html) takes
them with the rest of your templates. See [Trying It Out](Trying-It-Out).

---

## Seeing a value part-way: `log` (v3.9.0+)

A function's workings never show up in `debug: console` or the [debug report](Debug-Report):
you see what went in and what came out, not what happened between. Put a `log` step in the
chain and the value at that point goes to the browser console, then carries on unchanged:

```yaml
decluttering_templates:
  first_name:
    function: '[[value|to_list|log:entries|first]]'
```

`[[x|log]]` builds exactly what `[[x]]` builds. Each line starts with the time, to the
millisecond, and the card's name, so lines from one build can be told from the next. A
mapping or a list goes to the console as an object you can open up, and a value that is
not there shows as `(no value)`.

| Written | Writes |
| --- | --- |
| `log` | the value, at the console's info level |
| `log:after merge` | the value, labelled `after merge` |
| `log:after merge,warn` | the same at the warn level: `debug`, `info`, `warn` or `error` |
| `log:"a, b",debug` | a label with a comma in it, quoted |

A single argument is always the label, so `log:error` is a line labelled `error` at the info
level. `log` only writes while the card has `debug:` set, so it can stay in a template you
are working on without filling the console on every dashboard that uses it. A function logs
for the card that called it, and so does a `log` inside a value the template works out on the way: a `let:` or `default:` entry, or a declared variable's `default:` *(v3.10.0+)*. Such a value writes its line once per build, however many placeholders read it. A `log` inside an item template that such a value fills through `with:` or `repeat:` writes too, once for each copy, and so does one in an item template's `for_each` or in a copy's `if:` condition. The editor's checks, the lint and the health card never write.

---

## Limits

- A function sees only its value, its arguments and its own `default:` and `let:`. Pass
  anything else in.
- It hands on text, a number, or a true or false; never a mapping or a list.
- A built-in step of the same name always wins.
- A function that calls itself, however indirectly, gives nothing.
- [Sharing a template](Sharing-a-Template) that calls a function sends the function along under
  `includes:`, as it does a template it extends.
- The [JSON schema](Defining-Templates#checking-yaml-as-you-type-the-json-schemas-v290) cannot
  know your function names, so it lets any step name through. The card editor, the lint and
  the [command-line lint](Command-Line-Lint) know the dashboard's functions and check them.

## See also

- [Placeholder Reference](Placeholder-Reference) - every built-in step
- [Variables](Variables) - `default:`, `let:` and the steps
- [List Entries](List-Entries) - `with:` and `repeat:`, for a block rather than a value
