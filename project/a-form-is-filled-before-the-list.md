# A form is filled before the list

**Status: Decided 2026-12-16.** Egildo's ruling of 2026-12-16, on [caster#23](https://codeberg.org/BelType/caster/issues/23). Asked whether the host or Caster fills an appended form, he said "we have to assess the caster filling, it is key for the use case the issue generated from"; the assessment below was laid before him and he answered "i like the split". Nothing is built.

## Context

The issue asks for forms "prefilled from the document's variables". Its spike used a file already filled, by `effeventiquattrer`'s `fill.ts`, which does two jobs. The first is the F24's own logic: it validates a JSON payload, splits euros from cents, and computes totals and balances. The second, in `fieldap.ts` (139 lines), sets each field's `/V` and draws its appearance: single-line text left or right aligned, comb cells, checkboxes, with the baseline rule it measured against Acrobat so that a field looks the same before and after a reader edits it.

The first job only the F24 knows. The second is generic, and what the F24 asks of it is small: of its 279 widgets, 253 are single-line text (187 of them comb fields) and 17 are checkboxes; it has no multi-line text, no choice field, no radio group and no field with more than one widget.

The established open reference for drawing a field's appearance is PDFBox's appearance generator; the rules are ISO 32000-2, 12.7.4.3, *variable text*.

## Decision

1. **The form's own logic stays outside BelType.** What a form computes from what (the F24's totals and balances) belongs to the form, in `effeventiquattrer` or the host's plugin, which hands BelType values.
2. **BelType draws the values**: one generic filler, a function from a PDF's bytes and a set of values to filled bytes. It sets each field's `/V` and draws every one of its widgets, with the font, size and colour of `/DA` as inherited down the field tree, the widths of the font's `/Widths`, `/Q`, comb cells from `/MaxLen`, the widget's `/MK` and `/BS`, and the checkbox's own on-state name.
3. **One filler, two readers.** Cicero's preview presents the filled bytes, and Caster grafts the same bytes, so the preview and the print cannot disagree.
4. **It runs before the list**, in the tab, through pdf-lib, which Caster already depends on. The filled file is the blob the list carries, so the writer grafts and never fills, and [an appended document is grafted by the writer from the list](an-appended-document-is-grafted-by-the-writer-from-the-list.md) is unaffected by which writer it is.
5. **The values are named as FDF names them**, by fully qualified field name (`a.b.c`), and a checkbox's or radio button's value is the name of one of its appearance states, a choice field's its export value. Where they come from is [the values of a form come as XFDF](the-values-of-a-form-come-as-xfdf.md).
6. **Refused by name, each naming the field**: a name the form does not have; a value longer than the field's `/MaxLen` or its comb cells; a character the font's encoding cannot write, or that its embedded subset lacks (checked against the font program with HarfBuzz); a checkbox value that is not one of its states; a field whose `/DA` names a composite (Type0) font; a password, rich-text or file-select field; a list box. **Warned by name**: a field with a format action, since Caster runs no script and draws the value as given where a viewer would show it formatted (Acrobat's `AFNumber_Format` shows `1234.5` as `1.234,50`), so the domain logic supplies values already formatted; a required field left empty.
7. **Caster runs no form script.** A value the form would compute in a calculation script is supplied with the others, as `effeventiquattrer` supplies its totals; a value a keystroke or validate script would have rejected is written as given.

Refused: the host filling the file outside BelType and handing Caster the result, which keeps the printer simpler and leaves every host to draw appearances again. Refused too: a viewer's own filling (pdf.js's form storage) for the preview, since the preview would then draw a field one way and the print another.

## Consequences

- `effeventiquattrer` keeps its payload logic and hands values instead of a PDF; its `fieldap.ts` is the first reference the generic filler is checked against, on the F24, with 0 pixels of difference as its own test asks.
- **Proposed, not ruled**: the filler's home. Cicero and Caster both read it, so it belongs in a package both depend on, `@beltype/common` or one of its own.
- **To re-assess in a second round**, which Egildo asked for soon: format, validate and calculation scripts, which Caster does not run; multi-line text and its line breaking; choice fields and list boxes; radio groups; rich-text, password and file-select fields; composite fonts in `/DA`; a source whose value font is a subset too small for what the author fills in.
- **Second round, 2026-12-17** (Egildo's "All as proposed"):
  - **the filler is a package of its own**: `@beltype/common` depends on nothing, and the filler needs pdf-lib and HarfBuzz, which every reader of `common` would otherwise carry;
  - **built first for the F24's own cases**, single-line text, comb fields and checkboxes; multi-line text, radio groups, choice fields and list boxes join when a second form needs them, and are refused by name until then;
  - **kept as ruled**: Caster runs no format, validate or calculation script (point 7); rich-text, password and file-select fields and composite fonts in `/DA` stay refused, and a character the value font's subset lacks stays refused (point 6), each reopened only with a real document that needs it.
- **Not checked**: that pdf-lib can draw every case PDFBox's generator draws; that the baseline rule `effeventiquattrer` measured in Acrobat holds for a font other than Courier New Bold.
