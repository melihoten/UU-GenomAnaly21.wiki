# **1-Reads preprocessing (Trimmomatic and FastQC)**   
[Trimming Code](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/0_trim.sh) 

[FastQC Code](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/1_fastqc_all.sh)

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

All 4 DNA reads are very good since each sequence has Q-scores of more than 30. Untrimmed RNA reads had a really bad quality which almost all of them ended up in Q-scores about 2. After trimming, they also resulted in really good FastQC results with Q-scores of about 30. Some of them were lower than 30, but these had scores around 26 which are still being accepted as a good read since they are not lower than 20. Overall, the data that I used in this project had a good quality.

* **What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**

Generally, adapter sequences in the Illumina read found at the end of the sequences cause a decrease in the quality. So, I removed them with trimming. Also, the accumulation of errors during the sequencing cycles causes a decrease in the quality. This is a fact that we can see from all reads that the sequence quality is lower towards the end of the reads. Any reason that causes me to have a bad quality of reads will cause problems during subsequent analyses. For example, due to the adaptors and this error accumulation, the end of reads may face aligning and mapping problems. So, we should be aware of them before starting the analyses and try to solve them.

## **Trimming**
* **How many reads have been discarded after trimming?**

* SRR4342137 before trimming total seqs: 1,304,686
After trimming: 834,308 (paired)  -> 470,378 were discarded


* SRR4342139 before trimming total seqs: 1,213,040
After trimming: 700,394 -> 512.646 were discarded


* 983,024 reads were discarded in total.

* **How can this affect your future analyses and results?**

This will help me to get better results because we remove adapters and low-quality base calls. My results will be more accurate and less error-prone. However, losing so much information would also affect my results with an incomplete transcriptome or lower number of expressions. So, there is a trade-off between the number of reads and the quality of the reads. Even if a big amount of data were removed, I still have the majority of the reads. So, it should not affect my analyses in a very bad way.
* **How is the quality of your data after trimming?**

They became better, Q-scores vary between 26-40 which indicates the quality is good enough.

* **What do the LEADING, TRAILING, and SLIDINGWINDOW options do?**

* LEADING: delete all bases at the beginning of a sequence which is N or below a quality threshold that the user defines
* TRAILING: delete all bases at the end of a sequence which is N or below a quality threshold that the user defines
* SLIDINGWINDOW: scan the reads with a sliding window whose size is defined by the user, calculating the average score and cutting when the average quality per base drops below the quality score defined by the user.

***

***
# **2-DNA assembly (Megahit)**

[Megahit for the 1st read](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/2_megahit1.sh)

[Megahit for the 2nd read](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/2_megahit2.sh)

[Megahit for the combined reads](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/2_megahit_all.sh)

In this section of the project, I made the DNA assembly using Megahit. Basically, I produced contigs from the DNA reads. I used the same parameters with the original paper which are: 

* --kmin-1pass
* --k-min 65
* --k-max 105
* --k-step 10

Also, I should mention that I made 3 DNA assemblies at this step; which one for only the first DNA read, one for only the second DNA read, and one for the combination of DNA reads. Their results will be discussed in the next step.

## **Manual Questions**
* **What information can you get from the plots and reports given by the assembler (if you get any)?**

I needed to make the assembly evaluation to answer this question. So, the answer can be found in the next section.

* **What intermediate steps generate informative output about the assembly?**

I needed to make the assembly evaluation to answer this question. So, the answer can be found in the next section.

* **How many contigs do you expect? How many do you obtain?**

In the original paper, they produced 28,080 contigs bigger than 3 kbp size. Since I am using a subset of the original paper, I was expecting to have fewer contigs than what they produced. For my first assembly (only with the 1st DNA read), I had 11746 contigs bigger than 3kbp. For my second assembly (only with the 2nd DNA read), I had 10040 contigs bigger than 3kbp. For the last assembly (combination of DNA reads), I had 9744 contigs bigger than 3kbp.

* **What is the difference between a ‘contig’ and a ‘unitig’?**

A contig is the set of reads that includes all the reads and leaves no gaps and a multiple sequence alignment of the reads. So basically, it represents a consensus sequence. In practice, contigs consist of one or more unitigs. However, a unitig is a special kind of contig, also named as high-confidence contigs. Ideally, it is fully consistent with all the data: reads, overlaps, and mate constraints.

* **What is the difference between a ‘contig’ and a ‘scaffold’?**

