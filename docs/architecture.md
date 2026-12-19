Living document — update these diagrams when adding features.

# euclid-proofs — Architecture

Published archive of the Euclid book-proofs campaign and its trig-extension
evaluations: proof files (Books 0–20), claim ledgers, cumulative trig-proof
claim tables, a vectorized Euclid's Elements reference, WolframAlpha
numeric-check transcripts, independent verification scripts, and generated
HTML pages.

## 1. Context diagram (level 0)

```mermaid
flowchart
    E1["Kit"]
    E2["WolframAlpha"]
    E3["Ollama nomic-embed-text"]
    E4["R Theory proof work"]
    E5["GitHub readers"]
    E6["Local working tree"]
    E7["Local Python / sympy"]
    E8["Wolfram Language script (verify_P21.wl)"]
    subgraph BOUNDARY["Euclid proofs archive — system boundary"]
        SYS("Euclid proofs archive")
    end
    E1 -->|"proof drafts and ledgers"| SYS
    E1 -->|"numeric check notes"| SYS
    E6 -->|"synced working tree"| SYS
    E2 -->|"numeric check results"| SYS
    E3 -->|"nomic-embed-text embeddings (ingest)"| SYS
    SYS -->|"lookup query (search_elements.py)"| E3
    E3 -->|"query-time nomic-embed-text embedding"| SYS
    SYS -->|"P21 claim for verification"| E7
    E7 -->|"exact symbolic check results (verify_P21.py)"| SYS
    SYS -->|"P21 claim for verification"| E8
    E8 -->|"exact symbolic check results (verify_P21.wl)"| SYS
    SYS -->|"lookup answers"| E4
    SYS -->|"published files and pages"| E5
```

## 2. Level-1 data flow diagram

```mermaid
flowchart
    E1["Kit"]
    E2["WolframAlpha"]
    E3["Ollama nomic-embed-text"]
    E4["R Theory proof work"]
    E5["GitHub readers"]
    E6["Local working tree"]
    E7["Local Python / sympy"]
    E8["Wolfram Language script (verify_P21.wl)"]
    P1("1.0 Author proof files")
    P2("2.0 Maintain ledgers and claim evaluations")
    P3("3.0 Record numeric checks")
    P4("4.0 Run verification scripts")
    P5("5.0 Parse and embed Elements text")
    P6("6.0 Generate web pages")
    P7("7.0 Publish working tree to GitHub")
    P8("8.0 Look up Elements (search_elements.py)")
    D1[("D1 Proof files")]
    D2[("D2 Claim ledgers")]
    D3[("D3 Trig claim evaluations")]
    D4[("D4 Elements source text")]
    D5[("D5 Vector index")]
    D6[("D6 Check notes")]
    D7[("D7 Web pages")]
    D8[("D8 Guide notes")]
    E1 -->|"proof drafts"| P1
    D8 -->|"reading notes"| P1
    P1 -->|"bookN proof md"| D1
    D1 -->|"claim listings"| P2
    P2 -->|"ledger rows"| D2
    P2 -->|"claim evaluations"| D3
    E1 -->|"numeric queries"| E2
    E2 -->|"check transcripts"| P3
    P3 -->|"session notes"| D6
    D1 -->|"book13 claim P21"| P4
    P4 -->|"exact symbolic checks (verify_P21.py)"| E7
    E7 -->|"verification result"| P4
    P4 -->|"exact symbolic checks (verify_P21.wl)"| E8
    E8 -->|"verification result"| P4
    P4 -->|"verification result"| E1
    D4 -->|"per-book English text"| P5
    E3 -->|"nomic-embed-text embeddings (ingest, embed_elements.py)"| P5
    P5 -->|"chunks plus sqlite db"| D5
    E4 -->|"lookup query"| P8
    P8 -->|"query text for embedding (search_elements.py)"| E3
    E3 -->|"query-time nomic-embed-text embedding"| P8
    D5 -->|"ranked chunks"| P8
    P8 -->|"lookup answers"| E4
    D2 -->|"ledger rows"| P6
    D3 -->|"claim tables"| P6
    P6 -->|"html pages"| D7
    D7 -->|"html pages"| E5
    E6 -->|"git file tree"| P7
    P7 -->|"synced proof files"| D1
    P7 -->|"synced ledgers"| D2
    P7 -->|"synced claim files"| D3
    P7 -->|"synced pages"| D7
```

