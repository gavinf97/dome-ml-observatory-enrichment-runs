# Inputs: cohort `batch3_all_remaining`

Built by `dome-ml-observatory-triage/scripts/inputs_from_zenodo.py --cohort batch3_all_remaining`.

- Zenodo record: 22967974; dump version 2026-09-25
- Dump file: `dome-observatory-corpus-2026-09-25.jsonl.gz`, sha256 `277d664b853a8d8996324404b02ba48fca2e3e7deba5bcc08121898936cb9834`
- Selection: classification `positive`, non-empty title and abstract, and
  - journals: every journal, including records with no journal name;
  - enrichment: none yet, or a current enrichment from prompt e1 to redo (3,532 records; loading moves the old one to `enrichment_history`);
  - excluded: every record in the inputs of core_bioinformatics, batch2_high_impact (100,224 ids).
- Order: re-runs first, then journals largest first, records with no journal name last; the dump's `_id` order within each.
- Records: 263,874 in 27 chunk(s) of at most 10,000

| Journal | Records |
|---|---:|
| (no journal name) | 38,969 |
| Sensors (Basel, Switzerland) | 16,110 |
| Diagnostics (Basel, Switzerland) | 2,869 |
| Bioinformatics (Oxford, England) | 2,643 |
| Computational intelligence and neuroscience | 2,260 |
| Heliyon | 2,248 |
| Annual International Conference of the IEEE Engineering in Medicine and Biology Society. IEEE Engineering in Medicine and Biology Society. Annual International Conference | 2,177 |
| PeerJ. Computer science | 1,864 |
| Entropy (Basel, Switzerland) | 1,808 |
| Bioengineering (Basel, Switzerland) | 1,335 |
| Studies in health technology and informatics | 1,267 |
| Frontiers in public health | 1,212 |
| Journal of clinical medicine | 1,144 |
| The Science of the total environment | 1,139 |
| ACS omega | 1,120 |
| Materials (Basel, Switzerland) | 1,103 |
| Journal of medical Internet research | 1,093 |
| International journal of environmental research and public health | 1,043 |
| Frontiers in neurology | 956 |
| Frontiers in psychology | 932 |
| Advanced science (Weinheim, Baden-Wurttemberg, Germany) | 925 |
| Medical physics | 917 |
| European radiology | 863 |
| Journal of environmental management | 815 |
| Journal of imaging | 809 |
| JMIR medical informatics | 774 |
| Frontiers in endocrinology | 768 |
| Journal of chemical theory and computation | 752 |
| The Journal of chemical physics | 748 |
| Analytical chemistry | 747 |
| BMC medical imaging | 742 |
| PeerJ | 742 |
| AMIA ... Annual Symposium proceedings. AMIA Symposium | 721 |
| IEEE transactions on image processing : a publication of the IEEE Signal Processing Society | 719 |
| Foods (Basel, Switzerland) | 717 |
| Computational and mathematical methods in medicine | 706 |
| Frontiers in cardiovascular medicine | 701 |
| Molecules (Basel, Switzerland) | 688 |
| IEEE transactions on bio-medical engineering | 686 |
| Frontiers in psychiatry | 666 |
| ACS applied materials & interfaces | 660 |
| Journal of imaging informatics in medicine | 654 |
| Medicine | 631 |
| Frontiers in physiology | 618 |
| Quantitative imaging in medicine and surgery | 614 |
| BMC cancer | 613 |
| Environmental science and pollution research international | 603 |
| Journal of translational medicine | 600 |
| BioMed research international | 589 |
| Environmental science & technology | 586 |
| Alzheimer's & dementia : the journal of the Alzheimer's Association | 579 |
| International journal of medical informatics | 577 |
| Digital health | 573 |
| Discover oncology | 565 |
| Journal of healthcare engineering | 565 |
| Journal of hazardous materials | 562 |
| Animals : an open access journal from MDPI | 560 |
| Frontiers in pharmacology | 556 |
| IEEE transactions on neural networks | 553 |
| Human brain mapping | 552 |
| 8,027 other journals | 153,566 |

