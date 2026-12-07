# Auditable AI agents — EvoTrace plotting data

**Per-panel plotting data accompanying _Auditable AI agents for verifiable end-to-end scientific analysis_.**

This repository provides the final numerical and tabular inputs used to draw the article’s main and Extended Data figures. It is intentionally a **data-only disclosure repository**: no source code, manuscripts, figure images, raw-run archives, or historical versions are included.

---

## Repository at a glance

| Item | Coverage |
| --- | --- |
| Article figures | 6 main figures and 10 Extended Data figures |
| Plotting-data files | 106 files across 8 analysis themes |
| File formats | CSV, TSV, JSON, and TXT |
| Organization | Analysis theme → figure group → panel → `plotting/` |
| Repository scope | Final plotting/display tables only |

Conceptual panels without numerical plotting data are not assigned artificial tables.

## Find data for a figure

| Analysis theme under `source_data/` | Associated article figures |
| --- | --- |
| `auditable_agent_architecture/` | Fig. 1; Extended Data Fig. 1 |
| `knowledge_induction_and_evaluation/` | Fig. 2; Extended Data Fig. 2 |
| `composable_analysis_validation/` | Fig. 3; Extended Data Figs. 3–4 |
| `evidence_binding_validation/` | Fig. 4; Extended Data Fig. 5 |
| `independent_audit/` | Fig. 5; Extended Data Fig. 6 |
| `three_way_model_comparison/` | Extended Data Fig. 7 |
| `four_scenarios_external_validation/` | Fig. 6; Extended Data Fig. 8 |
| `cchfv_evolutionary_analysis/` | Extended Data Figs. 9–10 |

Within each theme:

- `main/` contains main-figure panels or the principal analysis group for that theme.
- `supplement*`, `supplementary_*`, and `boundary_audit/` contain the corresponding Extended Data panels, as mapped above.
- Each panel-level directory contains a `plotting/` folder with the final display table(s).

Panel directory letters follow the final figure files, including Fig. 3i–j and Fig. 6i. Historical table filenames are retained for provenance and need not repeat the final panel letter.

A representative path is:

```text
source_data/
└── four_scenarios_external_validation/
    └── main/
        └── b/
            └── plotting/
                └── outbreak_runs.csv
```

## Data formats

- **CSV/TSV:** numerical plotting tables, per-run observations, group summaries, and display mappings.
- **JSON:** compact structured plotting inputs where a tabular representation is not sufficient.
- **TXT:** plain-text plotting inputs where applicable.

Column meanings should be interpreted together with the corresponding figure and its legend in the manuscript. Values are provided in the native units used for display; no additional unit conversion or reanalysis is applied in this repository.

## Scope and boundaries

This release is designed for transparent inspection of the data behind individual figure panels. It does **not** include:

- EvoTrace or figure-analysis source code;
- raw sequences, complete external-truth datasets, or original model inputs;
- manuscripts, figure images, or editable figure files;
- frozen model outputs, complete result archives, logs, or historical review records.

Accordingly, this repository supports figure-data inspection and reuse, but is not a standalone reproduction of the complete computational workflow.

## Citation

If you use these data, please cite:

> _Auditable AI agents for verifiable end-to-end scientific analysis_ (manuscript submitted for publication).

A formal data license and permanent archival identifier will be added by the authors before public release.
