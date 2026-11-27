# Decluttering Card Plus

Write a card once, use it everywhere.

If your dashboard repeats the same block of YAML for every room, every light or every
sensor, this card lets you write that block **once** as a *template*, then drop it in as
many times as you like — passing in the bits that change as *variables*.

![Four room cards built from a single template](images/overview.png)

Every card above came from one template of about twenty lines, the room card on [Cards](Cards). Adding a fifth room is one more card naming its light and sensor.

---

## Start here

| If you want to… | Read |
| --- | --- |
| Get it installed | [Installation](Installation) |
| Build your first template in five minutes | [Quick Start](Quick-Start) |
| Turn a tile card you already have into a template, every line explained | [Your First Template](Your-First-Template) |
| Make a template from cards you already have, or by answering a few questions | [Template Builder](https://tempus2016.github.io/decluttering-card-plus/builder.html) |
| See what a placeholder gives back, step by step | [Try a Placeholder](https://tempus2016.github.io/decluttering-card-plus/playground.html) |
| Paste your templates and a card, and see what it builds *(v2.10.0+)* | [Try a Template](https://tempus2016.github.io/decluttering-card-plus/try-template.html) |
| See real cards on a made-up house in your browser, with their YAML *(v3.5.0+)* | [Live Demo](https://tempus2016.github.io/decluttering-card-plus/live-demo.html) |
| See how the pieces fit together before diving in | [How It Fits Together](Concepts) |
| Learn it properly, one step at a time | [Defining Templates](Defining-Templates) → [Using Templates](Using-Templates) → [Variables](Variables) |
| Look up a key, a placeholder step or a repeat option | [Configuration Reference](Configuration-Reference) · [Placeholder Reference](Placeholder-Reference) · [Repeat Reference](Repeat-Reference) · [A to Z](https://tempus2016.github.io/decluttering-card-plus/A-to-Z.html) |
| Make a template pleasant for other people to use | [Describing Variables](Describing-Variables) |
| Move over from the original card | [Migrating from decluttering-card](Migrating-from-decluttering-card) |
| Move over from Streamline card | [Migrating from Streamline card](Migrating-from-Streamline-card) |
| Fix something that is not working | [Troubleshooting](Troubleshooting) |
| See what changed in a release | [Releases](https://github.com/tempus2016/decluttering-card-plus/releases) |

> Headings marked **(v1.1.0+)** arrived in that release. If a page describes something your
> copy does not do, check which version you have in the Marketplace (HACS before 2026.11).

## What you can template

A template holds exactly one piece of dashboard content. Which kind you pick decides where
you can use it.

| Type | Key | Goes in | Page |
| --- | --- | --- | --- |
| Card | `card:` | Anywhere a card goes | [Cards](Cards) |
| Badge | `badge:` | The badge row at the top of a view | [Badges](Badges) |
| Row | `row:` | Inside an Entities card | [Rows](Rows) |
| Element | `element:` | Inside a Picture Elements card | [Elements](Elements) |
| Several cards at once *(v1.14.0+)* | `group:` | Anywhere a card goes, each card laid out by the section | [Cards](Cards#a-set-of-cards-as-one-card-group-v1140) |
| An entry for another template's list *(v2.3.0+)* | `item:` | Inside a card's own list, through `with:` and `repeat:` | [List Entries](List-Entries) |

## Features

| Feature | Page |
| --- | --- |
| Variables, default values, defaults that reference other variables, and a value looked up by another variable *(v1.15.1+)* | [Variables](Variables) |
| Describe your variables so cards get entity pickers instead of YAML | [Describing Variables](Describing-Variables) |
| Render one template once per item in a list, or per thing Home Assistant knows about | [Repeating a Template](Repeating-a-Template) |
| A whole section, or a badge, per item, laid out by Home Assistant *(v1.11.0+)* | [Repeating Sections and Badges](Repeating-Sections) |
| Ask Home Assistant what an entity is called, and leave out what nothing sets *(v1.1.0+)* | [Variables](Variables) |
| Sums, list steps, more answers from Home Assistant, translated words, and a card that follows an entity's state when you ask it to *(v2.0.0+)* | [Variables](Variables) |
| Templates that pick themselves by entity domain, extend several parents, edit a parent's lists, retire with `deprecated:`, carry `examples:`, and show an `on_error:` card instead of an error *(v2.0.0+)* | [Using Templates](Using-Templates) |
| A whole view per room, floor or anything, from a dashboard strategy, and repeats over the dashboard's views or a Jinja list *(v2.0.0+)* | [Repeating Sections and Badges](Repeating-Sections#a-view-per-item-the-dashboard-strategy-v200) |
| Share one template library, and the values every template falls back on, across dashboards | [Sharing Templates Between Dashboards](Sharing-Templates-Between-Dashboards) |
| Send a template to someone else, and import theirs, as text or *(v2.1.0+)* as a file | [Sharing a Template](Sharing-a-Template) |
| Browse and install templates other people have posted on GitHub *(v1.15.0+)* | [Sharing a Template](Sharing-a-Template#templates-other-people-have-shared-v1150) |
| A shared template that speaks each viewer's language, with its texts in a `language:` block *(v2.10.0+)* | [Translating a Shared Template](Template-Translations) |
| Several cards from one decluttering card, each laid out by the section *(v1.14.0+)*, or several badges in the badges row *(v1.15.0+)* | [Cards](Cards#a-set-of-cards-as-one-card-group-v1140) |
| Show and hide templated cards with `visibility` conditions | [Visibility](Visibility) |
| Inject CSS, with variables substituted into it | [Styling](Styling) |
| Point-and-click editors, including what a card actually builds *(v1.1.0+)* | [Visual Editors](Visual-Editors) |
| Tidy a dashboard: find copy-pasted cards and make them one template, rename a variable everywhere, search every dashboard for a value, and undo the last rewrite *(v2.0.0+)* | [Visual Editors](Visual-Editors#similar-cards-v200) |
| Write out how a card was built, secrets taken out, ready to paste into an issue *(v2.0.0+)*, and read it formatted on the card *(v2.1.0+)* | [Troubleshooting](Troubleshooting#to-send-to-someone-else-debug-report-v200) |
| Turn any setting into a variable, declutter a whole section into a group, and drag variables and a group's cards into order *(v2.1.0+)* | [Visual Editors](Visual-Editors#turn-a-setting-into-a-variable-v210) |
| Get back a template a save deleted or replaced *(v2.1.0+)* | [Visual Editors](Visual-Editors#getting-back-a-deleted-or-replaced-template-v210) |
| Everything in your own language — Dutch, English, French, German, Portuguese and Spanish so far *(v1.2.0+)* | [Translations](Translations) |
| A row or a button per item inside one card's own list, from a block written once *(v2.3.0+)* | [List Entries](List-Entries) |
| Checks a template makes on the values it is given, a card of its own while one fails, and `strict:` set per level or for a whole dashboard *(v2.9.0+)* | [Checks and Strict](Checks-and-Strict) |
| Times as words, counts and numbers in the viewer's language, colours worked out from one, `unless:`, `switch:`, `raw` and `yaml` *(v2.9.0+)* | [Variables](Variables) |
| A whole dashboard written once as a template *(v2.9.0+)*, and a section from a template through the section strategy *(v2.9.0+)* | [Page Templates](Page-Templates) · [Repeating Sections and Badges](Repeating-Sections) |
| A template that leaves a place the card fills with its own cards *(v2.9.0+)* | [Slots](Slots) |
| A step of your own, written once as a template and called like any other step *(v2.10.0+)* | [Templates as Steps](Custom-Steps) |
| Rows and picture elements that repeat in place, and a template that decides which copies are worth building *(v2.9.0+)* | [Repeating a Template](Repeating-a-Template) · [Visibility](Visibility) |
| Different values while a card or the screen is narrow *(v2.9.0+)* | [Visibility](Visibility#different-values-on-a-phone-variables_mobile-v290) |
| Presets from a template's examples, versions and what changed, and JSON schemas for YAML editors *(v2.9.0+)* | [Defining Templates](Defining-Templates) |
| A card that cannot be built names the line that failed and offers the fix *(v2.9.0+)* | [Cards](Cards#when-a-card-cannot-be-built-the-error-card-v290) |
| Every card with a missing template, an unset variable or a deprecated template, on the dashboard itself *(v2.9.0+)* | [Health Card and Badge](Health) |
| The debug report as a tree you can search, with warnings first and a box to try a placeholder in *(v2.9.0+)* | [Reading the Debug Report](Debug-Report) |
| A preview in light and dark at phone and tablet width, a pause for previews that are costly to build, an extends family tree, Compare with, a template gallery, and a converter from button-card and auto-entities *(v2.9.0+)* | [Visual Editors](Visual-Editors) · [Sharing a Template](Sharing-a-Template) |
| Check YAML dashboards from a shell or on every push *(v2.9.0+)* | [Command-Line Lint](Command-Line-Lint) |
| Every key, every placeholder step and every repeat option, each with an example | [Configuration Reference](Configuration-Reference) · [Placeholder Reference](Placeholder-Reference) · [Repeat Reference](Repeat-Reference) |
| Worked, copy-paste examples | [Recipes](Recipes) |

## The idea in thirty seconds

**Without a template**, four rooms means four copies of the same card, and four places to
edit when you change your mind:

```yaml
- type: tile
  entity: light.living_room
  name: Living Room
  features:
    - type: toggle
- type: tile
  entity: light.kitchen
  name: Kitchen
  features:
    - type: toggle
# …and two more
```

**With a template**, the shape is written once:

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

and each use is two lines of what actually differs:

```yaml
- type: custom:decluttering-card-plus
  template: room_light
  variables:
    - light: light.living_room
    - room: Living Room
- type: custom:decluttering-card-plus
  template: room_light
  variables:
    - light: light.kitchen
    - room: Kitchen
```

![Four tiles from one template with different variables](images/variables.png)

Change the template — add an icon, swap the card type, add a feature — and all four change
together.

---

## About this project

Decluttering Card Plus is a maintained continuation of
[custom-cards/decluttering-card](https://github.com/custom-cards/decluttering-card),
combining work by [RomRider](https://github.com/RomRider) (the original card),
[j9brown](https://github.com/j9brown) (visual editors, rows and elements) and
[simbaja](https://github.com/simbaja) (lit 3 / TypeScript 5, the `style` option), plus
badges, cross-dashboard templates, `visibility` support and a pile of substitution fixes.

MIT licensed, as was everything it builds on.
