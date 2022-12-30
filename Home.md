
# CTAT_HumanFusionLib

Collections of fusion transcripts from various sources including those below.
These data are leveraged by [FusionAnnotator](https://github.com/FusionAnnotator/FusionAnnotator/wiki) as integrated into the [Trinity Cancer Transcriptome Analysis Toolkit Fusion-finding modules](https://github.com/NCIP/Trinity_CTAT/wiki) including [STAR-Fusion](https://github.com/STAR-Fusion/STAR-Fusion/wiki) and [FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki).

CTAT_HumanFusionLib currently integrates the following resources to help with identifying fusions known to be relevant to cancer biology as well as those that are more likely to be not relevant - known artifacts or fusions that tend to show up in normal samples.

## Fusions relevant to cancer biology


| **Label** | **Source Info** |
|:----------|:----------------|
| **Mitelman** | Known fusions from the [Mitelman database](http://cgap.nci.nih.gov/Chromosomes/Mitelman) |
| **chimerdb_omim**, **chimerdb_pubmed**| Fusions in OMIM and identified in Pubmed, as catalogued by [ChimerDB2](http://biome.ewha.ac.kr:8080/FusionGene/) |
| **ChimerKB** | represents a knowledgbase of fusion genes with manual curation that were compiled from public resources of fusion genes with experimental evidences, derived from <http://ercsb.ewha.ac.kr/fusiongene>|
| **ChimerPub** |  includes fusion genes obtained from text mining of PubMed abstracts, derived from <http://ercsb.ewha.ac.kr/fusiongene>|
| **ChimerSeq** | fusion candidates from TCGA as per FusionScan and TopHat-Fusion, derived from <http://ercsb.ewha.ac.kr/fusiongene>|
| **Cosmic** | Fusions listed in [Cosmic](http://cancer.sanger.ac.uk/cosmic/fusion) |
| **YOSHIHARA_TCGA** | Fusion genes identified in cancer cell lines in The Cancer Genome Atlas based on [previously published work by Yoshihara et al.](http://www.ncbi.nlm.nih.gov/pubmed/25500544) |
| **Klijn_CellLines** | Fusions reported in Klijn et al. study of cancer cell lines <http://www.ncbi.nlm.nih.gov/pubmed/25485619> |
| **Larsson_TCGA** | Recurrent fusions supported by genomic and transcriptomic data across cancer types, as per <http://www.pnas.org/content/113/48/13768#T1> |
| **CCLE** | Fusions identified in cancer cell lines as part of the [CCLE project](https://portals.broadinstitute.org/ccle)|
| **HaasMedCancer** | Cancer-relevant fusions reported in the literature, as a last-ditch supplement to other resources (ie. ChimerPub) and populated by yours truly (B. Haas) |
| **GUO2018CR_TCGA** | Fusions identified in TCGA data sets as reported in [Driver Fusions and Their Implications in the Development and Treatment of Human Cancers. Cell Rep. 2018 Apr 3;23(1):227-238.e3. ](https://www.cell.com/cell-reports/fulltext/S2211-1247(18)30395-4)|
| **TumorFusionsNAR2018** | Tumor fusions reported in [TumorFusions: an integrative resource for cancer-associated transcript fusions. Nucleic Acids Res. 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5753333/)|
| **TCGA_StarF2019** | Fusions found by STAR-Fusion (v1.5.0) across corresponding TCGA data sets |
| **CCLE_StarF2019** | Fusions identified in the Cancer Cell Line Encyclopedia RNA-seq data sets |
| **DEEPEST2019** | Fusions called by DEEPEST-Fusion, described in Supplementary table 1 from: https://www.pnas.org/content/116/31/15524 |


## Individual genes of cancer relevance, which may show up in fusions

| **Label** | **Source Info** |
|:----------|:----------------|
| **Oncogene** | The oncogene label is applied to individual genes that are found in the list of oncogenes provided at <http://www.bushmanlab.org/links/genelists> |
| **ArcherDX_panel** | Gene is included in the [Archer® FusionPlex® Solid Tumor Kit](http://archerdx.com/fusionplex-assays/solid-tumor) |
| **FoundationOne_panel** | Gene's included on [Foundation Medicine's cancer gene listing](https://assets.contentful.com/vhribv12lmne/4ZHUEfEiI8iOCk2Q6saGcU/fa4da2bdacb4719d183b4e6b1066b2c4/FoundationOne_CDx_Technical_Specifications.pdf). |
| **OncocartaV1_panel** | Genes on the [OncoCarta v1 Panel](http://agenabio.com/wp-content/uploads/2016/03/51-20010R3.0-OncoCarta-Panel-v1.0-Flyer_HIGH-WEB.pdf)|
| **OncomapV4_panel** | Genes on the [OncoMap v4 Panel](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3377730/table/pone-0038892-t001/) as described in [PLoS One. 2012; 7(6): e38892.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3377730/)|


## Red Herrings: Fusion pairs that may not be relevant to cancer, and potential false positives.

| **Label** | **Source Info** |
|:----------|:----------------|
| **GTEx_recurrent_StarF2019**  | Fusions found recurrently in [GTEx](https://gtexportal.org/home/) as mined using STAR-Fusion v1.5.0 |
| **BodyMap** | Fusions found by STAR-Fusion as applied to the [Illumina Human Body Map reference data](/home/unix/bhaas/GITHUB/CTAT_FUSIONS/CTAT_HumanFusionLib/fusion_lib_data)|
| **DGD_PARALOGS** | Duplicated genes as per the [Duplicated Genes Database](http://dgd.genouest.org/browse) |
| **HGNC_GENEFAM** | HGNC gene family membership as per <ftp://ftp.ebi.ac.uk/pub/databases/genenames/genefam_list.txt.gz> |
| **Greger_Normal** | Fusion transcripts (mostly from tandem genes) detected based on analysis of RNA-Seq from 1000 genomes project samples. List derived from [Greger et al. PLOS One, 2014](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0104567) |
| **Babiceanu_Normal** | Recurrent chimeric fusion RNAs in non-cancer tissues and cells as per [Babiceanu et al. NAR, 2016](https://academic.oup.com/nar/article/44/6/2859/2499453#supplementary-data)| 
| **ConjoinG** | Fused transcripts derived from the [Conjoined Gene Database](https://metasystems.riken.jp/conjoing/index)|

>Other fusion-related resources, including many that overlap with the above are provided by Daniel Nicorici as part of FusionCatcher and described [here](https://github.com/ndaniel/fusioncatcher/blob/master/doc/manual.md).


** Contributions and pointers to additional resources to include are welcomed! **

Contact us at our Google forum: <https://groups.google.com/forum/#!forum/trinity_ctat_users>



