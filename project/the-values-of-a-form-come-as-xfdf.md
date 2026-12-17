# The values of a form come as XFDF

**Status: Decided 2026-12-16.** Egildo's ruling of 2026-12-16, on [caster#23](https://codeberg.org/BelType/caster/issues/23). Asked whether a forms concept was missing, he found the XFDF part "very relevant"; laid before him with two markups, he answered "PDF as data, data-values for the XFDF". Nothing is built.

## Context

[A form is filled before the list](a-form-is-filled-before-the-list.md) needs a set of values: a fully qualified field name and its value, as many as the form has fields. That model is not new. The PDF canon for it is the Forms Data Format, FDF (ISO 32000-2, 12.7.8), and its XML spelling XFDF (ISO 19444-1), which Acrobat exports and imports and back-office systems write.

An XFDF file nests `<field name>` elements to build full names, holds each value in `<value>` (repeated for a choice of several), and may carry `<value-richtext>`, `<annots>` for comments, `<f href>` naming the target PDF, and `<ids original modified>`, the target's own `/ID`. The `href` is often a path on the machine that wrote the file. The `/ID` is the form's version: a value set made for one revision of a form can say so.

HTML's own way to hand values to an embedded object is `<param name value>` inside the `<object>`, and BelType's variables already fill attribute values.

## Decision

1. **The PDF is the object's `data`, and `data-values` names an XFDF file** of the document's folder, fetched as a face or a picture is:

   ```html
   <object type="application/pdf" data="f24.pdf" data-print="append" data-values="pagamento.xfdf">
     <param name="firma_data" value="{{data}}">
     <img alt="Modello F24, compilato">
   </object>
   ```

2. **`<param>` composes over the XFDF.** The XFDF supplies the values and a `<param>` with a `value` overrides one, as a later rule wins in CSS; the report names every override. A document with no `data-values` fills from its `<param>` alone.
3. **The `<ids>` decide which form a value set is for.** Where the XFDF carries them and they do not match the form's `/ID`, the print is refused by name. Where it carries none, nothing is checked. `<f href>` is not read.
4. **The browser's own `DOMParser` reads it.** No dependency is added.
5. **Refused by name**: an XFDF that is not well-formed XML; a field name the form does not have, which Acrobat ignores on import; `<annots>`, which are not field values and would otherwise be dropped unsaid; `<value-richtext>`.

Refused: `<object type="application/vnd.adobe.xfdf" data="….xfdf">`, the XFDF as the object and its `<f href>` naming the PDF. It is the more elegant spelling, and it trusts an `href` that is often a path on another machine, and it moves the preview off the facsimile's path, which is keyed on `application/pdf`.

## Consequences

- `effeventiquattrer`'s `toFields()` already produces names and values; it writes them as XFDF, and the F24's logic stays its own.
- The mode of each field, which XFDF has no word for, is [a field is live unless the document says otherwise](a-field-is-live-unless-the-document-says-otherwise.md).
- **To re-assess in a second round**, which Egildo asked for soon: binary FDF, which has PDF syntax and needs its own reader, and which nobody has asked for; rich text in `<value-richtext>`; the return trip, a citizen filling the live fields and the office reading them back as XFDF, which is the viewer's export and not Caster's.
- **Second round, 2026-12-17** (Egildo's "All as proposed"): binary FDF and `<value-richtext>` stay refused, each reopened only with a real document that needs it; the return trip is closed, since reading filled fields back out is the viewer's export and not Caster's.
- **Not checked**: which producers write `<ids>`, and whether a host's XFDF names fields by nesting or by dotted names in one `name` (both build the same full name, and both are read).