A scaffold is an ordered and oriented set of one or more contigs with distances assigned to the gaps between contigs. A scaffold implies a single sequence that possibly includes gaps.

* **What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

A k-mer is a subsequence of length k contained in the sequence. In this project, I used --k-min 65 --k-max 105 --k-step 10. --kmin is the minimum k-mer size, and --kmer is the maximum k-mer size, and --k-step is the increment of kmer size of each iteration. K-mers should be big enough to be able to truly predict repeats. If they are shorter than repeats, k-mers can't recognize the repeats. If we have really short k-mers this will cause a need for high computational power, but a small k-mer size reduces the errors in the overlapping regions. Long than enough k-mers will decrease the complexity of the assembly algorithm. There is again a trade-off between overlapping regions and repeating regions. So, we should know very well our and the k-mers should be selected very carefully, not shorter or longer than needed. 

* **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

Many short-read assemblers perform error correction steps prior to the assembly. They are especially useful when doing an assembly using the de Bruijn algorithm since this algorithm is sensitive to errors. However, this step may cause problems sometimes. While it is generally effective in detecting and fixing random sequencing errors, it treats each read as a single read and therefore fails to utilize the pairing information. This may result in overcorrecting the reads coming from low coverage regions as the actual location of the paired-end read is not taken into account. 

* **How different do different assemblers perform for the same data?**

Since I did not perform different assemblers on my data, I don't have the exact answer. However, if I answer this question theoretically, I would say; as different assemblers use different underlying algorithms to generate contigs, they may align to different reference sequences, and they will create different numbers and sizes of contigs.

* **Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

I would like to see alternative genetic codes like R/Y/S/W/K/M/B/D/H/V/N (IUPAC codes for variants), but there was not any alternative genetic code in my final contigs.
***

***
# **3-DNA assembly evaluation (MetaQuast)**

[Metaquast for two separate assemblies](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/3_metaquast_separated.sh)

[Metaquast for the combined assembly](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/3_metaquast_comb.sh)

In this section of the analyses, I evaluated the 3 different assemblies. I got important statistics about my assemblies.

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

## **Manual Questions**
* **What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**

N50 is the shortest contig length needed to cover 50% of the genome. Also, N90 is the shortest contig length needed to cover 90% of the genome. For example, consider 9 contigs with the lengths 2,3,4,5,6,7,8,9, and 10; their sum is 54, half of the sum is 27, and the size of the genome also happens to be 54. 50% of this assembly would be 10 + 9 + 8 = 27 (half the length of the sequence). Thus the N50=8, which is the size of the contig which, along with the larger contigs, contain half of the sequence of a particular genome. Given a set of contigs, each with its own length, the L50 count is defined as the smallest number of contigs whose length sum makes up half of the genome size. From the example above the L50=3. 

These stats give us a broad view of how the assembly is and how much it is fragmented. Generally, an N50 score bigger than 1000bp tells us our assembly is good enough. If it is smaller than 1000bp, one can think like the assembly did not go well. The reads that are over 1,000 bp in length are long enough to contain an exon or two, or even an entire gene. But if it is shorter than 1000 bp, it is not desirable to fill up an assembly with an abundance of overly short sequences, even if they represent accurate, and unique, biological sequences from the genome of interest. So it has always been common to remove very short contigs from an assembly.
In my opinion, a combination of the number of ORFs and N50 gives the best summary of the assembly.

* **Why do you think your assembly is better/worse than the public one?**

* The public assembly utilized all reads and produced 28,080 contigs >3 kbp totaling 217,715,956 bp. Of these, 303 contigs were over 50 kbp, 72 were over 100 kbp, and the largest contig was just under 495 kbp.
* My last assembly utilized two reads and produced 9744 contigs >3kbp totaling 143,823,242 bp; and 3941 contigs >5kbp totaling 41,599,652 bp. Of these, 55 contigs were over 50kbp, and the largest contig was around 266.140bp. So basically, the public (paper’s) assembly looks better than mine. Because they had longer contigs and they used more data than I used.

* **When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?**

Metaquast uses a certain number of databases, so it is possible that the reference genomes that were used during MetaQuast were not a good match for my genomes and my assembly. This sounds really acceptable with this study since we are trying to identify uncultivated bacteria from the sample, and they may not yet be available in public databases. So, I would not conclude my assembly is bad because a few contigs map back to the reference genome.