## 3. Entity–relationship diagram

```mermaid
erDiagram
    PROOF_FILE ||--|| LEDGER : tallied_in
    PROOF_FILE {
        string path PK
        int book
    }
    LEDGER {
        int book PK
        int proved
        int checked
        int asserted
        int incomplete
    }
    PROOF_FILE ||--|{ TRIG_CLAIM : evaluated_in
    TRIG_CLAIM {
        string claim PK
        int book FK
        string restatement
        string verdict
        string scope
        string folded_in
        string notes
    }
    TEXT_FILE ||--|{ CHUNK : parsed_into
    TEXT_FILE {
        string path PK
        int book
    }
    CHUNK {
        int id PK
        int book
        string kind
        int number
        string label
        string statement
        string text
        blob embedding
    }
    CHUNK ||--|| CHUNKS_FTS : indexed_as
    CHUNKS_FTS {
        int rowid PK
        string label
        string statement
        string text
    }
    SESSION_NOTE ||--|{ SESSION_CHECK : has
    SESSION_NOTE {
        string filename PK
        string date
        string topic
    }
    TRIG_CLAIM ||--|{ SESSION_CHECK : checked_by
    SESSION_CHECK {
        string filename PK, FK
        string claim PK, FK
    }
```

`SESSION_NOTE` relates many-to-many to `TRIG_CLAIM` through the junction
`SESSION_CHECK`: one transcript checks several claims; one claim may be
checked across several transcripts. `CHUNKS_FTS` is the FTS5 index on the
`CHUNK` text columns (one index row per chunk). Generated HTML pages
(`docs/`) are not modeled as entities — they are rebuilt views of
`D2`/`D3` content.

## Grounding notes

