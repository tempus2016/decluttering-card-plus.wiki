# Recipes

Complete, copy-paste examples. Swap the entity IDs for your own.

Each recipe shows the template first, then how to use it.

---

## 1. Room card

The classic: one card per room, with a light and a temperature.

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
```

![Four room summary cards](images/overview.png)

---

## 2. Alert that only appears when it matters

One template, three instances, each watching a different sensor. Cards whose condition is
not met vanish without leaving a gap.

```yaml
decluttering_templates:
  motion_alert:
    card:
      type: tile
      entity: '[[sensor]]'
      name: '[[name]]'
      visibility:
        - condition: state
          entity: '[[sensor]]'
          state: '[[show_when]]'
    default:
      - show_when: 'on'
      - name: Motion
```

```yaml
- type: custom:decluttering-card-plus
  template: motion_alert
  variables:
    - sensor: binary_sensor.hallway_motion
    - name: Hallway motion

- type: custom:decluttering-card-plus
  template: motion_alert
  variables:
    - sensor: binary_sensor.garage_door
    - name: Garage door
    - show_when: 'off'
```

![Alert cards, only the matching ones rendered](images/visibility.png)

See [Visibility](Visibility).

---

## 3. Floorplan markers

```yaml
decluttering_templates:
  room_marker:
    element:
      type: state-icon
      entity: '[[light]]'
      tap_action:
        action: toggle
      style:
        transform: translate(-50%, -50%)
        '--paper-item-icon-color': white
        background-color: rgba(30, 41, 59, 0.75)
        border-radius: 50%
        padding: 6px
```

```yaml
- type: picture-elements
  image: /local/floorplan.svg
  elements:
    - type: custom:decluttering-card-plus
      template: room_marker
      variables:
        - light: light.living_room
      style:
        top: 32%
        left: 26%
    - type: custom:decluttering-card-plus
      template: room_marker
      variables:
        - light: light.kitchen
      style:
        top: 32%
        left: 72%
```

![A floorplan with templated markers](images/elements.png)

See [Elements](Elements).

---

## 4. A tidy Entities card

```yaml
decluttering_templates:
  temperature_row:
    row:
      entity: '[[entity]]'
      name: '[[name]]'
      icon: '[[icon]]'
    default:
      - icon: mdi:thermometer
```

```yaml
- type: entities
  title: Temperatures
  entities:
    - type: custom:decluttering-card-plus
      template: temperature_row
      variables:
        - entity: sensor.living_room_temperature
        - name: Living Room
    - type: custom:decluttering-card-plus
      template: temperature_row
      variables:
        - entity: sensor.living_room_humidity
        - name: Living Room humidity
        - icon: mdi:water-percent
```

![An Entities card built from row templates](images/rows.png)

See [Rows](Rows).

---

## 5. Badges for the top of a view

```yaml
decluttering_templates:
  power_badge:
    badge:
      type: entity
      entity: '[[entity]]'
      name: '[[name]]'
      color: '[[color]]'
      show_name: true
    default:
      - color: blue
```

```yaml
views:
  - type: sections
    badges:
      - type: custom:decluttering-card-plus
        template: power_badge
        variables:
          - entity: sensor.solar_power
          - name: Solar
          - color: yellow
      - type: custom:decluttering-card-plus
        template: power_badge
        variables:
          - entity: sensor.house_power
          - name: House
          - color: red
```

![Badges from one template](images/badges.png)

See [Badges](Badges).

---

## 6. One template, several widths

Pass the grid width in as a number.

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
  variables:
    - entity: sensor.solar_power
    - name: Solar
    - cols: 12

- type: custom:decluttering-card-plus
  template: sized_tile
  variables:
    - entity: sensor.kitchen_temperature
    - name: Kitchen
    - cols: 4
```

![One template at three different widths](images/sections.png)

---

## 7. Themed card with a colour variable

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
    - light: light.kitchen
    - room: Kitchen
    - accent: '#c2410c'
```

![Cards with different accent colours](images/styling.png)

See [Styling](Styling).

---

## 8. Defaults that build on each other

`label` is derived from `area` unless you override it outright.

```yaml
decluttering_templates:
  area_sensor:
    card:
      type: tile
      entity: '[[entity]]'
      name: '[[label]]'
      icon: '[[icon]]'
    default:
      - label: '[[area]] temperature'
      - area: Living Room
      - entity: sensor.living_room_temperature
      - icon: mdi:thermometer
```

```yaml
- type: custom:decluttering-card-plus
  template: area_sensor

- type: custom:decluttering-card-plus
  template: area_sensor
  variables:
    - area: Bedroom
    - entity: sensor.bedroom_temperature

- type: custom:decluttering-card-plus
  template: area_sensor
  variables:
    - label: Solar output right now
    - entity: sensor.solar_power
    - icon: mdi:solar-power
```

![Defaults, partial override and full override](images/defaults.png)

See [Variables](Variables).

---

## 9. A shared template library

Keep templates on one dashboard and borrow them everywhere else.

```yaml
# dashboard: shared-templates
decluttering_templates:
  house_room:
    card:
      type: tile
      entity: '[[light]]'
      name: '[[room]]'
      icon: '[[icon]]'
      features:
        - type: toggle
    default:
      - icon: mdi:lightbulb

views:
  - title: Library
    cards: []
```

```yaml
# every other dashboard
decluttering_templates_from:
  - shared-templates

views:
  - title: Home
    cards:
      - type: custom:decluttering-card-plus
        template: house_room
        variables:
          - light: light.kitchen
          - room: Kitchen
