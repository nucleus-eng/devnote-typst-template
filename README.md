# Nucleus Developer Notes

A Typst template for Nucleus Developer Notes (DevNotes), for use with MyST Markdown (`myst build --typst`).

![](thumbnail.png)

## Design

- **The author's text is set verbatim.** The template adds no fields and no wording of its own, apart from labels on front matter that the DevNote already declares.
- **Apparatus on the left, text on the right.** Front matter, contents, figure and table captions, and the address of every outbound link sit in a left column, beside the text they belong to.
- **Everything is addressable.** Each body paragraph carries a section address (`2.1`, or `2.1.3` under a level-two heading) and every line of body text is numbered continuously through the note, so a claim can be cited as "paragraph 4.2, line 47".
- **Prints in black and one dark green.** No background colours. The accent colour (`accent` in `layout.typ`) stays dark in greyscale.
- **The abstract is optional.** Without one, the contents take its place beside the front matter.
- Open-access, license, CERN-OHL-P attestation, correspondence and source-code notes are shown in the left column on the first page when the DevNote declares them, as before.

## Options

Set these in the `exports` block of the DevNote's frontmatter:

```yaml
exports:
  - format: typst
    template: path/to/devnote-typst-template
    number: "003"            # printed in the page header: NUCLEUS DN 003
    version: "archive e745af4" # revision this PDF was built from, printed beside it
```

## Fonts

The template asks for [B612](https://github.com/polarsys/b612) (SIL Open Font License) and falls back to TeX Gyre Heros, Liberation Sans, Helvetica or Arial. Install B612 for the intended look; fonts are not bundled. Line numbers and the header use a monospaced face (TeX Gyre Cursor, then Liberation Mono or Courier).

## Tables

MyST tables are set with Typst's own `table`, so the template no longer needs the `tablex` package.
