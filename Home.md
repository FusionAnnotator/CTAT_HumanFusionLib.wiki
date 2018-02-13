
# CTAT_HumanFusionLib

Collections of fusion transcripts from various sources including those below.
These data are leveraged by [FusionAnnotator](https://github.com/FusionAnnotator/FusionAnnotator/wiki) as integrated into the [Trinity Cancer Transcriptome Analysis Toolkit Fusion-finding modules](https://github.com/NCIP/Trinity_CTAT/wiki) including [STAR-Fusion](https://github.com/STAR-Fusion/STAR-Fusion/wiki) and [FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki).

CTAT_HumanFusionLib currently integrates the following resources to help with identifying fusions known to be relevant to cancer biology as well as those that are more likely to be not relevant - known artifacts or fusions that tend to show up in normal samples.

## Fusions relevant to cancer biology


| **label** | **Source Info** |
|:----------|:----------------|
| **YOSHIHARA_TCGA** | Fusion genes identified in cancer cell lines in The Cancer Genome Atlas based on [previously published work by Yoshihara et al.](http://www.ncbi.nlm.nih.gov/pubmed/25500544) |
| **Mitelman** | Known fusions from the [Mitelman database](http://cgap.nci.nih.gov/Chromosomes/Mitelman) |
| **chimerdb_omim**, **chimerdb_pubmed**| Fusions in OMIM and identified in Pubmed, as catalogued by [ChimerDB2](http://biome.ewha.ac.kr:8080/FusionGene/) |
| **Cosmic** | Fusions listed in [Cosmic](http://cancer.sanger.ac.uk/cosmic/fusion) |
| **Oncogene** | The oncogene label is applied to individual genes that are found in the list of oncogenes provided at <http://www.bushmanlab.org/links/genelists> |

## Red Herrings: Fusion pairs that may not be relevant to cancer, and potential false positives.

| **label** | **Source Info** |
|:----------|:----------------|
| **GTEx**  | Fusions found recurrently in GTEx as mined using STAR-Fusion and FusionInspector (not published) |
| **DGD_PARALOGS** | Duplicated genes as per the [Duplicated Genes Database](http://dgd.genouest.org/browse) |
| **HGNC_GENEFAM** | HGNC gene family membership as per <ftp://ftp.ebi.ac.uk/pub/databases/genenames/genefam_list.txt.gz> |


** Contributions and pointers to additional resources to include are welcomed! **

Contact us at our Google forum: <https://groups.google.com/forum/#!forum/trinity_ctat_users>