* **What information can you get from the plots and reports given by the assembler (if you get any)?**

By the outputs of the assembly evaluation, I have insights about the reference genomes and how fragmented my assemblies are. The plots give information about the length and the numbers of the contigs. Also, GC content information is critical to evaluate the analyses.

* **What intermediate steps generate informative output about the assembly?**

Reference genomes and intermediate contigs that are produced during the assembly using different k-mer lengths can be informative about the assembly.

***


***
# **4-Binning (Metabat)**

[Binning for the 1st read](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/4_binning_metabat.sh)

[Binning for the 2nd read](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/4_binning_metabat2.sh)

[Binning for the combined reads](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/4_binning_metabat_comb.sh)

After DNA assembly, I produced contigs. These contigs should be classified. These classifications were made by Metabat and I produced bins. Again, I perform 3 binning analyses based on my 3 different pathways (only the first DNA read, only the second DNA read, and their combination).
## **Manual Questions**
* **Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?**

MetaBAT calculates their probabilistic distances based on tetranucleotide frequency (TNF) and abundance (i.e., mean base coverage), then the two distances are integrated into one composite distance. 

A tetra-nucleotide is a fragment of DNA sequence with 4 bases (e.g. AGTC or TTGG). By this technique, information of each genome sequence is now as counts of 256 tetra-nucleotides. When two genome sequences are similar, the more correlated these tetra-nucleotide patterns are. Therefore, the statistical measures of tetra-nucleotide frequency correlation between two genome sequences can be roughly used to determine the genome-relatedness of two genomes. The tetra-nucleotide correlation coefficient ranges from 0 to 1, and two identical genomes would produce 1.0.

The coverage of a contig is the average number of reads per base from the sample in the contig. Although contigs originating from the same genome are expected to have similar sequence coverage, i.e., genome abundance, the coverage of contigs can vary significantly within a library due to biases originated from the current sequencing technology. 

These two stats give insights into phylogenetic relations.

* **Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.**

I have 190,394 contigs in my metagenome assembly, and I have 12,007 contigs in my bins.

* **Do the numbers add up? Is this expected? What does it mean?**

The numbers are different. Not all contigs in the assembly assigned to bins. Almost 175k contigs are missing. Binning is the process of grouping contigs and assigning them to an individual genome. So, those contigs that missing do not share any similarities with the bins so they did not assigned. Another reason for this is the filters that Metabat uses and the binning of the assembled contigs or unassembled reads is still a major bottleneck. Binning consists of the clustering of contigs or reads that apparently originate from the same source population. The advantage of compositional approaches is that they are able to bin contigs with genes that are not homologous to the reference species. This advantage is essential because even closely related species share only a relatively small core genome and the detection of non-homologous genes in related species is the essence of unraveling new function-identity relationships.