- OBSERVED: verified 2026-12-08 against `main` at HEAD
  `fbebc5179913d422be5d4bd637228241e6509397` ("docs: correct related
  repository links (#1)", 2026-11-05T05:52:09Z), via the GitHub MCP read
  route. `docs/architecture.md` is still absent (404 on contents) — the
  Dec 8 gap sweep's G2 stands.
- OBSERVED: repo tree at HEAD — 145 entries counting nested `docs/`
  pages: `books/` 23, `docs/` 11, `drive_upload/` 1, `guide/` 6,
  `ledger/` 13, `text/` 14, `trig_proof/` 30, `vectors/` 6,
  `wa_sessions/` 36, plus root `LICENSE`, `README.md`,
  `push_to_github.py`, `verify_P21.py`, `verify_P21.wl`. (The Sep 29
  draft's "153 entries" is not reproducible from today's tree under a
  full recursive count; the tree is otherwise nearly unchanged since
  Sep 29 — the only top-level differences are +`README.md`, +`LICENSE`,
  −`docs/architecture.md`.)
- OBSERVED: commits since 2026-09-29 (6, newest first): `fbebc517`
  2026-11-05 "docs: correct related repository links (#1)"; `89f05625`
  2026-10-13 "Add Unlicense (public domain)"; `d8d2211a` 2026-09-30
  "README: describe proof corpus, status discipline, current audit
  status"; `a2159273` 2026-09-29 "Re-audit: all seven counted PROVED
  rows confirmed (137/137); fix book5/book19 annotations (4 conditional
  not 7; 3 split rows not 2)"; `bb81c20b` 2026-09-29 "Fix MASTER_LEDGER
  arithmetic: 22 files (not 21); 493 PROVED / 32 INCOMPLETE per
  table+header; repair-note bases reconciled with dated correction
  note"; `736bc08d` 2026-09-29 "docs: improve architecture diagrams —
  grounded context, DFD, and ERD".
- OBSERVED (a40652f0 resolution): the commit the Sep 29 draft cited
  DOES exist on `main` — `a40652f0031a14a134d21e4c6703e3d8b2740be2`,
  2026-09-28T21:23:20Z, full message "docs: add SAD architecture doc
  (context diagram, level-1 DFD, ERD)". It ADDED `docs/architecture.md`
  (3,927 bytes, the first SAD version). The improved version — this
  file — was pushed as `736bc08d` (2026-09-29T00:04:43Z); the Sep 29
  draft was byte-identical to the pushed file (diffed 2026-12-08),
  and this file is that draft with the Dec 8 refresh applied. The doc then
  vanished in the very next commit, `bb81c20b` (2026-09-29T00:30:42Z):
  present at `736bc08d`, absent at `bb81c20b`, with no other commit
  between. Cause, OBSERVED from `push_to_github.py` as committed: the
  script rebuilds the entire repo tree from `git ls-files` in
  `~/workspace/euclid_work` and commits it as the new `main` tree, so
  any file on GitHub but not in the local working tree is dropped by the
  next push — and the local clone's history contains no
  `docs/architecture.md` at all (the doc was created directly on GitHub
  and never pulled into `euclid_work`). The Sep 29 draft's "only commit
  since 2026-09-28 is a40652f0" was true when written (the draft predates
  its own push as `736bc08d`); the contradiction was the disappearance,
  now resolved. Push warning: this doc must exist in `euclid_work`
  before any future `push_to_github.py` run, or the push will delete it
  again. The pre-Sep-29 research tail the old draft cited is confirmed
  live: `2136a57b` live ledger dashboard (`docs/ledger/`), `418f7afd`
  book21/22 pages, `1ffdc654` WA session log 2026-09-26 17:40,
  `91092f74` final exam adjudicating 188 ASSERTED items, `6efb2772`
  prove-what-we-can pass (P33/P34/P40/P44/C28/7.1.T2 → PROVED).
- OBSERVED: root `README.md` now EXISTS (added `d8d2211a`, 2026-09-30;
  1,923 bytes) — the Sep 29 "No root README.md (404)" is stale. Its
  contents table claims "`docs/` | Architecture diagrams
  (context, DFD, ERD)" — true since this doc landed on
  `kitcosby/euclid-proofs` (`7bc09a92`, 2026-12-08). Its status line
  says "493 PROVED / 32 CHECKED (per the 2026-09-29 MASTER_LEDGER
  correction)" — the 32 is the INCOMPLETE count; the ledger says
  CHECKED 79. That defect is still live on GitHub; it is FIXED in the
  local `euclid_work/README.md` copy (restored verbatim from the live
  repo 2026-12-08, blob `6f3a8841`, then the one status line
  corrected), which now sits in the local tree alongside a verbatim
  local `LICENSE` (blob `fdddb29a`) so a future tree-rebuild push
  carries both instead of deleting them. Its Related links now point at
  `kitcosby/r-theory-rewrite` and `kitcosby/R-Theory` (corrected by
  `fbebc517`). `LICENSE` (Unlicense) added `89f05625`, 2026-10-13.
