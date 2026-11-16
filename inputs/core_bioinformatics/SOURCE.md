# Inputs: cohort `core_bioinformatics`

Built by `dome-ml-observatory-triage/scripts/inputs_from_zenodo.py --cohort core_bioinformatics`.

- Zenodo record: 22967974; dump version 2026-09-25
- Dump file: `dome-observatory-corpus-2026-09-25.jsonl.gz`, sha256 `277d664b853a8d8996324404b02ba48fca2e3e7deba5bcc08121898936cb9834`
- Selection: classification `positive`, `llm_enrichment.provider` null, non-empty title and abstract,
  journal exactly one of the cohort's (configs/enrichment_cohorts.yaml). Order: the dump's `_id` order.
- Records: 13,065 in 3 chunk(s) of at most 5,000

| Journal | Records |
|---|---:|
| BMC bioinformatics | 2,951 |
| Briefings in bioinformatics | 1,755 |
| PLoS computational biology | 1,590 |
| Nucleic acids research | 816 |
| Computational and structural biotechnology journal | 720 |
| BMC genomics | 645 |
| IEEE/ACM transactions on computational biology and bioinformatics | 549 |
| IEEE transactions on computational biology and bioinformatics | 105 |
| Computational biology and chemistry | 441 |
| Genome biology | 398 |
| BioData mining | 302 |
| Bioinformatics advances | 297 |
| Nature methods | 291 |
| Frontiers in bioinformatics | 233 |
| Proteins | 227 |
| Genome research | 203 |
| Journal of computational biology : a journal of computational molecular cell biology | 201 |
| GigaScience | 196 |
| NAR genomics and bioinformatics | 196 |
| Protein science : a publication of the Protein Society | 175 |
| Journal of bioinformatics and computational biology | 162 |
| Cell systems | 145 |
| Genomics, proteomics & bioinformatics | 122 |
| Molecular systems biology | 88 |
| Journal of integrative bioinformatics | 62 |
| Bioinformation | 115 |
| Bioinformatics (Oxford, England) | 80 |

| Chunk | Records | sha256 |
|---|---:|---|
| `enrich_input_core_bioinformatics_zenodo-2026-09-25_c01.csv` | 5,000 | `7a3850b5a7ece425d52685a08c837cddad98cea2ae69639c3f1872567883e2c7` |
| `enrich_input_core_bioinformatics_zenodo-2026-09-25_c02.csv` | 5,000 | `66022ab85185c07e743235b7907711088b29ee9ff264851a7451cca8eaa2ccc8` |
| `enrich_input_core_bioinformatics_zenodo-2026-09-25_c03.csv` | 3,065 | `5f182594f08bf510ebde5f15ad0721d7884ee7beecd0bd364e518ac36c05acfd` |
