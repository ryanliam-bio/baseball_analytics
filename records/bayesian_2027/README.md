# Bayesian team model: 2027 pre-registered records

Each file here was committed and pushed to GitHub on the day it was made. The push time is the
timestamp: it shows the projection existed before the games it projects were played.

| Tag | When | Files |
|---|---|---|
| `pre-2027` | before Opening Day | `proj_<opener>.rds/.csv` (preseason projection), `pri_2027.rds` (the frozen March starting point), `manifest_preseason.csv` |
| `r3-2027-05-01`, `r3-2027-06-01`, `r3-2027-07-01`, `r3-2027-08-01` | each checkpoint, about 2 days after the date | `proj_<date>.rds/.csv`, `manifest_<date>.csv` |

- **Rules:** `PREREG_2027.md` §4b R3 (locked Dec 11 2026) in the model folder
  `content/projects/bayesian_MCMC_2026/v2/` (kept out of git; its section hash is in every manifest as
  `phase2_prereg_lock.rds`).
- **Projections:** March-anchored (`proj`, `rd_pg`), season-only (`U_proj`, `U_rd_pg`, checkpoint dates
  only), preseason-only (`P_proj`, `P_rd_pg`). The `.csv` is rounded to 2 decimals for reading; scoring
  uses the `.rds`.
- **Manifests:** the SHA-256 of every file a record depends on, with paths relative to the repo root.
  Each row has a kind:
  - `committed`: the files in this folder;
  - `fixed`: files that must never change (the model fits, kept out of git at 2-4 MB each; the March
    starting point and its inputs; the scripts; the locked rules);
  - `daily`: this season's data files on the record date. The data refresh overwrites them every day,
    so later they read `moved (daily data)`. That is expected: the model-fit files (pinned as
    `fixed`) each contain a hash of the exact data that fit used.
- **To check a record**, in R from the model folder: `options(live_no_cli = TRUE); source("24_live.R");
  check_manifest("<manifest>", base = "<this folder>")`. `committed` and `fixed` rows should read
  `ok`; `CHANGED` or `missing_in_base` means the record is not what was pushed.
- Produced by `24_live.R` (the live tool). Scored in October 2027.