- OBSERVED: `books/` still holds 22 proof files —
  `seed_double_angle.md` plus `book0_proof.md` through
  `book20_proof.md` — plus `MASTER_LEDGER.md` (23 entries).
  `books/MASTER_LEDGER.md` (compiled 2026-09-22, repaired same day)
  still states campaign totals 493 PROVED / 79 CHECKED / 209 ASSERTED /
  32 INCOMPLETE at claim level; the per-book table sums by hand to
  exactly those totals. The Sep 29 repair (`bb81c20b`) fixed the old §F
  error: the ledger now carries a dated 2026-09-28 correction note
  reconciling the original "478 − 2 + 16 = 492 / 34 − 1 + 0 = 33" to
  pre-repair bases 479 / 33 → 493 / 32. Two honest inconsistencies
  remained in the ledger itself when this paragraph was first written:
  §3's heading read "INCOMPLETE (33)" while its list sums to 32 and the
  header totals say 32; and the header prose said "All 21 files exist"
  while the file counts 22. BOTH FIXED 2026-12-08 in the local ledger:
  §3's heading now reads "INCOMPLETE (32)" and the header prose now
  reads "All 21 book files exist — 22 files counting the seed"
  (verified against the file itself and the 22 files on disk).
- OBSERVED: `ledger/` holds 13 per-book ledgers (`book1_ledger.md` …
  `book13_ledger.md`). `trig_proof/` holds 23 claim tables
  (`book0_claims.md` … `book22_claims.md`) with columns Claim |
  Restatement | Verdict | Scope | Folded-in? | Notes (seen in
  `book0_claims.md`), plus `cumulative_trig_proof.md`,
  `STATUS_RACED_2026-09-22.md`, `cumulative_trig_proof_RACED_2026-09-22.md`,
  `FINAL_EXAM.md`, `STATUS.md` (Books 0–22, exactly one label per claim),
  `REEVALUATION.md`, `T2_EPS_OFFCHART_PROOF.md` (30 entries total).
- OBSERVED: vector store is real code, not a claim — `vectors/README.md`
  (606 chunks: 465 propositions, 118 definitions, 5 postulates,
  5 common notions, 13 book intros), `parse_elements.py` (docstring:
  output `chunks.json` list of `{book, kind, number, label, statement,
  text}`), `embed_elements.py` (docstring schema:
  `chunks(id INTEGER PK, book INT, kind TEXT, number INT, label TEXT,
  statement TEXT, text TEXT, embedding BLOB float32)` and
  `chunks_fts(label, statement, text)` FTS5; model `nomic-embed-text`
  against `http://localhost:11434/api/embeddings`), `search_elements.py`
  (lookup tool), `elements.db` (5,406,720 bytes binary in repo),
  `chunks.json` (1,200,474 bytes). README calls it "the standing source
  for Euclid lookups in R Theory extension-proof work" — grounding for
  the `lookup answers` flow to `E4`. Query-time embedding (added to the
  diagrams 2026-12-18): `search_elements.py` line 19 also calls
  `http://localhost:11434/api/embeddings` at lookup time to embed the
  query; `embed_elements.py` line 25 is the separate ingest-time call.
  Both flows are now drawn (ingest via `P5`, lookup via `P8`).
- OBSERVED: `text/` holds 14 files — `book1.txt` … `book13.txt` plus
  `elements_full.txt` (3,399,607 bytes) — the Elements source text
  `P5` parses (D4).
