# Nucleus Developer Notes

A Typst template for Nucleus Developer Notes (DevNotes), for use with MyST Markdown (`myst build --typst`).

![](thumbnail.png)

## Design

- **The author's text is set verbatim.** The template adds no fields and no wording of its own, apart from labels on front matter that the DevNote already declares.
- **Apparatus on the left, text on the right.** Front matter, contents, figure and table captions, and the address of every outbound link sit in a left column, beside the text they belong to.
- **Everything is addressable.** Each body paragraph carries a section address (`2.1`, or `2.1.3` under a level-two heading) and every line of body text is numbered continuously through the note, so a claim can be cited as "paragraph 4.2, line 47".
- **Prints in black and one dark green.** No background colours. The accent colour (`accent` in `layout.typ`) stays dark in greyscale.
- **The abstract is optional.** Without one, the contents take its place beside the front matter.
- **The licence is stated on page 1** in one line, linked to [docs.nucleus.engineering/license](https://docs.nucleus.engineering/license). The longer open-access, CERN-OHL-P attestation and source-code statements, with their wording unchanged, close the note so a short abstract does not leave page 1 half empty. Each appears only when the DevNote declares it. Correspondence stays beside the abstract.

## Use it

In a DevNote's `curvenote.yml` (or `myst.yml`), under `project.exports`:

```yaml
exports:
  - format: typst
    template: https://github.com/nucleus-eng/devnote-typst-template.git
    article: main.md
    output: my-devnote.pdf
    number: "yh-20260612-01"   # printed in the page header: NUCLEUS DN YH-20260612-01
    version: "archive e745af4" # optional: the revision this PDF was built from, printed beside the page number
```

Both options are optional. Without `number` the header reads NUCLEUS DEVNOTE.

MyST downloads the `main` branch of this repository whenever it builds, so a template change reaches every DevNote the next time it is built. A PDF that has already been built does not change. To pin a version, tag a release and use its zip instead of the `.git` URL, for example `https://github.com/nucleus-eng/devnote-typst-template/archive/refs/tags/v0.1.0.zip`. A `.git` URL can only read a branch.

New DevNotes made from [devnote-template](https://github.com/nucleus-eng/devnote-template) already point here in `base.yml`.

## Figures in a `{grid}`

The MyST Typst exporter cannot convert a `{grid}`, so a grid and every figure inside it vanish from the PDF, and the build fails if the text refers to them. The `typst-grid` plugin in [devnote-template](https://github.com/nucleus-eng/devnote-template/tree/main/plugins/typst-grid) replaces each grid with the content of its cards. List it under `plugins:` in the DevNote's config.

## Fonts

The template asks for [B612](https://github.com/polarsys/b612) (SIL Open Font License) and falls back, in order, to TeX Gyre Heros, Liberation Sans, Noto Sans, DejaVu Sans, Helvetica or Arial. Line numbers and the header use a monospaced face: TeX Gyre Cursor, then Liberation Mono, Noto Sans Mono, DejaVu Sans Mono (which Typst bundles), Courier New or Courier. Fonts are not bundled in this repository.

The first Curvenote CI build found none of B612, TeX Gyre or Liberation and came out in Typst's default serif. Noto Sans is on the fallback list because the Curvenote workflow installs Debian's `fonts-noto` by default, but a build with that fallback has not been checked yet. To get B612 itself in CI, the archive's workflows would need to install it through the reusable workflow's `fonts` input.

## Tables

MyST tables are set with Typst's own `table`, so the template no longer needs the `tablex` package.
