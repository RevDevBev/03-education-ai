# 03-education-ai: Education and AI

AI in teaching and learning, with a focus on computing and MLOps courses: course design, assessment, and evidence of learning outcomes.

**Status:** planning · **Author:** Hamzah Al-Zu'bi · **Licence:** MIT (code)

## Path from data to paper
`00-plan` → `01-data` → `02-method` → `03-results` → `04-paper` (see `00-plan/WORKFLOW.md`).

## Papers planned
1. **Review paper** (first): protocol, search, synthesis, submission.
2. **Replicate-and-improve paper** (second): reproduce a published result, make one small change, report the difference.

## Data
Student data needs institutional ethics approval and anonymisation. Keep only aggregated, anonymised data here.

## Compute
No paid services. Everything runs on a personal PC or the AWS Free Tier. See `02-method/COMPUTE.md`.

## Quick start
```bash
python -m venv .venv && source .venv/bin/activate   # on Windows: .venv\Scripts\activate
pip install -r env/requirements.txt
pytest
```

## Plan and progress
The plan lives in this repository's **Issues** (see the "Plan" issue and its milestone).

## AI assistance
AI tools (Claude) support drafting, code scaffolding and review. The author verifies all claims, results and citations; usage is logged in `00-plan/AI_USAGE.md`.
