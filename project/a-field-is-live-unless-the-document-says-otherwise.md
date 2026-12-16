# A field is live unless the document says otherwise

**Status: Decided 2026-12-16.** Egildo's ruling of 2026-12-16, on [caster#23](https://codeberg.org/BelType/caster/issues/23). Laid before him with three modes for a filled form, he answered "per field, live by default". The spelling and what flattening writes (points 2 to 4) were laid before him in the same exchange, none was objected to, and he asked for them written up. Nothing is built.

## Context

A filled form can stay *live*, every field editable; its fields can be *read-only*, kept and locked (`Ff` bit 1); or it can be *flattened*, each appearance merged into the page's content and the field removed. A public-administration document needs more than one of these in one form: a citizen completes the fields left empty, while a value the office computed, a total or a balance, should not be changed. `effeventiquattrer` already makes the F24's computed fields read-only and leaves the rest editable.

Flattening has an accessibility answer of its own. A flattened field loses the `Form` element that held its widget, and PDF/UA's canonical description of a field that is no longer interactive is the `PrintField` attribute owner: `/Role`, `/Checked`, `/Desc`.

XFDF has no word for a field's flags; the binary FDF does (`/SetFf`, `/ClrFf`), and BelType does not read it ([the values of a form come as XFDF](the-values-of-a-form-come-as-xfdf.md)).

## Decision

1. **Every field of an appended form is live** unless the document says otherwise.
2. **A field's mode is said on its `<param>`**, `data-field="read-only"` or `data-field="flatten"`. A `<param>` with no `value` sets the mode alone and keeps the value the XFDF gave.
3. **Read-only sets the field's `Ff` bit 1** and changes nothing else.
4. **A flattened field** has its appearance drawn into the page's content as marked content under its `Form` element, the widget and the field removed, and the element carrying `PrintField` attributes: its role, its state for a checkbox, and its `/TU` as the description.

Refused: one mode for the whole form, which cannot say the F24's case. Refused too: flattening by default, which takes from the citizen the fields they were meant to complete.

## Consequences

- The filler of [a form is filled before the list](a-form-is-filled-before-the-list.md) sets the modes when it fills, so the preview shows a locked or flattened field as the print does.
- **Not checked**: that veraPDF `ua2` accepts a flattened field described by `PrintField` attributes under a `Form` element with no widget; that a source's form-wide JavaScript does not break when a field it names is flattened away.
