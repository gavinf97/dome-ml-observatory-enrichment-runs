# Inputs: cohort `batch2_high_impact`

Built by `dome-ml-observatory-triage/scripts/inputs_from_zenodo.py --cohort batch2_high_impact`.

- Zenodo record: 22967974; dump version 2026-09-25
- Dump file: `dome-observatory-corpus-2026-09-25.jsonl.gz`, sha256 `277d664b853a8d8996324404b02ba48fca2e3e7deba5bcc08121898936cb9834`
- Selection: classification `positive`, `llm_enrichment.provider` null, non-empty title and abstract,
  journal exactly one of the cohort's (configs/enrichment_cohorts.yaml).
- Order: the cohort's journal order, then the dump's `_id` order.
- Records: 87,159 in 18 chunk(s) of at most 5,000

| Journal | Records |
|---|---:|
| Nature | 17 |
| Science (New York, N.Y.) | 3 |
| Cell | 4 |
| Nature machine intelligence | 102 |
| Nature medicine | 222 |
| Nature biotechnology | 164 |
| Nature computational science | 135 |
| Nature biomedical engineering | 134 |
| Nature communications | 4,100 |
| Nature Communications | 2 |
| nature communications | 1 |
| Proceedings of the National Academy of Sciences of the United States of America | 1,213 |
| Science advances | 803 |
| eLife | 555 |
| Elife | 1 |
| Cell genomics | 58 |
| Cell reports | 160 |
| Cell reports. Medicine | 184 |
| Cell reports methods | 146 |
| Genome medicine | 161 |
| The Lancet. Digital health | 175 |
| NPJ digital medicine | 1,165 |
| NPJ precision oncology | 297 |
| NPJ systems biology and applications | 127 |
| Communications biology | 552 |
| Communications medicine | 359 |
| Patterns (New York, N.Y.) | 314 |
| Radiology | 239 |
| Radiology. Artificial intelligence | 327 |
| JAMA network open | 405 |
| Medical image analysis | 1,034 |
| IEEE transactions on medical imaging | 974 |
| IEEE transactions on pattern analysis and machine intelligence | 1,309 |
| IEEE transactions on neural networks and learning systems | 916 |
| Neural networks : the official journal of the International Neural Network Society | 2,465 |
| IEEE journal of biomedical and health informatics | 1,382 |
| Journal of chemical information and modeling | 1,900 |
| Journal of cheminformatics | 645 |
| Journal of Cheminformatics | 1 |
| Artificial intelligence in medicine | 1,666 |
| Journal of the American Medical Informatics Association : JAMIA | 757 |
| Journal of biomedical informatics | 909 |
| Medical image computing and computer-assisted intervention : MICCAI ... International Conference on Medical Image Computing and Computer-Assisted Intervention | 642 |
| PLOS digital health | 395 |
| Scientific reports | 25,008 |
| Scientific Reports | 2 |
| Scientific data | 860 |
| PloS one | 10,718 |
| PLoS One | 10 |
| PLOS One | 2 |
| Frontiers in oncology | 2,535 |
| Frontiers in immunology | 2,172 |
| Frontiers in plant science | 1,923 |
| Frontiers in medicine | 1,777 |
| Frontiers in neuroscience | 1,451 |
| Frontiers in artificial intelligence | 1,354 |
| Frontiers in genetics | 1,292 |
| Frontiers in Genetics | 2 |
| Frontiers in microbiology | 572 |
| Computers in biology and medicine | 2,344 |
| International journal of molecular sciences | 1,482 |
| BMC medical informatics and decision making | 1,470 |
| Cancers | 1,428 |
| Computer methods and programs in biomedicine | 1,189 |
| iScience | 1,169 |
| NeuroImage | 871 |
| Genes | 408 |

| Chunk | Records | sha256 |
|---|---:|---|
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c01.csv` | 5,000 | `4d58f91323875d6a1f4a39a0d790c6f264f1d6d5adb333d4b38141180205ed74` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c02.csv` | 5,000 | `f8cc8b7f2374301573d29cf26c63a648fa8e96a4a5ec468d8abacaf0692f55c1` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c03.csv` | 5,000 | `25199a4bb26cf074acffd1e42078c29de4d3291f223a94bf03b4d8f955fcc04e` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c04.csv` | 5,000 | `ee2c27f741c2382b9ae3a81cec8a3eadceb83217e09b76084ddb185b51d42f8f` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c05.csv` | 5,000 | `bcdb699315ab9d2cc7d994a77173a35b625df333f40fcdf72b7c441147155c19` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c06.csv` | 5,000 | `6fe50cc9320a61e9b1b6c49c7ec35928ced34ba8ddc5e4722e2c2228780f62e6` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c07.csv` | 5,000 | `06f3ec6f6a25b7b9288b0b77990a21d1f73a95c6c46a00dccd8e97a00f90ee21` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c08.csv` | 5,000 | `a23047ad86cdee02bac15c3188c4a41b9d7e3dfb2c6ab9c1f194d6452c6d3e6a` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c09.csv` | 5,000 | `dccc16ed381b8031c4414ef980f42aecc68935a802594c640c9a4a6a484e8584` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c10.csv` | 5,000 | `ce32f09f9cf5240383a05f969585ea47b1f31b65652c156e479a977a2e8a0ce4` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c11.csv` | 5,000 | `42cd2fdcd4b993ec1a836953dd6168c8d8958607b9e4c321af6b3522f909ca33` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c12.csv` | 5,000 | `271da50d8c4678e965a2b0be5f78e426c4604de1b444ac675dc13e985516c6c8` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c13.csv` | 5,000 | `dbb934c67b1dcde2e1a59d43cd1217836bb1dba2c15aa41b62b60bf5a762fb92` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c14.csv` | 5,000 | `87d2a8c182725dc054df149c26aee5745e26b4292bec2ffab62ea1374c07d094` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c15.csv` | 5,000 | `9aa1bb515f9d9ce87f206cb149027981faf359585732aa62bcaaee9a4805d5ad` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c16.csv` | 5,000 | `4b218a4e777568fd71eb84a4fae0d7c085c280ec16b4337d7fe80f7a3173b70e` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c17.csv` | 5,000 | `99f8f3bdbbd2f65b5327fef1166bd113b5afdf0476e3ab9a5b06e5928c1c4d18` |
| `enrich_input_batch2_high_impact_zenodo-2026-09-25_c18.csv` | 2,159 | `faf92ac41563e8b53a2d9f426135a18aa617313867a87db5b567937aeb916456` |