- OBSERVED: `wa_sessions/` still holds 36 dated WolframAlpha transcripts
  (`2026-09-22-0430.md` … `2026-09-26-1740.md`); the 2026-09-26 17:40
  transcript covers principal-chart saw identities (numeric checks only,
  interpretation Kit's call).
- OBSERVED: `verify_P21.py` + `verify_P21.wl` — independent numeric
  verification of P21 in `book13_proof.md` (Cauchy–Schwarz duration
  bound); docstring re-read 2026-12-08: exact symbolic checks (sympy),
  no sampling. The scripts print results to stdout; no persisted result
  file was observed. Diagrammed 2026-12-18 as two distinct verification
  actors — E7 Local Python / sympy (`verify_P21.py`) and E8 Wolfram
  Language script (`verify_P21.wl`, a Wolfram Language script, NOT
  WolframAlpha) — alongside E2 WolframAlpha, which covers only the
  `wa_sessions/` numeric-check transcripts.
- OBSERVED: `docs/build_pages.py` generates `docs/index.html`,
  `docs/book21/index.html`, `docs/book22/index.html` from claim data
  transcribed from `trig_proof/book21_claims.md` /
  `book22_claims.md`. `docs/index.html` (1,393 bytes) links a live ledger
  dashboard (`docs/ledger/`, `index.html` + `books/index.html`) that
  "reads the campaign ledgers straight from the repository on every
  load"; the book21 page states 13 claims evaluated 2026-09-26:
  6 PROVED · 2 CHECKED · 5 ASSERTED · 0 INCOMPLETE, and the book22
  page 10 claims: 7 PROVED · 0 CHECKED · 3 ASSERTED · 0 INCOMPLETE.
  One stale link: the `docs/index.html` footer still points at
  `github.com/cosbykit-afk/euclid-proofs` (pre-rename owner).
- OBSERVED: `push_to_github.py` pushes the local `~/workspace/euclid_work`
  git tree to this repo via the Git Data API (docstring + `WORK` path) —
  grounding for `E6` → `P7` flows — but its hardcoded `REPO` constant
  still reads `"cosbykit-afk/euclid-proofs"` while the live repo is
  `kitcosby/euclid-proofs`. INFERRED: as committed, the script would
  push to the old owner path, not this repo; the `P7` flow is modeled on
  the mechanism, not on a verified recent push.
- UPDATE (2026-12-09): the two stale-owner defects above are FIXED in
  the local tree (uncommitted; no push made — pushing remains Kit's
  call). `push_to_github.py`'s `REPO` now reads
  `"kitcosby/euclid-proofs"` (docstring likewise). `docs/build_pages.py`
  now emits `kitcosby/euclid-proofs` links on branch `main` (was
  `cosbykit-afk` + `master`), and the regenerated `docs/index.html`,
  `docs/book21/index.html`, `docs/book22/index.html` differ from the
  previous copies only in those links. The hand-maintained ledger
  dashboard pages (`docs/ledger/index.html`,
  `docs/ledger/books/index.html`) had the same stale owner in their
  page links and in the raw/API URLs they fetch ledger data from;
  all now read `kitcosby/euclid-proofs`. Verified: no `cosbykit-afk`
  string remains anywhere under `docs/` except this historical note.
- OBSERVED: `guide/` holds 6 reading-guide/note files
  (`creative-reason-guide.md`, `critique.md`, `draft_guide.md`,
  `notes_elements.md`, `notes_euclid_bio.md`, `notes_pedagogy.md`);
  `drive_upload/euclid.html` (316,230 bytes) is present but its purpose
  is not established — omitted from the diagrams.
- INFERRED: external entity "GitHub readers" — the repo is public and
  `docs/` publishes HTML pages, but no reader activity was observed.
- INFERRED: `P4` output flow "verification result" → Kit — the scripts
  exist and run, but no destination in the repo was observed.

- UPDATE (2026-12-18, diagram rebuild, Wave 3): rebuilt in ERD → DFD →
  context order, closing the three gaps from the 2026-12-18 context
  diagram audit (Appendix C §3). (1) This file now carries the local
  `euclid_work` version's resolved grounding — doc landed on GitHub
  (`7bc09a92`, 2026-12-08), the two ledger inconsistencies FIXED locally
  2026-12-08, and the stale-owner defects FIXED locally 2026-12-09 —
  superseding the export/repo copy that presented all three as open.
  (2) Verification actors E7 (Local Python / sympy) and E8 (Wolfram
  Language script `verify_P21.wl`) added to the context and DFD.
  (3) Query-time Ollama flow added to the context and DFD (`P8` lookup
  via `search_elements.py`). ERD verified unchanged — no entity or
  relationship is affected by gaps 2–3. The local `proofs/` directory
  was checked against the published repo tree 2026-12-18 and is NOT in
  the repo, so it is not diagrammed.
