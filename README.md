# Nucleus Developer Notes

A Typst template for Nucleus Developer Notes (DevNotes), for use with MyST Markdown (`myst build --typst`).

![](thumbnail.png)

## Design

- **The author's text is set verbatim.** The template adds no fields or wording of its own, except a one-line notice where a video cannot be printed.
- **Apparatus on the left, text on the right.** Front matter, contents, captions and link addresses sit in a left column beside the text they belong to.
- **Everything is addressable.** Paragraphs and list items carry a section address (`2.1`, `2.1.3`) and every line is numbered, so a claim can be cited as "paragraph 4.2, line 47".
- **Prints in black and one dark green.** No background colours.
- **The abstract is optional.** Without one, the contents take its place.
- **The licence is one line on page 1**, linked to [docs.nucleus.engineering/license](https://docs.nucleus.engineering/license). The longer licence and source-code statements close the note, worded as the DevNote declares them.

## Use it

In `project.exports` of a DevNote's `curvenote.yml`:

```yaml
- format: typst
  template: https://github.com/nucleus-eng/devnote-typst-template.git
  article: main.md
  output: my-devnote.pdf
  number: "yh-20260612-01"   # optional, printed in the header
  version: "archive e745af4" # optional, the revision the PDF was built from
  record: "Nucleus Protocol" # optional, replaces "Nucleus DevNote" in the header
  checklist: true            # optional, an empty checkbox for every list marker
```

MyST fetches `main` at every build. To pin a version, point `template` at a tag's zip instead, such as `.../archive/refs/tags/v0.1.0.zip`.

The Typst exporter drops `{grid}` and everything in it. If a DevNote uses one, list the [`typst-grid` plugin](https://github.com/nucleus-eng/devnote-template/tree/main/plugins/typst-grid) under `plugins:`.

## Fonts

[B612](https://github.com/polarsys/b612) if installed, otherwise TeX Gyre Heros, Liberation Sans, Noto Sans or DejaVu Sans. Line numbers and the header use TeX Gyre Cursor, Liberation Mono, Noto Sans Mono or DejaVu Sans Mono. No fonts are bundled.
