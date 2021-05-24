# **1-Reads preprocessing (Trimmomatic and FastQC)**

In this section, I made quality control and required preprocesses to the raw data. FastQC was used to evaluate the quality of the raw data before we start the project. The outputs that I gathered from FastQC will help me understand what my reads look like. I had Illumina paired-end reads for both DNA and RNA (in the .fastqc format) and, FastQC reported some graphical statistics about these reads. 

The second part of this preprocessing section was to use Trimmomatic to make some editing with my RNA reads. Since DNA reads were already trimmed and they had good FastQC results, I did not use Trimmomatic on DNA reads. With using Trimmomatic, I removed;
* -adapter sequences
* -the leading and trailing bases with quality below 3
* -sequences where the average quality per base is below 15 in a 4-base wide sliding window
* -all reads shorter than 36 bases.

Used Trimmomatic input parameters: PE LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
***

(SRR4342137_1 FastQC before trimming)

![Resim1](https://user-images.githubusercontent.com/61825783/119312757-0f5dd280-bc73-11eb-8984-9add1fb5dc02.png)

***
(SRR4342137_2 FastQC before trimming)

![Resim2](https://user-images.githubusercontent.com/61825783/119312984-4af89c80-bc73-11eb-8714-5fb4d3e44f41.png)

***
(SRR4342139_1 FastQC before trimming)

![Resim3](https://user-images.githubusercontent.com/61825783/119313016-551a9b00-bc73-11eb-9fbc-ab92330fa672.png)

***
(SRR4342139_2 FastQC before trimming)

![Resim4](https://user-images.githubusercontent.com/61825783/119313046-5ea40300-bc73-11eb-861d-4f732239b918.png)

***
(SRR4342137_1 FastQC after trimming)

![Resim5](https://user-images.githubusercontent.com/61825783/119313075-66fc3e00-bc73-11eb-96b1-13d3025b1cfb.png)

***
(SRR4342137_2 FastQC after trimming)

![Resim6](https://user-images.githubusercontent.com/61825783/119313105-6fed0f80-bc73-11eb-9f47-303fe2ecf147.png)

***
(SRR4342139_1 FastQC after trimming)

![Resim7](https://user-images.githubusercontent.com/61825783/119313121-75e2f080-bc73-11eb-8d3d-29ba8a09d41b.png)

***
(SRR4342139_2 FastQC after trimming)

![Resim8](https://user-images.githubusercontent.com/61825783/119313152-809d8580-bc73-11eb-99b9-0e8ce8b873d9.png)

***
(SRR4342129_1 FastQC)

![Resim9](https://user-images.githubusercontent.com/61825783/119313183-8bf0b100-bc73-11eb-9601-3298ea08c42b.png)

***
(SRR4342129_2 FastQC)

![Resim10](https://user-images.githubusercontent.com/61825783/119313196-90b56500-bc73-11eb-95a8-499a73a2d024.png)

***
(SRR4342133_1 FastQC)

![Resim11](https://user-images.githubusercontent.com/61825783/119313208-957a1900-bc73-11eb-947b-414c0e457a00.png)

***
(SRR4342133_2 FastQC)

![Resim12](https://user-images.githubusercontent.com/61825783/119313222-9a3ecd00-bc73-11eb-978f-b366b5739cb5.png)

***

***
## **Manual Questions**
## **FastQC**
* **What is the structure of a FASTQ file?**

It is a text-based file that uses 4 lines per sequence. These 4 lines include the sequence identifier, the raw sequence letters, "+" with the same sequence identifier as the first, and the quality values for the sequence in the second line (in ASCII characters). Basically, it looks like:

* @SEQ_ID
* GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT
* "+"
* !''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65

* **How is the quality of the data stored in the FASTQ files? How are paired reads identified?**
The quality of the data is stored as ASCII characters where each character shows a different Q-score. The Quality Score (Q Score) of a base is an integer value representing the estimated probability of an error (the base being incorrect). The Q-score is ranging between 0-40 which 40 represents the max. quality. Generally, a Q-score lower than 20 is accepted as a bad read. Paired reads have the same filename and an indicator that shows the pair. For example, SRR4342129_1 and SRR4342129_2 are the paired reads and the _2 indicates the reverse reads.

![Resim1](https://user-images.githubusercontent.com/61825783/119341938-adae6000-bc94-11eb-9557-6d659949716c.png)


* **How is the quality of your data?**
All 4 DNA reads are very good since each sequence has Q-scores of more than 30. Untrimmed RNA reads had a really bad quality which almost all of them ended up in Q-scores about 2. After trimming, they also resulted in really good FastQC results with Q-scores of about 30. Some of them were lower than 30, but these had scores around 26 which still being accepted as a good read since they are not lower than 20. Overall, the data that I used in this project had a good quality.

* **What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**
Generally, adapter sequences in the Illumina reads found at the end of the sequences cause a decrease in the quality. So, I removed them with trimming. Also, the accumulation of errors during the sequencing cycles causes a decrease in the quality. This is a fact that we can see from all reads that the sequence quality is lower towards the end of the reads. Any reason that causes us to have a bad quality of reads will cause problems during subsequent analyses. For example, due to the adaptors and this error accumulation, the end of reads may face aligning and mapping problems. So, we should be aware of them before starting the analyses and try to solve them.

## **Trimming**
* **How many reads have been discarded after trimming?**

* **How can this affect your future analyses and results?**

* **How is the quality of your data after trimming?**

* **What do the LEADING, TRAILING and SLIDINGWINDOW options do?**


***

***
# **2-DNA assembly (Megahit)**
## **Manual Questions**
* **What information can you get from the plots and reports given by the assembler (if you get any)?**

* **What intermediate steps generate informative output about the assembly?**

* **How many contigs do you expect? How many do you obtain?**

* **What is the difference between a ‘contig’ and a ‘unitig’?**

* **What is the difference between a ‘contig’ and a ‘scaffold’?**

* **What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

* **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

* **How different do different assemblers perform for the same data?**

* **Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

***

***
# **3-DNA assembly evaluation (MetaQuast)**

SRR4342129 (1st DNA read)

![Resim15](https://user-images.githubusercontent.com/61825783/119318941-28b64d00-bc7a-11eb-97ff-8b4afede87cf.png)

![Resim16](https://user-images.githubusercontent.com/61825783/119318974-323fb500-bc7a-11eb-902d-11b9c36cd2d4.png)


***

SRR4342133 (2nd DNA read)

![Resim17](https://user-images.githubusercontent.com/61825783/119318995-38359600-bc7a-11eb-87a6-995fb5a0e3dc.png)

![Resim18](https://user-images.githubusercontent.com/61825783/119319019-3e2b7700-bc7a-11eb-90a7-18d013c33e0a.png)


***

Joined assembly evaluation

![Resim14](https://user-images.githubusercontent.com/61825783/119319045-4388c180-bc7a-11eb-80bb-ce7132911cd5.png)

![Screenshot_1](https://user-images.githubusercontent.com/61825783/119319067-4a173900-bc7a-11eb-9428-836286200135.png)

***

***

## **Manual Questions**
* **What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**

* **Why do you think your assembly is better/worse than the public one?**

* **What information can you get from the plots and reports given by the assembler (if you get any)?**

* **What intermediate steps generate informative output about the assembly?**


***


***
# **4-Binning (Metabat)**
## **Manual Questions**
* **Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?**

* **Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.**

* **Do the numbers add up? Is this expected? What does it mean?**

![Resim19](https://user-images.githubusercontent.com/61825783/119325445-286d8000-bc81-11eb-8e05-1efc2bffc45e.png)

![Resim20](https://user-images.githubusercontent.com/61825783/119325468-2e636100-bc81-11eb-9cda-82c41edebed8.png)



***
# **5-Binning evaluation (CheckM)**

![Screenshot_1](https://user-images.githubusercontent.com/61825783/119327301-1e4c8100-bc83-11eb-8f1b-c56d3dfe4b3e.png)

## **Manual Questions**
* **How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?**

* **What is the difference between the estimates of “contamination” and “heterogeneity”?**

* **How precise are the taxonomic ID’s you initially got?**

* **Is it useful to have a rough ID of your assembled genome? Why?**


***
# **6-Functional Annotation (Prokka)**

![Resim21](https://user-images.githubusercontent.com/61825783/119327872-bd717880-bc83-11eb-9332-53735a57f1aa.png)

![Resim22](https://user-images.githubusercontent.com/61825783/119327893-c2362c80-bc83-11eb-9948-4eab55228982.png)

![Resim23](https://user-images.githubusercontent.com/61825783/119327902-c6fae080-bc83-11eb-8c8c-905fbd386768.png)


## **Manual Questions**
* **What types of features are detected by the software? Which ones are more reliable a priori?**

* **How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

* **Why is it more difficult to do the functional annotation in eukaryotic genomes?**

* **How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

* **How can you evaluate the quality of the obtained functional annotation?**


***
# **7-Phylogenetic Placement (PhyloPhlan)**

![Resim25](https://user-images.githubusercontent.com/61825783/119331239-6f5e7400-bc87-11eb-8248-93a522ae1cf4.png)

## **Manual Questions**
* **How precise are the taxonomic ID’s you got?**
> * **How could you improve them?**

> * **What are the implications of erroneous IDs to the analyses?**

***

# **8-Aligner/Mapping (BWA + Samtools)**

![Resim24](https://user-images.githubusercontent.com/61825783/119328923-efcfa580-bc84-11eb-81a2-872e397008b8.png)

## **Manual Questions**
## **BWA**
* **What percentage of your reads map back to your contigs? Why do you think that is?**

* **What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

* **What percentage of reads map to genes?**

* **How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?**

* **What do you interpret from your read coverage differences across the genome?**

* **Do you see big differences between replicates?**

## **Samtools**
* **What is the structure of a SAM file, and how does it relate to a BAM file?**

* **What is the structure of vcf and bcf files?**


***
# **9-Analysis of activity of different bins (Htseq)**

![Screenshot_4](https://user-images.githubusercontent.com/61825783/119338273-16470e00-bc90-11eb-869b-49fc866e207b.png)

## **Manual Questions**
* **What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

* **What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**
