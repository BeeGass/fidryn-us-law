# A machine's reading of the second samples of definitions

This directory holds a reading, by a machine and not by a person, of the two
samples in the directory above: 500 extracted definitions and 500 near
misses, drawn on 2026-11-22 from release point 119-142 as release 0.3.1 of
Fidryn imports it, with the seeds that the `README.md` above gives.

It is not the reading that the acceptance of the import asks for. That
reading is a person's, and it has not been made: the `verdict` field of
every line of the two samples is still empty. Nothing here may be cited as a
person's finding.

## What was read, and how

On 2026-11-22 each line of the two samples was compared with the text of its
provision as the modules of this repository hold it at release point
119-142, by the rules D1 to D16 of "Definitions" in `docs/law-modules.md` of
release 0.3.1. Four runs read 250 lines each. A run opened the module of a
line where the line alone could not settle it, for 164 of the 1,000 lines
(`opened_module`). Every line of the two files here carries
`"reader": "machine"`.

- `extracted.jsonl`: for each drawn definition, whether its terms, its kind,
  its reach, its condition and the source words of a borrowed meaning are
  what the rules give for the text (`right`, `wrong`, and `missing` for a
  condition or source words the rules give and the record lacks), or, for
  the reach, whether the text states it in another provision that the rules
  do not read (`stated-elsewhere`).
- `near-misses.jsonl`: for each drawn paragraph that holds a quoted term
  near a defining verb and from which no definition was extracted, whether
  it defines the term (`yes`, `no`, `unclear`), and why the rules left it
  out: a form that rule D16 lists as left out (`listed-exclusion`), a form
  outside every pattern that D16 does not list (`outside-patterns`), no
  definition at all (`not-a-definition`), or a paragraph that the rules as
  written should have read (`should-have-been-extracted`). The `note` of
  each line names the rule or the words that decide it.
- `summary.json`: the counts of both files.

## What it found

| Sample | Lines | Finding |
| --- | --- | --- |
| Extracted | 500 | terms right in 500; kind right in 500; reach right in 499 and stated elsewhere in 1; condition right in 500; source words right in 500 |
| Near misses | 500 | 481 define the term, 14 do not, 5 are unclear; 435 are forms that D16 lists, 51 are forms it does not list, and none should have been extracted by the rules as they are written |

Of the 1,600 near misses of the release, the second line puts about 1,540 at
definitions that the rules do not extract (481 of 500, applied to the
population). That is an estimate from one sample, read by a machine.

## What the reading says of the rules

Every record read is what the rules give for its text. The reading also
noted where the rules, read as written, say less than the text does. These
are notes for whoever writes the next version of the rules, and for the
person who reads these samples:

- Rule D16 names D11.2, D11.4 and D11.6 among the exclusions that see a
  reach. It does not name D11.7, which kept out 20 of the 500 near misses
  read.
- A second defining verb for the same term is not recorded: the record
  keeps the kind of the first. Twelve of the first 250 extracted lines have
  one, in the same sentence or in the next, and D16 does not list the form.
- In 7 extracted lines an exception that follows the reach stays in the
  reach words, and the region is not resolved; in 15 of the second 250 the
  reach names a provision by its number, and no region is resolved.
- Among the near misses, the forms outside every pattern that came up most
  were a reach followed by the term with no comma between them, a chapeau
  that states a reach and does not end as a reach chapeau ends, a chapeau
  with no reach of its own standing between the paragraph and a reach
  chapeau, a definition in a continuation, and a section held as one flat
  part with its reach line in a later paragraph.

The `note` of each line says which of these it is.
