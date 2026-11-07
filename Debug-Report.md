# Reading the Debug Report (v2.9.0+)

[`debug: report`](Troubleshooting#to-send-to-someone-else-debug-report-v200) puts a panel under
a card with everything about how it was built, ready to copy into an issue or a forum post.
That page covers what goes into the report and what is taken out of it. This one covers the
panel itself as it is from v2.9.0: the warnings first, a tree to fold and search, a box to try
a placeholder against the build, and an issue form filled in for you.

```yaml
type: custom:decluttering-card-plus
template: report_tile
debug: report
for_each:
  - entity: light.kitchen
    room: kitchen
  - entity: light.hallway
    room: hallway
```

![The debug report panel: Copy and Download, Try a placeholder folded, then Show it as a tree, formatted, the Markdown and Copy as GitHub issue, a Find in report box, the two warnings open at the top, the card as built, and the build folded under it](images/v290-report-tree.png)

*A misspelt step in a repeat of two: both copies warn, and the warnings are the first thing in
the report.*

---

## The warnings come first (v2.9.0+)

Every warning any build in the report gave is listed at the top, before the card as built and
before any build is unfolded, each with the build it came from: *"report_tile" › Copy 2 of 2*.
Before v2.9.0 a warning sat inside the build that gave it, folded away, and a report with
twenty builds hid the one line that mattered. The Markdown text has the same list at the top,
so it reaches whoever you send it to as well.

When a template's [`checks:`](Checks-and-Strict) fail, a **Failed checks** list comes before
the warnings, with each check's level, message and the build it failed in. A check at level
`info` is said in the browser console only, and is not listed.

---

## Three ways to read it (v2.9.0+)

Under **Show the report**:

- **Show it as a tree** is the default. The warnings and the card as built are open; each build
  is a node you fold open, with its template, its variables, its placeholders and what each
  became, what was taken out, its own warnings and its result, each a node of its own with a
  count beside it. A build's node says how long it took and how many warnings it gave.
- **Show it formatted** is the report as GitHub will show it once pasted, as it was in v2.1.0.
- **Show the Markdown** is the text that **Copy** and **Download** give you.

### Find in report

The tree has a **Find in report** box. Type part of a name, a value or an entity id and the
tree narrows to the nodes that mention it, every one opened so the hits are in view, with a
count of the matches. *Nothing in the report mentions that.* means just that: the value never
reached any build, which is often the answer.

---

## Try a placeholder in the report (v2.9.0+)

![Try a placeholder opened in the report: Read it in "report_tile" › Copy 2 of 2, the placeholder [[room|title]], chips to add a step, and a table: room gives hallway from the variables, title gives Hallway, result Hallway](images/v290-report-try.png)

The report says what each placeholder became. When the question is what a *different* one
would have become, **Try a placeholder** at the top of the panel answers it without editing
the card. It is the template editor's
[tool](Visual-Editors#tools-and-try-a-placeholder-v260), fed by the build rather than an
example:

- **Read it in** picks the build: the card itself, or each copy when it repeats, each card
  built inside it, and each `with:` or `repeat:` fill of an item template. The same name can mean
  something different in each, which is often the very thing being chased.
- **Placeholder** offers each of that build's variables and every placeholder it met, or type
  your own. The chips under it add a step.
- The table shows what each step handed to the next and where the value came from, and the
  last row the result and what kind of value it is. A step that refuses what it is given
  stops the chain and says why.

It reads Home Assistant as it is now, not as it was when the card built, so a state may have
moved on since. Anything the report would take out is taken out here too, unless the card has
`redact: false`.

---

## Copy as GitHub issue (v2.9.0+)

**Copy as GitHub issue** opens a new bug report on the project's GitHub in a new tab, with the
form filled in from the report: the versions, the template, the card as built, the warnings
and the whole report. Nothing is sent: the form is yours to read, finish and submit, and it
still needs saying what you expected and what you saw instead.

A long report does not fit in a web address. Then the panel puts the report on the clipboard,
the form opens with the rest filled in, and it says where to paste it.

---

→ [Troubleshooting](Troubleshooting#to-send-to-someone-else-debug-report-v200) · [Checks and Strict](Checks-and-Strict) · [Visual Editors](Visual-Editors)
