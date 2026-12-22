# Checking Dashboards from the Command Line (v2.9.0+)

Dashboards kept as YAML files can be checked without opening Home Assistant. The checks are
the template editor's own: placeholders that cannot work, such as a misspelt step, variables
read but never declared, cards passing a variable their template never reads, templates used
nowhere or missing, `extends:` loops, deprecated templates still in use, *(v3.2.0+)* keys
in a template's definition that nothing reads, such as a misspelt `variblees:`, and
*(v3.7.0+)* an `extends:` naming a template that does not exist, or an `if:` that reads the
variable it is the value of.

## Get the linter (v3.9.1+)

The card is not published to npm, so there is no `npx`. The linter is two files, `dcp-lint.js` and `cli-lint.cjs`, and every GitHub release carries both. Download them into one folder and run `dcp-lint.js`:

```
curl -fsSLO https://github.com/tempus2016/decluttering-card-plus/releases/latest/download/dcp-lint.js
curl -fsSLO https://github.com/tempus2016/decluttering-card-plus/releases/latest/download/cli-lint.cjs
node dcp-lint.js lint dashboards/rooms.yaml dashboards/cameras/
```

The `releases/latest/download/` links always fetch the newest release. To stay on one version, use `releases/download/vX.Y.Z/` instead, for example `https://github.com/tempus2016/decluttering-card-plus/releases/download/v3.9.1/dcp-lint.js`. Run the same two lines again to update.

The linter needs Node.js wherever it runs. The Home Assistant container has no Node, so run it on a PC, in CI or in VS Code (see below).

A clone of the repository works too (`node decluttering-card-plus/bin/dcp-lint.js lint …`), but it gives whatever is on `main`, including work that is not released yet.

### Keeping a copy in your config folder

If you lint your dashboard files from another machine that reads your Home Assistant config folder, Home Assistant can keep the copy current. This `shell_command` downloads both files into `/config/scripts/dcp-lint/`. Call it from an automation or a script after you update the card:

```yaml
# configuration.yaml
shell_command:
  update_dcp_lint: >-
    mkdir -p /config/scripts/dcp-lint &&
    curl -fsSL -o /config/scripts/dcp-lint/dcp-lint.js https://github.com/tempus2016/decluttering-card-plus/releases/latest/download/dcp-lint.js &&
    curl -fsSL -o /config/scripts/dcp-lint/cli-lint.cjs https://github.com/tempus2016/decluttering-card-plus/releases/latest/download/cli-lint.cjs
```

This only fetches the files. Running them still needs Node.js on the machine that runs the linter.

## Reading the output

A directory is read for every `.yaml` and `.yml` file in it and in the folders under it. The
word `lint` is optional. Each finding prints with its level, its line, what is wrong, and where
in the dashboard:

```
dashboards/rooms.yaml
  warning    2  Cards using "room_tile" on Rooms that pass "colour", which the template never reads: 1.  [template: room_tile]
  info       5  Read here but neither declared nor given a default, so every card has to set them: light.  [room_tile.card.entity]
  warning    6  [[room|titel]]: "titel" is not a transform, a lookup or a fallback this card knows, so the placeholder will show as written.  [room_tile.card.name]
  info       6  Read here but neither declared nor given a default, so every card has to set them: room.  [room_tile.card.name]
  info       7  "old_tile" is deprecated (Use room_tile instead) and still used by: Rooms (1).  [old_tile]
  info      11  Read here but neither declared nor given a default, so every card has to set them: light.  [old_tile.card.entity]
  error     27  The template "room_tlie" doesn't exist in decluttering_templates or in a custom:decluttering-template card. Did you mean "room_tile"?  [template: room_tlie]

1 error, 2 warnings, 4 info in 1 file · 0.0 s
```

