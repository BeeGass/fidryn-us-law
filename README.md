# Fidryn U.S. law corpus

A versioned import of the United States Code into Fidryn law modules, with
source locks, coverage ledgers, release change sets, curated bindings, and
definition-review records.

The generated workspace on `main` is release point **119-149**, current
through Public Law 119-149 of **November 23, 2026**, imported with
**Fidryn 0.3.1**. The publisher's current and prior-release pages were checked
on December 2, 2026 in America/New_York.

[Current official downloads](https://uscode.house.gov/download.html) ·
[Official prior release points](https://uscode.house.gov/priorreleasepoints.html)

## Contents and coverage

| Path | Contents |
| --- | --- |
| `uscode/` | Generated workspace under the `/us/usc` prefix |
| `uscode/law.lock.json` | Source archive identity and hashes, XML member hashes, module hashes, and addresses |
| `uscode/coverage.json` | Import counts, classifications, and excluded source structures |
| `changes/` | Changes between successive imported release points |
| `encodings/` | Curated workspace with three pending bindings to imported provisions |
| `review/definitions/` | Original definition samples, machine readings, estimates, and their recorded review status |
| `review/releases/119-149.json` | Source identity and validation receipt for the current import |
| [Federal source snapshots](review/sources/README.md) | Verified regulation title files and slip-law archives awaiting module import |

The 119-149 ledger records the following counts from the publisher's
all-title archive, which contains 58 XML members.

| Imported material | Count |
| --- | ---: |
| Units | 61,172 |
| Containers | 9,623 |
| Provisions | 774,034 |
| Definitions | 39,414 |
| Enacted notes | 31,340 |
| Editorial notes | 139,133 |
| Footnotes | 9,732 |

The ledger also records 3,303 source tables of contents excluded under the
importer's rules, 328 footnotes and 64,157 links within those tables,
58 release notes, and 73,322 note-group headings. Its detailed counts retain
unresolved references and definitions, provision statuses, and units with
images. The import contract is documented with the matching toolchain.

[Fidryn 0.3.1 law-module documentation](https://github.com/BeeGass/fidryn/blob/v0.3.1/docs/law-modules.md)

## History

The main history contains 28 imported release points, from `119-73not60`
through `119-149`, including qualified release points such as `119-102not101`.
The release commits preserve the source locks and generated change-set
messages of each step. The curated work and review records follow their
original commits.

Three archival branches retain the earlier signed histories at their
original commit IDs.

| Branch | Preserved commit | Toolchain |
| --- | --- | --- |
| `archive/law-local-0.3.0/main` | `b46905c5e5d44f579d422993980892a386453f01` | 0.3.0 |
| `archive/law-local-0.3.0/first-import` | `218b87fb28eccc751436e5eb96d79c1cc1689d2c` | 0.3.0 |
| `archive/law-replay-f/main` | `05cdc39c3acf8f3052b0da35d0e867b05016b8f8` | 0.3.0 |

The migration preserved the union of all 110,102 Git objects and all
90 signed commits in the source repositories. The new 119-149 import is
recorded in signed commit `55484a79053a0101863f3d3ff5fe3702bca2a7ba`.

## Validation and review status

The current generated workspace passed the Fidryn 0.3.1 check with
**70,795 modules, zero errors, and zero warnings**. Its complete text reading
agreed line for line with the independent XML reader on **1,015,428 records**.
The independent source profile agreed with the coverage ledger on
**3,303 tables of contents**. The receipt records the source archive,
compiler commit, helper hashes, and observed validation results.

The matching law-repository gate passed both workspaces. The curated
workspace check reported zero errors and two `W750 StaleBinding` warnings
for `chapter_13_debt_limits` and `small_business_debtor`. Both require the
recorded source changes to be read during the binding review.

The three curated bindings are pending. Their original source release and
provision hashes remain recorded in `encodings/local/encodings/bindings.fr`.
The definition samples describe release 119-142 under the toolchain versions
stated in their original READMEs. Their human-verdict fields are empty and
human review remains pending. The existing machine readings and estimates
retain their original provenance and scope.

## Reproducing checks and imports

Use the toolchain version declared by the workspace being checked. For the
current `main`, build Fidryn 0.3.1 from compiler commit
`b0611910ad292a9ebf0f710a1803371eb37f4fdd` and use that checkout's
`tools/check-law-repository.sh` with an external cache.

```sh
FIDRYN_BINARY=/absolute/path/to/fidryn-0.3.1 \
  /absolute/path/to/fidryn-0.3.1/tools/check-law-repository.sh \
  --cache-dir /absolute/path/to/external-cache \
  /absolute/path/to/fidryn-us-law
```

The matching compiler's `tools/fetch_uscode.py` retrieves an official archive
and writes its retrieval record. Its `tools/replay_uscode.py` supplies the
import, check, independent text/profile comparison, and change-set steps.
The 119-149 catch-up reused those steps with 119-149 appended to the release
list and preserved the curated commits already following the earlier replay.
Use the matching compiler's locked Python dependencies for its independent
readers.

The House currently publishes discovery pages at `download.html` and
`priorreleasepoints.html`. The release archive keeps the established path
`download/releasepoints/us/pl/119/149/xml_uscAll@119-149.zip`. Check the
publisher's release listing when selecting each subsequent release point.
Keep source archives and validation caches in external directories. Commit
the generated modules, lock, ledger, and change set after the comparisons
succeed, then update the curated dependency's release and lock digest.

[Official 119-149 XML archive](https://uscode.house.gov/download/releasepoints/us/pl/119/149/xml_uscAll@119-149.zip)

## Rights and source notices

Original project-authored material is available under the MIT License.
Government-source text and any separately identified third-party material
retain their own rights status. The rights scope and source acknowledgment
are recorded in [LICENSING.md](LICENSING.md), [LICENSE](LICENSE), and
[NOTICE.md](NOTICE.md).
