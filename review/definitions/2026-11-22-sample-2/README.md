# The second samples of definitions

The two samples in this directory were drawn on 2026-11-22 from release
point 119-142 of this repository's `uscode/`, the import made with release
0.3.1 of Fidryn, which extracts definitions by the second version of the
rules (D1 to D16 of "Definitions" in `docs/law-modules.md` of that release).
They were drawn with `tools/draw_definition_samples.py` of release 0.3.1,
from the text records that `fidryn text uscode --json` printed for the same
import.

- `extracted.jsonl`: 500 definitions, drawn with the seed 20261126 from all
  39,414 definitions of the import.
- `near-misses.jsonl`: 500 paragraphs, drawn with the seed 20261127 from
  the 1,600 near misses the tool finds: paragraphs that hold a term in
  curly quotation marks followed closely by a defining verb, and from which
  no definition was extracted.

The tool draws both files with one seed. It was run once with each seed,
and each file here is the one drawn with the seed it is for; the other file
of each run was not kept.

No one has read these samples yet. The `verdict` field of every line is
empty.
