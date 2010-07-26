# How this repository was made

**Source.** The ECCC judicial archive (https://archive.eccc.gov.kh). Its own pages call a public search API:
`POST /api/search` with `{"matterId": 49, "keyword": "*", "filters": {"record_type": [<kind>]}, "page": n,
"perPage": 200, ...}`, and each document's PDF is at `GET /api/documents/<id>/download?matterId=49`. The runner lists
every record of kind Judgment, Decision and Order (7,787 records from the judicial offices: OCIJ, PTC, TC, SC and the
Special Panel), keeps those classified Public, downloads each PDF, keeps its text layer and deletes the PDF. One
request in flight about a second apart, rising to five only while there are no errors; timeouts and 5xx answers
lower it and pause; a 403 would stop the run. No login, no OCR of our own.

**Grouping.** The versions of one document (English, Khmer, French) share its case file and document number; they
are filed together in one folder.

**Dates.** The document date the archive records, when it is between 2006 and the filing date; otherwise the
filing date the archive records. The chosen one is in `Decided:`, and `Decided-basis:` says which it is. Documents
with neither are held.

**Left out.** Filings of the parties, evidence, transcripts; documents whose title mentions sexual offences, rape,
forced marriage, children, minors or family; PDFs without a text layer (no OCR).

**Runner** (`scripts/cambodia-law/runner/` in Lexifina's workspace): `eccc_fetch.py` lists and reads the archive,
`eccc_build.py` appends commits with `git fast-import` and pushes fast-forward only, checking each push with
`git ls-remote`. The scripts were written by an AI model (Claude Code) under Lexifina's direction; no model wrote,
translated or corrected any text.
