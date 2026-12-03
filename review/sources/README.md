# Federal source snapshots

These records identify the input bytes for the regulations and slip-law importers. The released U.S. Code module counts are in the separate `uscode/coverage.json` ledger. Neither source snapshot listed here contributes to those counts.

| Source | Snapshot | Input verified |
| --- | --- | --- |
| Electronic Code of Federal Regulations | 2026-11-22 UTC | 49 XML title files, 824,235,426 bytes |
| Public and Private Laws | Through Public Law 119-142, retrieved 2026-11-22 UTC | Ten ZIP archives, 47,804,916 bytes, containing 2,189 public laws and six private laws from the 113th through 119th Congresses |

## Regulations

Each title's size and SHA-256 matched its recorded successful retrieval. The files assembled into the release were read back and compared to the original title files by SHA-256 and BLAKE3. The record orders files by numeric title. The bulk XML is the electronic edition supplied by the publisher. The annual CFR is a separately published edition. [Title file receipts](ecfr/2026-11-22/retrieval.json) · [Publisher’s bulk directory](https://www.govinfo.gov/bulkdata/ECFR)

## Slip laws

Each archive's length and SHA-256 matched the original retrieval receipt. Opening every ZIP member verified its CRC. Its decompressed length and SHA-256 were then compared to the separate member census for that snapshot. A member name occurs only once per archive and identifies the Congress, kind of law and number. Each line of the member index gives the archive, member name, number of decompressed bytes and SHA-256. The release identifier uses the highest public-law number in these files. [Archive receipts](slip-laws/119-142/retrieval.json) · [XML member index](slip-laws/119-142/members.jsonl) · [Publisher’s bulk directory](https://www.govinfo.gov/bulkdata/PLAW)

The URLs in the receipts serve changing publisher files. Compare downloaded bytes against the recorded size and digests before using them to reproduce either snapshot.
