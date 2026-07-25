# Velez, Liu & Clifford (APSR 2026) — Beyond Belief Change

Folder-backed replication study for [replicateEverything](https://github.com/replicate-anything/replicateEverything).

| | |
|---|---|
| **Paper DOI** | [10.1017/S0003055426101622](https://doi.org/10.1017/S0003055426101622) |
| **Dataverse DOI** | [10.7910/DVN/BZOCDJ](https://doi.org/10.7910/DVN/BZOCDJ) |
| **Engine** | R (author `Replication.Rmd` on Dataverse) |

## Lightweight layout

This repo avoids copying author code when scripts can run unchanged from a Dataverse cache:

1. **`access_deposit`** — Pattern C: currently `fetch: archive_original` then prune to manifest paths. **Justified** because author `scripts/recodes_*.R` expect deposit-relative `data/*.csv` and the committed manifest lacks file `id`s. Preferred next step: add Dataverse file ids to `manifest/dataverse_files.csv` and switch to surgical per-file downloads (package `access_dataverse_deposit_manifest_files()`) — do **not** keep the full zip once ids are wired.
2. **`prep_studies`** — `setwd()` on deposit; sources unedited `scripts/recodes_*.R` (expects `data/*.csv`)
3. **Tables** — thin `code/tables/tab_N.R` wrappers

The manifest lists **required paths** for the current phase (`mvp`: five study CSVs + two recode scripts; `meta`: ReadMe and Replication.Rmd for reference). After verify, unlisted files are removed. Never fetch `.tab` exports when originals are CSV/scripts.

## Run

```r
options(
  replicateEverything.study_folders_root = "<monorepo>",
  replicateEverything.registry_root = "<monorepo>/registry"
)
run_replication(
  "10.1017/S0003055426101622",
  "tab_1",
  given = "nothing",
  format = TRUE,
  install_deps = TRUE
)
```

Fresh clone: use `given = "nothing"` so `access_deposit` runs before tables.

## Scope

MVP: **Tables 1 and 3**. Main-text Tables 4–5 and Figures 3–7 follow the same pattern (extend manifest + add `tab_N.R` / `fig_N.R` wrappers).

Author driver on Dataverse: `outputs/deposit/Replication.Rmd` (downloaded, not committed).
