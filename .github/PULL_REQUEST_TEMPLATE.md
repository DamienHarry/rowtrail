## What changes for users

Describe the problem and how to reproduce the change with invented data. Keep real inputs and private file paths out of this public review.

## Checks

List what you ran and any checks you could not run.

- Run `node build.cjs --check` and `node --test core.test.cjs cli.test.cjs case.test.cjs workbook.test.cjs`.
- For matching changes, test empty and duplicate keys plus comparison and replay parity.
- For an XLSX change, compare a synthetic workbook with the same data as a CSV and inspect the stored-value warnings.
- For UI changes, check keyboard use, both languages and a narrow viewport.
