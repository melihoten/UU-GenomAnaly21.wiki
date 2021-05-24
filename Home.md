
***
**Welcome to the UU-GenomAnaly21 wiki!**
This repo and plan is made for paper 4: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”

***


## * **Aim of the study:** 

to assemble genomes of bacteria found in different regions of the Gulf of Mexico dead zone and uses metatranscriptomic data to assess their metabolic activity


## * **Analyses that will be used during the project:**

* Data preprocessing (Trimmomatic and FastQC)
* DNA assembly (Megahit)
* DNA assembly evaluation (Quast)
* Binning (Metabat)
* Binning evaluation (CheckM)
* Functional Annotation (Prokka)
* Aligner/Mapping (BWA + Samtools)
* Phylogenetic Placement (PhyloPhlan)
* Analysis of activity (Htseq)


## * **Types of data:** 

RNA and DNA data of bacteria. 

## * **Organization of the data:**

![Screenshot_9](https://user-images.githubusercontent.com/61825783/119403150-31d90580-bcde-11eb-9238-75a00f131e3e.png)


## * **Extra analyses:**

* Metabolic pathway reconstructions for chosen bins (STRING)
* Abundance of different organisms/bins (MetaPhlAn)


***

* **Project Plan:**
* Week 1 (05.04-09.04): Reads Preprocessing (trimming + quality check) + DNA assembly
* Week 2 (12.04-16.04): DNA assembly + Assembly evaluation
* Week 3 (19.04-23.04): Binning + Binning evaluation
* Week 4 (26.04-30.04): Aligner/Mapping + Functional Annotation
* Week 5 (03.05-07.05): Phylogenetic placement
* Week 6 (10.05-14.05): Analysis of activity (differential expression)
* Week 7 (17.05-21.05): Prepare for presentation, reports, last checks
* Week 8 (24.05-28.05): Presentation
***

**WEEK 1:**
* start with trimming untrimmed RNA **(done)**
* reads quality control for un/trimmed RNA + trimmed DNA **(done)**
* DNA assembly with megahit **(done)**

***
**WEEK 2:**
* start with metagenome assembly with metaquast **(done)**
* do binning (metabat) **(done)**
* re-assembly the pairs together. then continue with evaluation and binning together. then compare those 2 results. **(done)**


***
**WEEK 3:**
* start with binning evaluations **(done)**
* decide if to continue with joined or separate files before prokka. **(done)**
* bin evaluation with checkM **(done)**
* functional annotation with prokka **(done)**

***
**WEEK 4:**
* Aligning of 17 bins with BWA **(done)**
* Phylogenetic placement with PhyloPhlan **(run)**
* Reads count by Htseq **(done)**

***
**WEEK 5:**
* controls of analysis **(done)**
* one assembly evaluation corrected **(done)**
***
**WEEK 6:**
* questions are answered and report is completed **(done)**

***
**WEEK 7:**
* extra analyses are completed **(done)**
* protein counts for each bin calculated **(done)**
* pathway analysis for 5 bins made **(done)**
* presentation prepared **(done)**

***
**WEEK 8:**
* extra analyses are completed **(done)**
* github-wiki edited and completed **(done)**
* presentation checked for the last time **(done)**
* folders_structure **(done)**