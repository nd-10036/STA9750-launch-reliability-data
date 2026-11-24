# STA 9750 Launch Reliability: Data

Data files for Team Rocket's STA 9750 (Fall 2026, Baruch College) project on commercial vs. government launch reliability, 2000-2025.

This repository is **temporary**: it hosts the cached data used by our reports during grading and will be removed afterwards. The files were built by the scripts in the team code repository (see below). Rebuilding them from the Launch Library 2 API takes several hours because of its rate limit (15 requests/hour), so the reports load these cached copies instead.

## Files

| File | Rows × columns | Description |
|---|---|---|
| `master_launches_2000_2025_gcat.csv` | 2,959 × 77 | **Main analysis file.** One row per launch, 2000-2025: LL2 launch data joined with GCAT (outcome, failure code, service code). Built by `03_join_gcat.R`. |
| `master_launches_2000_2025.csv` | 2,960 × 66 | LL2 master file for 2000-2025, before the GCAT join (still includes one duplicate launch, removed in script 03). Built by `02_build_master_tables.R`. |
| `master_launches_all_history_through_2025.csv` | 7,402 × 66 | Same structure as above, covering all LL2 launches from 1957 to 2025. Built by `02_build_master_tables.R`. |
| `master_manifest.csv` | 2 × 5 | Manifest written by `02_build_master_tables.R`: row counts, MD5 checksums and build time of the two LL2 master files. Script 03 uses it to check the master file is complete and unchanged. |
| `configuration_families.csv` | 716 × 4 | Lookup from LL2 rocket configuration (`config_id`) to rocket family (e.g. Falcon → Falcon 9), with parent family. 458 configurations, 109 families. |
| `launch_stage_recovery.csv` | 708 × 16 | One row per launch stage with recovery data: booster serial number, reuse, flight number, turnaround time, landing attempt and outcome. |
| `gcat_launch.tsv` | ~76,000 rows | Raw GCAT launch catalog (all launches since 1942), snapshot of October 24, 2026. Kept so the GCAT join can be reproduced on the same version. |
| `gcat_lookup.csv` | 2,913 × 2 | Match table from the GCAT join: LL2 `launch_id` → GCAT `Launch_Tag`. |
| `ll2_corrections.csv` | 2 × 3 | Log of LL2 rows changed or excluded during the GCAT join, with the reason (Pegasus XL / ST-5 duplicate; H3 / Michibiki 5 wrong designator). |

## Sources

- **Launch Library 2 (LL2)**, production API v2.3.0, by The Space Devs: <https://ll.thespacedevs.com>
- **GCAT** (General Catalog of Artificial Space Objects), by Jonathan C. McDowell: <https://planet4589.org/space/gcat/>. Licensed under CC-BY; launch catalog snapshot of October 24, 2026.

## Code

All files are produced by the team pipeline in:
<https://github.com/Christopher-Orellana/STA9750-launch-reliability>

- `scripts/01_pull_data.R`: downloads the LL2 tables (API)
- `scripts/02_build_master_tables.R`: builds the master files
- `scripts/03_join_gcat.R`: downloads GCAT and joins it to LL2

## Team

Team Rocket (G3), STA 9750, Prof. Michael Weylandt, Baruch College, Fall 2026.
