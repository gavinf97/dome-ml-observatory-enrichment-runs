# DOME Observatory enrichment runs (PRIVATE) — `dome-ml-observatory-enrichment-runs`

Named `dome-observatory-enrichment-runs` until 2026-11-20.

**Never make this repository public, and never merge it into a public one.** The `inputs/` hold
titles and abstracts.

This is the checkpoint and transfer channel for enrichment runs. It connects the laptop that runs the
model (the EMBL-EBI laptop, which has no moros write access) and the laptop that loads into moros.
The plan is in `dome-ml-observatory-triage`, branch `enrichment-e2-glm53`,
`docs/plans/glm53_ebi_production.md`.

| Folder | What | Written by |
|---|---|---|
| `inputs/` | chunk CSVs (`record_id, title, abstract, journal, year`) and how they were built (`inputs/SOURCE.md`) | the run laptop, built from the Zenodo corpus dump |
| `events/` | the enrichment events files, one per chunk; the paid or computed record of a run | `scripts/checkpoint_events.py`, every 15 minutes during a run |
| `manifests/` | run manifests and provenance rows | the same |
| `SHA256SUMS` | sha256 of every file in the three folders | the same; the loading laptop checks it before loading |

Never edit an events file by hand. A run resumes from its events file, and the loader reads it as is.