![Resim19](https://user-images.githubusercontent.com/61825783/119325445-286d8000-bc81-11eb-8e05-1efc2bffc45e.png)

![Resim20](https://user-images.githubusercontent.com/61825783/119325468-2e636100-bc81-11eb-9cda-82c41edebed8.png)



***

***
# **5-Binning evaluation (CheckM)**

[Binning evaluation for the first binning](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/5_bin_eval_checkm1.sh)

[Binning evaluation for the second binning](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/5_bin_eval_checkm2.sh)

[Binning evaluation for the combined binning](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/5_bin_eval_checkmcomb.sh)

In this section, I evaluated the bins produced by Metabat by using CheckM. CheckM provides a set of tools for assessing the quality of genomes that is very useful when working with metagenomes. It gives you several basic statistics of the genomes/bins, calculates the estimated completeness and contamination, and gives you a rough taxonomic ID.

![Screenshot_1](https://user-images.githubusercontent.com/61825783/119327301-1e4c8100-bc83-11eb-8f1b-c56d3dfe4b3e.png)

## **Manual Questions**
* **How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?**

CheckM uses single-copy genes to evaluate the completeness and contamination of a genome. If all the genes are found in the genome then completeness is 100%. If they appear more than once then it's probably contaminated (because two copies are usually lethal). The completeness is an estimate of the fraction of genes that are actually found in the bin. The contamination is based on the number of multicopy marker genes identified in each marker set.
I think this output gives great information about our data but it might not reflect the actual completeness and contamination. Since we are using a part of the original data and marker genes to evaluate the bins, the actual completeness is probably different.  Also, taking into account that some of the species haven't been sequenced previously, the contigs may be assigned to the wrong bins and this may cause wrong contamination. However, I took care of the contamination result, because it checks if a marker is found more than once (even 5 times) in a bin. If a marker is found 5 times, there is certainly contamination. 

* **What is the difference between the estimates of “contamination” and “heterogeneity”?**

They are giving information on different levels of the taxonomy. Heterogeneity refers to contamination from the presence of contigs from multiple strains, while contamination results from the presence of contigs from more divergent organisms. High strain heterogeneity suggests the majority of reported contamination is from one or more closely related organisms. Contamination >100% indicates the recovered bin likely contains multiple organisms. 


* **How precise are the taxonomic ID’s you initially got?**

They are not so much precise since most of them are on kingdom level like bacteria/archaea. The most precise taxonomic ID is on class level (Gammaproteobacteria).

* **Is it useful to have a rough ID of your assembled genome? Why?**

Yes, it is really useful and important because when running Prokka we need to know if some bins belong to the archaea kingdom. Since the default kingdom is bacteria for Prokka, we should give the kingdom information for archaea. (--kingdom Archaea)


***

***
# **6-Functional Annotation (Prokka)**

[Prokka Code](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/6_prokka.sh)

In this section of the project, I annotated the bins which met my selection criteria based on their contamination and completeness. Annotation was used to predict and identify genetic elements encoded in the genome. Prokka was used for this annotation.

![Resim21](https://user-images.githubusercontent.com/61825783/119327872-bd717880-bc83-11eb-9332-53735a57f1aa.png)

![Resim22](https://user-images.githubusercontent.com/61825783/119327893-c2362c80-bc83-11eb-9948-4eab55228982.png)

![Resim23](https://user-images.githubusercontent.com/61825783/119327902-c6fae080-bc83-11eb-8c8c-905fbd386768.png)


## **Manual Questions**
* **What types of features are detected by the software? Which ones are more reliable a priori?**

The software gives information about all the prediction transcripts (CDS, rRNA, tRNA, tmRNA), number of bases, number of contigs, and CRISPR region/sequences. I think the most reliable ones should be the RNAs (rRNA, tRNA, tmRNA) since those are encoded by highly conserved regions, and would be less susceptible to change.

* **How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

The detection numbers can be found in the table above. I think the authors did not mention these features in the paper. 

* **Why is it more difficult to do the functional annotation in eukaryotic genomes?**

The functional annotation in eukaryotic genomes is more complicated because finding gene regions is not enough. In prokaryotes, gene prediction = protein prediction. However, gene prediction is not equal to protein prediction in eukaryotes. There are several reasons for that: Eukaryotes have alternative splicing because of this we can’t say which exons are used just by looking at the genome data. The splice signals of acceptor and donor sites are quite variable, and signals in upstream regions are more variable than in prokaryotes. Most importantly, eukaryotic genomes, in contrast to prokaryotic, contain introns and exons, and a lot of repetitive sequences.

* **How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

We can see the number and the percentage of hypothetical proteins. 48% of the proteins annotated as hypothetical. They are annotated as hypothetical because Prokka could not match them in the databases that Prokka used or their function isn't known. To solve this problem, I would use another annotation software (which uses different databases), or I would manually blast these proteins with a database that is not used by Prokka.

* **How can you evaluate the quality of the obtained functional annotation?**

I would use another annotation and check if the results are similar. Also, we would check the original paper's annotation. When I compared the number of genes found on the original paper and my Prokka analysis, I saw that the number of genes has decreased in my Prokka analysis. They have found 38229 genes (table shown above), and I have found 28051 genes. Since we used a part of the data that they used in the paper, this number seemed OK to me. I could not find any info about the number of rRNA, tRNA, etc. in the paper so I could not compare those. 


***

***
# **7-Phylogenetic Placement (PhyloPhlan)**

[PhyloPhlan Code](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/8_phylophlan.sh)

After the annotation step, I made a phylogenetic placement analysis to see the microbial diversity in the sample. PhyloPhlan was used to make this analysis.

![Resim25](https://user-images.githubusercontent.com/61825783/119331239-6f5e7400-bc87-11eb-8248-93a522ae1cf4.png)

![Screenshot_1](https://user-images.githubusercontent.com/61825783/119369703-c2025500-bcb4-11eb-9240-b96aae7fcbe4.png)

## **Manual Questions**
* **How precise are the taxonomic ID’s you got?**

They are more precise than the CheckM results, but I think they are not precise enough. I would expect to see exact species names. Phylophlan provided me information until the genus category, but it did not provide information for all bins in my analyses. 

> * **How could you improve them?**
I could improve it by using different software which uses more databases and libraries.
 
> * **What are the implications of erroneous IDs to the analyses?**
It may cause so many problems since taxonomic information is very critical. For example, about this project, if we defined the organisms wrongly we would detect some organisms in this dead zone which in real life these organisms can't survive in such a place. Another example might be about pathway construction: while constructing pathways, we may need to define organisms. Since we have wrong taxonomies for our organisms, we would end up with wrong pathways, etc. The examples can be expanded.
***

***

# **8-Aligner/Mapping (BWA + Samtools)**

[Mapping and Post-Mapping Analyses Code](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/7_bwa.sh)

In this section, I mapped the transcriptome data against all bins produced before in this project. BWA was used for mapping and a couple of post-mapping analyses made using Samtools.

![Resim24](https://user-images.githubusercontent.com/61825783/119328923-efcfa580-bc84-11eb-81a2-872e397008b8.png)

## **Manual Questions**
## **BWA**
* **What percentage of your reads map back to your contigs? Why do you think that is?**

The numbers and the percentages can be seen in the table above. The numbers of reads map back to my contigs is really low but this is predictable since I am doing a metagenomic analysis. The transcriptome data comprised of all organisms present in the study, but here we mapped them to one organism at a time. Also, we used a part of the original data and we discarded some bins before in this project. 

* **What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

It differs between prokaryotic and eukaryotic projects. In prokaryotes, gene prediction = protein prediction. But gene prediction is not equal to protein prediction in eukaryotes. Eukaryotic genomes have alternative splicing feature and exons and introns in contrast to prokaryotic. This fact will cause differences in matching and mapping DNA and RNA reads. 

* **What percentage of reads map to genes?**

The output I gathered from BWA is not capable to answer this question. So, theoretically, I would say it differs between prokaryotic and eukaryotic organisms. In theory, prokaryotic reads should be mapped to genes more than eukaryotic organisms do.

* **What do you interpret from your read coverage differences across the genome?**

The difference in the read coverage of the bins can either be reasoned from a difference in transcription activity or the abundance of the bins. More data and further analyses are needed to have a conclusion about this. I need to know the relative abundance of the organisms and their transcription activities. Also as a general fact, read coverage changes across the genome in a random and independent manner. Reads are not distributed evenly over an entire genome.

* **Do you see big differences between replicates?**

Seems like the reads have more coverage on the first replicate generally. However, there are 5 reads which have more coverage on the second replicate. So, I think this is random and not something with biological reasoning.

## **Samtools**
* **What is the structure of a SAM file, and how does it relate to a BAM file?**

A SAM (Sequence Alignment Map) file is a TAB-delimited text file consisting of an optional header section and an alignment section. Each alignment line has 11 mandatory fields for essential alignment information such as mapping position, and a variable number of optional fields for flexible or aligner-specific information. A BAM (Binary Alignment Map) file is the binary and human-readable version of a SAM file, but they store the same information.

* **What is the structure of vcf and bcf files?**

VCF is a text file format that contains meta-information lines, a header line, and then data lines each containing information about a position in the genome. BCF, or the binary variant call format, is the binary version of VCF. It keeps the same information in VCF, while much more efficient to process especially for many samples. The relationship between BCF and VCF is similar to that between BAM and SAM.

***

***
# **9-Analysis of activity of different bins (Htseq)**

[HtSeq Code](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/9_htseq.sh)

[Expression analysis (python)](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/10_htseq_expr_count.py)

[Expression analysis (sh file for sbatch)](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/10_htseq_expr_count.sh)

After mapping RNA reads to a reference, here I calculated how many reads map to different genomic features and the expression levels of particular genes.

![Screenshot_4](https://user-images.githubusercontent.com/61825783/119338273-16470e00-bc90-11eb-869b-49fc866e207b.png)

## **Manual Questions**
* **What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

The numbers and the percentages of genes expressed are shown above. Their distributions vary between 0% and 48%. If we check the reads individually, in the first read only 19.68% of the genes expressed, and in the second read only 19.50% of the genes expressed. So, most of the genes are not expressed. The distribution of expression varies between reads because they are from different environments, and environmental factors can cause the difference in expression. To evaluate how a gene is expressed, I should know the normal expression levels of this gene. Normally, there is a threshold to decide if a gene is expressed or not.

* **In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?**

In the metagenomics project, our initial aim is to check if an organism is found or not. To make a differential expression analysis, we should make sequencing at different times and different conditions; we need to know more about our sample. By the way, we can compare how is the expression changes with the effects of certain times and conditions. Since we don't know about the expression thresholds of genes, normal expression levels, etc. it is hard to conclude differential expressions. Also, the majority of the read counts are low, so comparing them won't be statistically powerful enough. However, we can still comment about the most expressed genes by each bin and their percentages in the whole read.

![Resim30](https://user-images.githubusercontent.com/61825783/119383124-43f97a80-bcc3-11eb-817b-ca949ff361d3.png)

![Resim29](https://user-images.githubusercontent.com/61825783/119383141-478d0180-bcc3-11eb-90f9-cac489ec6024.png)

![Resim26](https://user-images.githubusercontent.com/61825783/119383160-4bb91f00-bcc3-11eb-93dc-812bb16ea12c.png)

![Resim28](https://user-images.githubusercontent.com/61825783/119383182-4f4ca600-bcc3-11eb-85bf-3e3e8446f479.png)

![Resim27](https://user-images.githubusercontent.com/61825783/119383204-54a9f080-bcc3-11eb-98ae-8074703948b4.png)


***

***
# **10-Metabolic pathway reconstructions for chosen bins (STRING)**

As the first extra analysis, I performed pathway reconstructions using STRING. I also tried to predict exact species names with STRING by combining the information gathered via Htseq about expressed proteins and the taxonomic information gathered via PhyloPhlan. This analysis helped me to have an opinion about the exact organism names of some bins and related pathways of them.

I chose bins number 3, 6, 7, 13, and 20. The motivation to choose them was their Htseq result seemed better compared to others. Their proteins were annotated real proteins, their top-scored proteins were not hypothetical. Even if I had better-expressed bins like bin_16 and bin_17 or more complete bins like bin_11 and bin_23; their top-scored proteins were assigned as hypothetical proteins. So, it was hard to use STRING with these bins. 

* ### BIN_3

The predicted organism was **Pseudomonas knackmussii** because it was the only organism found in the database with which the protein queries matched.

![Resim30](https://user-images.githubusercontent.com/61825783/119383124-43f97a80-bcc3-11eb-817b-ca949ff361d3.png)

![3_1](https://user-images.githubusercontent.com/61825783/119386102-5c6b9400-bcc7-11eb-87bf-f755c2b1660d.png)

![3_2](https://user-images.githubusercontent.com/61825783/119386114-5fff1b00-bcc7-11eb-8d42-a198892beedb.png)

![3_3](https://user-images.githubusercontent.com/61825783/119386134-642b3880-bcc7-11eb-8861-10d7cc3d9942.png)

* ### BIN_6

There are 3 organisms predicted, but Stenotrophomonas maltophilia K279a was the only one that matches with PhyloPhlan results. However, no pathway has been found for this bin.

![Resim29](https://user-images.githubusercontent.com/61825783/119383141-478d0180-bcc3-11eb-90f9-cac489ec6024.png)

![Screenshot_3](https://user-images.githubusercontent.com/61825783/119392669-57f7a900-bcd0-11eb-9d54-eef85c9c9e33.png)

![Screenshot_1](https://user-images.githubusercontent.com/61825783/119392995-bae94000-bcd0-11eb-8479-13ba4fcd60f2.png)

![Screenshot_2](https://user-images.githubusercontent.com/61825783/119393227-f6840a00-bcd0-11eb-9ad0-58665e34b136.png)

* ### BIN_7
Again, there are 4 organisms predicted, but Methyloglobulus morosus was the only one that matches with PhyloPhlan results. 

![Resim26](https://user-images.githubusercontent.com/61825783/119383160-4bb91f00-bcc3-11eb-93dc-812bb16ea12c.png)

![Resim31](https://user-images.githubusercontent.com/61825783/119394090-17992a80-bcd2-11eb-8541-86f9666c5c23.png)

![Screenshot_1](https://user-images.githubusercontent.com/61825783/119394112-1cf67500-bcd2-11eb-861f-ab0c4409d43c.png)

![Screenshot_2](https://user-images.githubusercontent.com/61825783/119394126-2089fc00-bcd2-11eb-84e3-a59b023d921d.png)

![Resim32](https://user-images.githubusercontent.com/61825783/119394140-2384ec80-bcd2-11eb-8de7-0fff7168ea9d.png)

* ### BIN_13
Here, there are 2 organisms predicted by STRING, however, PhyloPhlan could not present any information related to Bin_13. I also checked CheckM, but it also just provided that the organism is a bacteria. So, I made pathway reconstructions for both organisms: Bordetella hinzii and Oxalobacter formigenes OXCC13. However, in total there is only one pathway has been found: RNA degradation.

![Resim28](https://user-images.githubusercontent.com/61825783/119383182-4f4ca600-bcc3-11eb-85bf-3e3e8446f479.png)

![Screenshot_3](https://user-images.githubusercontent.com/61825783/119395118-5c719100-bcd3-11eb-8d47-919c39de3130.png)

![Screenshot_1](https://user-images.githubusercontent.com/61825783/119395481-dace3300-bcd3-11eb-87ea-1b0919f43f6b.png)

![Screenshot_2](https://user-images.githubusercontent.com/61825783/119395496-df92e700-bcd3-11eb-832d-3eae6d0d63b3.png)

![Screenshot_4](https://user-images.githubusercontent.com/61825783/119395506-e4579b00-bcd3-11eb-933e-fe5efc9abced.png)

* ### BIN_20
I continued with Bin_20. There are 3 organisms predicted by STRING, however, PhyloPhlan could not present any information related to this bin as well. I also checked CheckM, but it also just provided that the organism is a bacteria. I checked all organisms, but I could not find any pathways related to these genes and organisms.

![Resim27](https://user-images.githubusercontent.com/61825783/119383204-54a9f080-bcc3-11eb-98ae-8074703948b4.png)

![Screenshot_3](https://user-images.githubusercontent.com/61825783/119396339-056cbb80-bcd5-11eb-8dca-736c1179529f.png)

![Screenshot_5](https://user-images.githubusercontent.com/61825783/119396354-0867ac00-bcd5-11eb-8081-1689ccd8f0e4.png)

***

***
# **11-Abundance of different organisms/bins (MetaPhlAn)**

[MetaPhlAn Code](https://github.com/melihoten/UU-GenomAnaly21/blob/master/2_sh/11_metaphlan.sh)

As the second extra analysis, and the last analysis of the project I looked for the abundance of the different organisms in the samples. For this purpose, I used MetaPhlAn. MetaPhlAn (Metagenomic Phylogenetic Analysis) is a computational tool for profiling the composition of microbial communities from metagenomic shotgun sequencing data. MetaPhlAn relies on unique clade-specific marker genes identified from ~17,000 reference genomes (~13,500 bacterial and archaeal, ~3,500 viral, and ~110 eukaryotic), allowing:

* up to 25,000 reads-per-second (on one CPU) analysis speed (orders of magnitude faster compared to existing methods);
* unambiguous taxonomic assignments as the MetaPhlAn markers are clade-specific;
* accurate estimation of organismal relative abundance (in terms of number of cells rather than fraction of reads);
* species-level resolution for bacteria, archaea, eukaryotes, and viruses;
* extensive validation of the profiling accuracy on several synthetic datasets and on thousands of real metagenomes.

MetaPhlAn also gave me statistics about the general information about the data we used during the project. According to the results, our data composed of 70% of bacteria and 30% of archaea. While Cyanobacteria is the biggest phyla with a 50% existence; Proteobacteria (20%), Thaumarchaeota (15%), Candidatus Heimdallarchaeota phylum followed it. While I saw the names Cyanobacteria and Proteobacteria a couple of times during this project, I did not see Thaumarchaeota and Candidatus Heimdallarchaeota phylum at all. Especially, PhyloPhlan did not give any results about archaea. So, making this analysis helped me to examine the data from another angle, and to see the data in a broader view. 


![Screenshot_6](https://user-images.githubusercontent.com/61825783/119401497-dc9bf480-bcdb-11eb-9948-4670b80fdbb2.png)

![Screenshot_7](https://user-images.githubusercontent.com/61825783/119401511-e02f7b80-bcdb-11eb-8a54-0e7d0d2ed466.png)

![Screenshot_8](https://user-images.githubusercontent.com/61825783/119401529-e4f42f80-bcdb-11eb-865a-86bc595eb74a.png)
