# Nucleus Developer Notes

A Typst template for Nucleus Developer Notes (DevNotes), for use with MyST Markdown (`myst build --typst`).

![](thumbnail.png)

## Design

- **The author's text is set verbatim.** The template adds no fields or wording of its own, except a one-line notice where a video cannot be printed.
- **Apparatus on the left, text on the right.** Front matter, contents, captions and link addresses sit in a left column beside the text they belong to.
- **Everything is addressable.** Paragraphs, bullets and numbered steps carry a section address (`2.1`, `2.1.3`), so a claim can be cited as "paragraph 4.2".
- **Checkboxes only where the author wrote them.** See [Checkboxes](#checkboxes).
- **Prints in black and one dark green.** No background colours.
- **The abstract is optional.** Without one, the contents take its place.
- **The licence is on page 1**, both licences for a CERN-OHL-P note, linked to [docs.nucleus.engineering/license](https://docs.nucleus.engineering/license). Longer statements close the note: what each licence covers, and where the source is.

## Use it

In `project.exports` of a DevNote's `curvenote.yml`:

```yaml
- format: typst
  template: https://github.com/nucleus-eng/devnote-typst-template.git
  article: main.md
  output: my-devnote.pdf
```

MyST fetches `main` at every build. To pin a version, point `template` at a tag's zip instead, such as `.../archive/refs/tags/v0.1.0.zip`.

## Options

All are optional, and go in the same export entry as `template`.

| Option | Example | What it does |
| --- | --- | --- |
| `record` | `"Nucleus Protocol"` | Replaces "Nucleus DevNote" at the left of the page header. Use it for documents that are not DevNotes, such as protocols and bills of materials. |
| `number` | `"003"` | Prints "Nucleus DN 003" in the page header. `record` takes precedence. |
| `version` | `"archive e745af4"` | Prints the revision the PDF was built from in the page header. |
| `line_numbers` | `true` | Numbers every line, for marking up a draft. Off by default. Line numbers restart on each page and move when the layout changes, so cite the paragraph address instead. |

For example, a protocol for Nucleus Docs:

```yaml
- format: typst
  template: https://github.com/nucleus-eng/devnote-typst-template.git
  article: protocol.md
  output: my-protocol.pdf
  record: "Nucleus Protocol"
```

### Checkboxes

Checkboxes need no option. Write a step to tick off as a task list item, and leave other bullets as they are:

```markdown
- [ ] Add 1 mL of mineral oil to a glass vial.
- An ordinary bullet stays a dash.
```

This needs the `typst-fallbacks` plugin, because MyST drops the brackets on the way to Typst. It is part of the [plugin bundle](https://github.com/nucleus-eng/devnote-template/tree/main/plugins) in `devnote-template`. Without it, every item prints as a dash.

## Other plugins

The Typst exporter drops `{grid}` and everything in it. If a DevNote uses one, list the [`typst-grid` plugin](https://github.com/nucleus-eng/devnote-template/tree/main/plugins/typst-grid) under `plugins:`.

## Fonts

[B612](https://github.com/polarsys/b612) if installed, otherwise TeX Gyre Heros, Liberation Sans, Noto Sans or DejaVu Sans. Line numbers and the header use TeX Gyre Cursor, Liberation Mono, Noto Sans Mono or DejaVu Sans Mono. No fonts are bundled.