The line is that of the key the finding is about: *(v3.9.1+)* for a problem inside a template, the line of that key in the template's definition, such as the `name:` holding a misspelt step; for a whole template, the template's own line, even when cards using it come earlier in the file; for a card naming a missing template, the card's `template:` line. A variable read but not declared gets one finding per variable, each at the place it is read. The part in brackets at the end is the path to that key.

*(v3.10.0+)* A slip in the dashboard's `decluttering_defaults` is reported once, at its own line, not once for each template. A template's `defaults:` and an item template's `item:` body are read for mistakes in how they are written. A file that will not parse is reported at the line the parser stopped on. A name under `decluttering_template_defaults` that its template never reads gets a warning with the close name, if there is one.

*(v3.11.1+)* Half-written templates and cards are named too. These are errors: a template with nothing under its name that a card uses, a template whose `card:`, `row:`, `badge:`, `element:` or `group:` has nothing under it, and a card whose `template:` is missing, empty, a list or a mapping (a card using `template_by_domain:` needs none). An `extends:` entry that is not a name, such as a number or an empty `-` line, is a warning, because the build skips it. An empty template nothing uses is only reported as unused.

*(v3.11.0+)* Findings switched off with `lint_ignore:` or `decluttering_lint_ignore:` (see [Health](Health#ignoring-findings-v3110)) are not printed and are not in `--format=json`, but the summary line counts them: `0 errors, 0 warnings, 0 info in 1 file, 3 ignored`. An error is never switched off, so the exit code does not change.

## Output for a pull request, or a program

| Flag | Prints |
| --- | --- |
| `--format=text` | The lines above, the default |
| `--format=github` | GitHub Actions annotations (`::error file=…,line=…,col=…::`), so findings show on the files of a pull request |
| `--format=vscode` *(v3.9.0+)* | One line per finding, `file:line:column: level: message`, for a VS Code problem matcher. *(v3.9.1+)* The column is where the key starts; a finding with no known line uses line 1, column 1. *(v3.10.0+)* Nothing else is printed: no summary line, and the note about `!include` goes to stderr |
| `--format=json` | One JSON list of findings, each with `file`, `level`, `line`, *(v3.9.1+)* `column`, `path`, `message` and `template`, and no summary line |

## Exit codes

| Code | When |
| --- | --- |
| `0` | Nothing worse than a warning. A misspelt step is a warning: it is printed and the run still passes |
| `1` | Something is an error: a template that does not exist or is empty, an `extends:` loop |
| `2` | The command could not run: a path that cannot be read, no `.yaml` files found, or an unknown option |

So a pre-commit hook or a workflow fails on what breaks a dashboard and reports the rest.

*(v3.10.0+)* `--exit-zero` keeps the exit code at `0` whatever is found, for a VS Code task, which reports a non-zero exit as a failed task. Bad arguments and unreadable files still exit `2`.

## Templates from other dashboards (v3.10.0+)

A dashboard can use templates it does not define, from the dashboards named in `decluttering_templates_from` or from the library dashboard. The card renders these, but the linter cannot see them, so it reports each one as a template that does not exist and each borrowed `extends:` parent as missing. Point `--templates=` at the files that define them:

```
node dcp-lint.js lint --templates=shared/ dashboards/
```

`--templates=` takes a file or a directory and can be given more than once; when two files define the same name, the later one wins. Those files are read for their templates, in `decluttering_templates` and in `custom:decluttering-template` cards, and are not checked themselves. A file given both ways is still checked as usual. The templates they define count as defined for every dashboard checked, so a card naming one, an `extends:` parent among them and a `decluttering_template_defaults` entry for one are not reported. Item and function templates among them can head a placeholder, `[[row_item|with...]]`, without being reported as a variable nobody declared. A path that cannot be read, or one with no `.yaml` files in it, exits `2`.

A directory is read with every folder under it. To pick out template files from a big folder, such as your Home Assistant config folder, give a pattern instead. `*` matches any run of characters and `?` matches one character, in the file name only:

```
node dcp-lint.js lint '--templates=/config/decluttering*.yaml' dashboards/
```

A pattern reads the matching `.yaml` and `.yml` files in that one folder. It does not go into the folders under it, so unreadable entries elsewhere in the folder cannot fail the run. Names starting with a dot are skipped unless the pattern starts with a dot, and matching is case-sensitive. Put quotes round the value in a shell, so the shell leaves the `*` for the linter. A `*` or `?` in a folder part of the path, such as `/config/*/templates.yaml`, is refused and exits `2`, and so is a pattern that matches no `.yaml` file.

A file that holds only templates, each top-level key a template's name, is read too. That is the file `decluttering_templates: !include templates.yaml` brings in, so a dashboard set up that way can be checked with `--templates=templates.yaml`.

## In GitHub Actions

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

The second checkout fetches the card's repository beside yours. Pin `ref:` to a release so a
new version of the checks cannot fail a run you did not change.

## In VS Code (v3.9.0+)

With `--format=vscode` each finding is one line that VS Code's problem matchers can read, so a task underlines the problems in your dashboard files and lists them in the Problems panel. Add a task to `.vscode/tasks.json` in the folder that holds your dashboards, pointing at your clone of the card's repository:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Check dashboards",
      "type": "shell",
      "command": "node <path-to-clone>/bin/dcp-lint.js lint --format=vscode --exit-zero ${workspaceFolder}",
      "problemMatcher": {
        "owner": "decluttering-card-plus",
        "fileLocation": ["autoDetect", "${workspaceFolder}"],
        "pattern": {
          "regexp": "^(.*):(\\d+):(\\d+):\\s+(error|warning|info):\\s+(.*)$",
          "file": 1,
          "line": 2,
          "column": 3,
          "severity": 4,
          "message": 5
        }
      }
    }
  ]
}
```

*(v3.9.1+)* The pattern reads the line and the column, so VS Code marks the key the finding is about. On v3.9.0 the column is always 1: leave `"column": 3` out there, and VS Code underlines the whole line. Run it with Terminal → Run Task… → Check dashboards. VS Code's built-in `$gcc` matcher also reads the error and warning lines, but it skips the info ones, so use the pattern above to see everything.

*(v3.10.0+)* `--exit-zero` stops VS Code from reporting the task as failed, and from bringing the terminal forward, when something is an error; the Problems panel still shows it as one. The vscode format prints nothing but the problem lines. If your dashboards borrow templates from another file, add `--templates=` before the last argument. When the templates sit among other files, use a pattern, quoted so the shell leaves it alone: `"command": "node <path-to-clone>/bin/dcp-lint.js lint --format=vscode --exit-zero '--templates=${workspaceFolder}/decluttering*.yaml' ${workspaceFolder}"`. On versions before v3.10.0, leave both options out.

## What it cannot know

Without Home Assistant it cannot tell which entities, areas or labels exist, so a repeat that
will match nothing is not reported, and the messages are always in English.

Home Assistant's own tags, `!include`, `!secret`, `!include_dir_merge_list` and the rest, are
read without failing, but what they bring in is not followed. The summary says when it met one (*(v3.10.0+)* with `--format=vscode`, this note goes to stderr):

```
not followed: !include - what they bring in was not checked
```

In a file that uses one, the checks that need the whole dashboard are skipped, since part of it
is somewhere else: a card pointing at a template that does not exist, or a template nothing
uses, is not reported there.

---

→ [Recipes](Recipes#34-checking-yaml-dashboards-on-every-push-v290) · [Visual Editors](Visual-Editors#dashboard-health-v160) · [Troubleshooting](Troubleshooting)

*(v3.10.0+)* A file that holds only templates can be checked on its own: `node dcp-lint.js lint templates.yaml`. Each template is checked at its own line. Nothing is said there about templates nothing uses or variables no card sets, because the cards are in another file.