```

![A dashboard rendering borrowed templates](images/shared-templates.png)

See [Sharing Templates Between Dashboards](Sharing-Templates-Between-Dashboards).

---

## 10. A template built from other templates

```yaml
decluttering_templates:
  room_light:
    card:
      type: tile
      entity: '[[light]]'
      name: '[[room]]'
      features:
        - type: toggle

  room_pair:
    card:
      type: horizontal-stack
      cards:
        - type: custom:decluttering-card-plus
          template: room_light
          variables:
            - light: '[[light_a]]'
            - room: '[[room_a]]'
        - type: custom:decluttering-card-plus
          template: room_light
          variables:
            - light: '[[light_b]]'
            - room: '[[room_b]]'
```

```yaml
- type: custom:decluttering-card-plus
  template: room_pair
  variables:
    - light_a: light.living_room
    - room_a: Living Room
    - light_b: light.kitchen
    - room_b: Kitchen
```

Edit `room_light` and both halves change.

---

## 11. Light tiles grouped by room

You want every room's lights on one card, each room under its own heading, without listing
a single light.

```yaml
decluttering_templates:
  light_tile:
    card:
      type: tile
      entity: '[[entity]]'
      features:
        - type: toggle
  room_lights:
    card:
      type: vertical-stack
      cards:
        - type: heading
          heading: '[[area]]'
        - type: custom:decluttering-card-plus
          template: light_tile
          columns: 2
          for_each: '[[items]]'
```

```yaml
- type: custom:decluttering-card-plus
  template: room_lights
  columns: 2
  min_column_width: 300
  for_each_from:
    areas: true
    with:
      domain: light
```

`areas: true` makes one copy per area, and `with:` hands each copy the lights in it as
`items`, which the inner card repeats over. A room with no lights is left out, and a new
light or room appears without touching the dashboard.

See [Repeating a Template](Repeating-a-Template#a-card-per-area-listing-what-is-in-it-v120).

---

## 12. Radiators, warmest room first

You want a thermostat card per radiator valve, ordered by how warm each room is when the
dashboard opens.

```yaml
decluttering_templates:
  room_thermostat:
    card:
      type: thermostat
      entity: '[[entity]]'
      name: '[[area]]'
```

```yaml
- type: custom:decluttering-card-plus
  template: room_thermostat
  columns: 3
  min_column_width: 220
  for_each_from:
    domain: climate
    require: area
    sort: -attr:current_temperature
```

`sort: -attr:current_temperature` reads each thermostat's attribute and the minus puts the
highest first. `require: area` drops any valve not yet put in a room, so every card has a
name. The order is taken when the card is built, not kept up to date as rooms warm up.

See [Repeating a Template](Repeating-a-Template#ordering-by-an-attribute-with-sort-attr-v150).

---

## 13. A navigation strip that follows the dashboard

You want a row of buttons, one per view, that stays right when you add, rename or reorder
views.

```yaml
decluttering_templates:
  view_button:
    card:
      type: button
      name: '[[name]]'
      icon: '[[icon]]'
      tap_action:
        action: navigate
        navigation_path: '[[navigation_path]]'
```

```yaml
- type: custom:decluttering-card-plus
  template: view_button
  columns: 4
  for_each_from:
    views: true
    exclude: Settings
```

`views: true` repeats over the views of the dashboard the card sits on, in the dashboard's
order, and each copy carries a ready-made `navigation_path`. Subviews are left out, and
`exclude:` drops a view by its title or path.

See [Repeating a Template](Repeating-a-Template#repeating-over-the-dashboards-views-views-v200).

---

## 14. One list per floor, in floor order

You want an Entities card for each floor of the house, listing that floor's lights, from the
bottom of the house up.

```yaml
decluttering_templates:
  floor_lights:
    card:
      type: entities
      title: '[[floor]]'
      entities: '[[entities]]'
```

```yaml
- type: custom:decluttering-card-plus
  template: floor_lights
  for_each_from:
    floors: true
    sort: level
    with:
      domain: light
```

Floors come in name order unless asked otherwise. `sort: level` uses the level you gave each
floor in Home Assistant, as a number, so the basement at `-1` comes before the ground floor
at `0`. `with:` hands each floor its lights as `entities`, a list of ids the Entities card
takes as it is, and a floor with no lights is left out.

See [Repeating a Template](Repeating-a-Template#repeating-over-devices-floors-and-labels-devices-floors-labels-v180).

---

## 15. A warning at the top of the dashboard when a template breaks (v2.9.0+)

You want to know when a card has lost its template or been left without a value, without
opening an editor to find out, and you do not want anything there on a good day.

```yaml
views:
  - title: Home
    badges:
      - type: custom:decluttering-card-plus-health-card
        hide_when_clean: true
```

The badge counts the templated cards and badges on the dashboard that point at a template
that is not there, leave a declared variable unset, or use a deprecated template. While there
are none it takes itself away and the row closes up. Click it for the full list, with a button
to open each card.

See [The Health Card and Badge](Health).

---

## 16. Checking YAML dashboards on every push (v2.9.0+)

Your dashboards are YAML files in a Git repository, and you want a misspelt template or step
caught before it reaches Home Assistant.

```yaml
# .github/workflows/dashboards.yml
name: Check dashboards
on: [push, pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/checkout@v4
        with:
          repository: tempus2016/decluttering-card-plus
          ref: v2.9.0
          path: dcp
      - run: node dcp/bin/dcp-lint.js lint --format=github dashboards/
```

A template that does not exist fails the run; a misspelt step shows as a warning on
the file in the pull request. See [Checking Dashboards from the Command Line](Command-Line-Lint).
