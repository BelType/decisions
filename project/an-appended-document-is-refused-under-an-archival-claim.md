# An appended document is refused under an archival claim

**Status: Decided 2026-12-16, Executed 2026-12-16.** Built on the `001-appended-document` branches of forme (`7802816`) and Caster (`d59dcb3`, proposition S112 of its `DESIGN.md`), merged into both mains on 2026-12-17 (forme `b39f229`, Caster `f6dfab4`) and not released (corrected 2026-12-17: this line had said not yet merged). The members that do not exist yet (`a-4f`, `a-3b`, `a-3u`, `a-3a`) refuse when they are built. Egildo's ruling of 2026-12-16, on [caster#23](https://codeberg.org/BelType/caster/issues/23): laid before him as one of the refusals of [an appended document is grafted by the writer from the list](an-appended-document-is-grafted-by-the-writer-from-the-list.md), he answered "Ok for archival claims". Nothing was built when it was ruled.

## Context

The forms an appended document carries are live: fields a reader fills, and often the scripts that guard them (the F24 the use case came from carries 208 JavaScript keystroke actions). The archival standards forbid JavaScript, and Caster already refuses a facsimile under `a-4`, since a page of a file it has not read against the PDF/A rules is a claim it never checked (*an archival claim is kept or refused*).

## Decision

1. **Under every archival member of `standard`** (`a-4`, `a-4f`, `a-2b`, `a-2u`, `a-2a`, `a-3b`, `a-3u`, `a-3a`) **a document with an appended document is refused by name**, and the refusal names the element.
2. **The claim is not moved or lowered** to make room for it, as [an attachment is carried or the print is refused](an-attachment-is-carried-or-the-print-is-refused.md) does not move a claim.

Refused: grafting the source and dropping what PDF/A forbids, its scripts first. A form whose keystroke filters are gone is not the form the author appended, and Caster would be deciding which parts of it mattered.

## Consequences

- An author who needs an archival file with a form in it has no road today. Lifting the refusal takes a reader of the source against the PDF/A rules, the same round that would lift the facsimile's, and it is not planned.
- PDF/A-3 associated files, the issue's parked alternative, would carry the form as an attachment rather than as pages; that is on the second round's list in [an appended document is grafted by the writer from the list](an-appended-document-is-grafted-by-the-writer-from-the-list.md). The second round (2026-12-17, "All as proposed") kept it parked until an archival document with a form in it is asked for.
