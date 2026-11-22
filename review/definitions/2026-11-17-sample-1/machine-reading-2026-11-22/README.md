# A machine's reading of the first samples of definitions

This directory holds a reading, by a machine and not by a person, of the two
samples in the directory above: 500 extracted definitions and 500 near
misses, drawn on 2026-11-17 from release 119-142 with the seed in
`../../estimate.json`.

It is not the reading that the acceptance of the import asks for. That
reading is a person's, and it has not been made: `../../estimate.json` still
says `drawn, not read`, and the `verdict` field of every line of the two
samples is still empty. Nothing here may be cited as a person's finding.

## What was read, and how

On 2026-11-22 each line of the two samples was compared with the text of its
provision as the modules of this repository hold it at release 119-142.
Four runs read 250 lines each. Every line of the two files here carries
`"reader": "machine"`.

- `extracted.jsonl`: for each drawn definition, whether its terms, its kind
  and its reach are those of the text (`right`), or, for the reach, whether
  the text states it in another provision that the rules do not read
  (`stated-elsewhere`).
- `near-misses.jsonl`: for each drawn paragraph that holds a quoted term
  near a defining verb and from which no definition was extracted, whether
  it defines the term (`yes`, `no`, `unclear`), and why the rules left it
  out: a form outside every pattern (`outside-patterns`), a form the rules
  name as left out (`listed-exclusion`), or no definition at all
  (`not-a-definition`).
- `summary.json`: the counts of both files.

## What it found

| Sample | Lines | Finding |
| --- | --- | --- |
| Extracted | 500 | terms right in 500; kind right in 500; reach right in 496 and stated elsewhere in 4 |
| Near misses | 500 | 491 define the term, 7 do not, 2 are unclear; none should have been extracted by the rules as they are written |

Of the 5,940 near misses of the release, the second line puts about 5,830
at definitions that the rules do not extract (491 of 500, applied to the
population). That is an estimate from one sample, read by a machine.