| Chunk | Records | sha256 |
|---|---:|---|
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c01.csv` | 10,000 | `cf280cb7f8207eae37f62dfc2a36c76b0af23ab3562c854341d09aeff45dcdb0` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c02.csv` | 10,000 | `cf4c080b2ff949e1398eb4e6a02443176c18ca5a270b3688ccf01dfb7087135d` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c03.csv` | 10,000 | `7fd2cb930d892b14df85b7839e3b413e0024ff2d4216ae9fed230fb2970a6581` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c04.csv` | 10,000 | `e9f57e3077a80a8e6f84de8c641442253c31d4c6b1d4c85d450ead8d99851ce7` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c05.csv` | 10,000 | `29986374f9201227ab8641e05b34937b4ef7462959a88b60859565ebf8eec71a` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c06.csv` | 10,000 | `3172317cc0040ed3832cad4c3ea710d3f82bb5e522ae6628a7fe53e8abcf53d5` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c07.csv` | 10,000 | `38b0ac0160b34b9842acbdc74f2939d5559565c72717b4d77aba764c55626757` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c08.csv` | 10,000 | `28bfcf560850ac94d17f09e00ef17c45c374237c711226a076af7ca8e765dcd6` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c09.csv` | 10,000 | `e82a430d72aabdc26e5523d4e2e40f156736a6339d74f6c102d52c19a8421631` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c10.csv` | 10,000 | `fd53085408ab49bee629af7cc0d70d75b18c6a20a3744cd217c3dc57581475a4` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c11.csv` | 10,000 | `01380253715f4d6796f892e7ba918f78b9b10027f9716a9467c661724b1361bb` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c12.csv` | 10,000 | `df33c04f59b5309d7b8bd325394ddbaf3a5f3ae53f32634fc0b66abe199b3b12` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c13.csv` | 10,000 | `7ecd70c919fa5bd2ef9e22553adaf9d39d956607fa05b8ab33af8b2e66a0cb33` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c14.csv` | 10,000 | `f72e62f8e81faf0866b922b6de878b8d7ff7df3a476fb48930082312fe25c953` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c15.csv` | 10,000 | `5bb4969f63fcd49c0ad63d8bad0e99ac0cb1cd170c00243bac19c014170eef80` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c16.csv` | 10,000 | `d6155c8cb2335eef9dc5346523872987fb96cf3ec43410f3e47fa0032546b5cf` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c17.csv` | 10,000 | `8447f8cc7250378ef5be6b5510ca6a74cc3d70241da85aedfb3c5d2cce742b97` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c18.csv` | 10,000 | `03122b034354a122bcd26142ca9b2a62d0b5970472aaddb35a13fc9be13f2641` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c19.csv` | 10,000 | `a6ce15dcaa3be4997516ba4737a1b3a8a01877294add3d3feb0e5d74efb52f11` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c20.csv` | 10,000 | `36a5783fc00b99ee3b311f7e62aec0b5a717e0ac39b97ba8ca57b3f246d82ac3` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c21.csv` | 10,000 | `2416d91c584fd0cdf8f49035186e9ef1257caf2cb65fc1e688c28c1522514abf` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c22.csv` | 10,000 | `e7ae36569e2055fadada52693ffa7b845e130c6e89e7d7a9429b19bc9f6ac72c` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c23.csv` | 10,000 | `81276528c37fd74b1e613078ae9b6bb4ce3215716d509e2857e185ed5fe905d5` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c24.csv` | 10,000 | `5d024e3e5d2a00da982b3dc5a1284c939fe93dcde7cb9581275026dc6c778fe1` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c25.csv` | 10,000 | `1b35fa5b2d590a1d134c6d29b77a0f5f4b3561e97f6f35e2a54aec70210eff36` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c26.csv` | 10,000 | `c24b0c6ec66032dbbf783db312e736efab520e8bc3887b9df91827d155dbfc6e` |
| `enrich_input_batch3_all_remaining_zenodo-2026-09-25_c27.csv` | 3,874 | `0d6482d735b994da3bff2c23a17255ee0b0cfe1b78aeafe9e5fc416f3c97a447` |
