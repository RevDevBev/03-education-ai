# Workflow: from data to paper

Every project follows the same numbered path. A folder number matches the stage it serves.

| Folder | Stage | What lives here |
|---|---|---|
| `00-plan/` | Plan | Scope, protocol, decisions, AI-use log |
| `01-data/` | Data | Raw data (git-ignored), processed data, `DATA.md` provenance |
| `02-method/` | Method | Code: `src/`, `notebooks/`, `configs/`, `tests/` |
| `03-results/` | Results | Generated tables and figures (git-ignored by default) |
| `04-paper/` | Paper | LaTeX source, figures, `references.bib`, submission pack |

## Two paper types, same folders
- **Review paper:** `01-data/` holds search exports and the extraction table; `02-method/` holds screening and analysis scripts.
- **Replicate-and-improve paper:** `01-data/` holds the benchmark data; `02-method/` holds the baseline reproduction first, then the change; `03-results/` compares both.

## Rules
- The author owns every claim, number and reference.
- AI use is logged in `00-plan/AI_USAGE.md`.
- Every choice goes in `00-plan/DECISIONS.md` with the reason.
- Every number in the paper traces to a file in `03-results/` and a command that produced it.
- Budget rule: everything runs on a personal PC or the AWS Free Tier. Record the hardware and settings used in `02-method/COMPUTE.md`.
