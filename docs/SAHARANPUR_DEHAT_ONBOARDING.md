# Saharanpur Dehat onboarding

Configuration: `saharanpur-dehat`, Saharanpur district, Uttar Pradesh,
Vidhan Sabha (Assembly). Prepared on 2026-12-01.

## Artifact preparation

The supplied folder is named `Saharanpur-Dehat`. Preserve it unchanged.
Normalize copies inside an ignored staging folder:

| Supplied artifact | Runtime artifact |
|---|---|
| `saharanpur_dehat_voters.db` | `voters.db` |
| `saharanpur-dehat_history.db` | `history.db` |
| `saharanpur-dehat-boothlist-english.csv` | `boothlist.csv` |
| `booth_analysis/*.json` | `booth_analysis/*.json` |

Both SQLite databases pass `PRAGMA quick_check`. Copy the databases and CSV
without changing their contents. For every JSON report, extract the leading
numeric part from `booth_metadata.booth_name`, validate that it uniquely matches
a CSV `part_no`, and set `booth_name` to `Part_<number>`. Preserve the original
label as `booth_metadata.source_booth_name`. Keep all other report fields and
filenames. All 416 reports reconcile one-to-one with CSV parts 1 through 416.

Generate private `coverage.json` alongside the artifacts with availability flags,
normalized `portfolio_booth_ids`, source checksums, and the following limitations.
Use `status: unverified`, `completed_booths: 416`, `total_booths: 416`, and
`count_basis: csv_report_part_ids_reconciled`. These booth counts describe the
supplied CSV/report snapshot, not independently verified electoral coverage.

## Source coverage and limitations

- Voter database: 341,878 rows across 415 distinct station labels.
- Booth CSV: 416 parts; declared voter totals sum to 342,275.
- Prepared reports: 416; registered voter totals sum to 341,923.
- Every CSV station label exists in the voter database and vice versa.
- Parts 398 and 399 share a station label in the roll. Their combined station
  rows cannot be reliably split between these two parts. Existing voter search
  ambiguity checks must remain enabled; prepared reports remain distinct.
- Populated history tables: `form20_2017_vidhan` (4,800 rows),
  `form20_2019_lok` (5,068 rows), `form20_2022_vidhan` (6,749 rows).
- `form20_2024_lok` exists but contains zero rows. Report 2024 results as
  unavailable, never as zero votes.
- Public research remains restricted to the existing Prayagraj/Kaushambi pilot.

## Import and release

Run the existing importer against the normalized staging folder:

```sh
python3 scripts/add_constituency.py /path/to/normalized-stage \
  --slug saharanpur-dehat --name "Saharanpur Dehat" \
  --district Saharanpur --state "Uttar Pradesh"
```

Verify all portfolio part lookups, manifest discovery, voter search and history
coverage locally. Run the offline backend suite. Preview and then upload only
this seat using `scripts/upload_artifacts.py --slug saharanpur-dehat`, adding
`--execute` for the upload. Use project `my-booth-agent` and private bucket
`booth-agent-data-dev`. Validate uploaded checksums before releasing the manifest.

Commit only constituency configuration, the refreshed manifest and this note.
Keep voter artifacts, reports, and coverage metadata out of Git and build context.
Release from current `main` in an isolated worktree to preserve unrelated work.
The regional Cloud Build trigger `push` in `asia-south1` watches `^main$` and
autodetects `cloudbuild.yaml`, which builds both services and explicitly routes
traffic to its new revisions. Record serving revisions before release, monitor
the build, and verify the live API and frontend afterward. A code rollback uses
the prior serving revisions; preserve the uploaded new-seat prefix for diagnosis.
