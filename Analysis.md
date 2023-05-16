# Read trimming and quality control

## Reads quality control


 Raw forward reads quality |  Raw reverse reads quality
:-------------------------:|:-------------------------:
![raw_1](https://github.com/Horizon371/GenomeAnalysis/assets/45963302/0d72a18a-b82a-4f84-9d03-e5dedd3a4494) | ![raw_2](https://github.com/Horizon371/GenomeAnalysis/assets/45963302/fe90682d-e64e-4f70-a0d1-800c0f988125)

We can see that the Illumina short reads are generally of good quality and are exactly 90 base pairs long. We can see a small decrease in the quality of the sequence towards the end, especially in the reverse reads, but that is to be expected with this kind of sequencing technology. Given that the forward reads are of very good quality and the reverse reads are of decent quality we can proceed with our analysis further.



**Extra Questions**

- What is the structure of a FASTQ file?

A FASTQ file contains 4 lines for each entry. The first line is a sequence identifier. The second row is the sequence. The third row is a "+" sign separator. The fourth row has the phred quality scores for each nucleotide in the sequence.

- How is the quality of the data stored in the FASTQ files? How are paired reads identified?

The quality of the data is stored on the 4th line of each entry and is phred encoded. The paired reads should be identifiable through the sequence identifier present on the first line. At the end of this sequence identifier we have "x:N:0:28.", where "x" is usually 1 for the forward read and 2 for the reverse read.

- How is the quality of your data?

The quality of the data is good.

- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

The data looks mostly fine. The quality of the reads decreases visibly towards the end, especially in the case of the reverse reads, however, this is a common and well known phenomenon that surrounds Illumina reads. Even if the quality of the reads is not perfect towards the end, they are still regarded as good reads, so their negative impact on the analysis should be minimal.

## Reads preprocessing

The given reads were already trimmed, so there were not any adapters that were removed by trimmomatic. 

**Extra Questions**
- How many reads have been discarded after trimming?

672 (0.04%) of the whole number of reads

- How can this affect your future analyses and results?

Probably it will improve the analysis since the discarded reads were of low quality. The number of discarded reads is too low in order to remove any signal from the data.

- How is the quality of your data after trimming?

The quality is slightly improved.

- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: Given a certain threshold of quality, cut the bases at the beginning of the read that are under that threshold.

TRAILING: Given a certain threshold of quality, cut the bases at the end of the read that are under that threshold.

SLIDINGWINDOW: Given a certain threshold of quality, use a sliding window and cut once the average quality within the window falls below the given threshold.
 
# Genome Assembly

For the DNA assembly we experimented with two assemblers: Canu and SPAdes. Canu was used for the PacBio reads while SPAdes created a hybrid assembly with Oxford Nanopore and Illumina reads. 

**Extra Questions**
- What information can you get from the plots and reports given by the assembler (if you get any)?

Canu outputs status messages and logs. Most of the analysis is captured in the <prefix>.report file.
SPAdes outputs the assembly graph in FASTG format.


- What intermediate steps generate informative output about the assembly?

Canu outputs intermediate files for each one of its top level tasks: correction, trimming, unitig construction. These outputs are definitely welcome since they offer more transparency for our assembly.

- How many contigs do you expect? How many do you obtain?

I would have expected 15 contigs, with one contig covering the whole chromosome. Canu outputs 9 contigs while SPAdes outputs 109 contigs. 

- What is the difference between a ‘contig’ and a ‘unitig’?

A contig is a sequence of overlaping fragments that form a contiguous sequence. A unitig is a high-confidence contig

- What is the difference between a ‘contig’ and a ‘scaffold’?

Scaffolds are composed of contigs that have gaps between them.

- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?

A k-mer is a nucleotide sequence of k length. Generally, a length between half and 2/3 of the read length is an appropriate length for a k-mer. A small k-mer will result in many hits, which might increase the computational time. On the other hand, a k-mer that is too large might result in very few to no hits.

- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Error correction step usually attempts to correct the k-mers and then propagate corrections to whole reads which are important to have for many assemblers. Often, the correction is done by discarding rare k-mers.

- How different do different assemblers perform for the same data?

In our case, Canu produced a superior assembly when compared to SPAdes. However, the data we used was different, so it is hard to compare based on our example. 

- Can you see any other letter apart from AGTC in your assembly? If so, what are those?

I cannot see any other letters in my assemblies.

# Assembly evaluation

As discussed earlier, we found Canu to be the better assembly. In this section we will delve deeper into the reasons we prefer Canu. The assembly quality evaluation was performed by quast.  

Both assemblies have a similar coverage of the genome, with Canu being slightly better with 85% coverage when compared to the 82% coverage of SPAdes. Canu does a better job by far at creating contiguous sequences when compared to SPAdes. This easily stands out in quite a few metrics such as the number of contigs ( 9 vs 109 ), N50 (2763567 vs 58161), L50 (1 vs 17).

The CG content of the assemblies is similar between the two methods. Moreover, the GC contents are similar to the reference genome. Both assemblies also have similar duplication rates. 

Another interesting thing to note is that both assemblies have a larger length than the refernce genome. This might mean that our organism`s genome contains additional plasmids or gene duplications. 

In conclusion, we will further proceed our analysis with the Canu assembly resulted from the PacBio reads since it is the better quality assembly.

Here we have the comparison table generated by Quast:

| Assembly |                   Canu        |               SPAdes |
| -------- | ---------------------------- | ----------------------
contigs          |          9             |          109        
Largest contig    |           2763567      |           148503     
Total length       |          3135573       |          3061871    
Reference length    |         2919198       |          2919198    
GC (%)              |         37.79         |          37.66      
Reference GC (%)    |         37.88         |          37.88      
N50                 |         2763567        |         58161        
L50                 |         1               |        17         
Misassembled contigs length | 2763567       |          1846161    
Unaligned length        |     551396          |        559541     
Genome fraction (%)     |     85.210           |       82.719     
Duplication ratio        |    1.039            |       1.036      
Largest alignment       |     137654       |           101341     
Total aligned length     |    2582278     |            2492561    



**Extra Questions**
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

N50: the contig length for which the sum of contigs of the same length or longer cover at least 50% of the genome
N90: the contig length for which the sum of contigs of the same length or longer cover at least 90% of the genome

Each quality metric can offer some information about the quality of the assembly. However, the best measure to summarize the quality is N50. Another relevant measure would be L50 - smallest number or contigs that together cover 50% of the genome.

- How does your assembly compare with the reference assembly? What can have
caused the differences?

My assembly has a longer length than the reference assembly. This could be the case since our sequenced organism contains additional plasmids and gene duplications.

- Why do you think your assembly is better/worse than the public one?

I think that for the purpose of our analysis our assembly is better since it contains additional information about plasimds and mutations in the genome of our organism. This assembly will, most likely, yield better results when it comes to the differential gene expression analysis since the transcriptomics data has been collected from the same organism. 

# Homology search

<img src="https://github.com/Horizon371/GenomeAnalysis/assets/45963302/7eba33ed-6cad-4657-a385-8fd1f770cefa" width="1000" />

We can see that we have one contig that maps to most of the reference genome. One difference between our assembly and the reference consists of two large inversions. There are 8 contiguous sequences in our assembly that do not map to the reference, and there is a small part of the reference that does not map to our assembly. This is not an issue since our first contig maps almost entirely to the reference genome. 

Based on our homology analysis we can confidently say that our sequenced organism is part of the same species as the one of the reference genome.

**Extra Questions**
- How relevant is the output format that you choose?

The output can help us easily visualize the synteny of the genes from our assembly with the help of Artemis. 

- How do the resulting hits vary when you change the minimum e-value?

The e-value is a value that tells us the statistical significance of each individual blast hit. It describes the number of hits one can expect to see by chance. Decreasing the e-value will reduce the number of hits we have at our disposal, but the remaining hits will be more significant.

- How is the alignment score calculated?

The alignment score is calculated by adding substitution and gap scores in the alignment.

- How important is the number of threads when you blast against a database, or
against a particular sequence?

A larger number of threads will result in a faster execution of the algorithm since we can run it concurrently. Multithreading might especially come in handy if we run blast on a cluster.

# Annotation

For the annotation we used Prokka. We can see a summary of its findings below:

* contigs: 9
* bases: 3135573
* CDS: 3118
* rRNA: 18
* tRNA: 70
* tmRNA: 1


**Extra Questions**
- What types of features are detected by the software? Which ones are more reliable a priori?

CDS, rRNA, tRNA, tmRNA

- How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

CDS: 3118, rRNA: 18, tRNA: 70, tmRNA: 1

- Why is it more difficult to do the functional annotation in eukaryotic genomes?

Eukaryotic genomes contain many more introns than prokaryotic genomes. Therefore, since eukaryotic genomes are less dense in exons, finding the coding regions is more challenging. Also, eukaryotes have alternative splicing, thus making the prediction of function even more complicated.

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

1340 genes are labeled as ‘hypothetical protein’. Hypothetical proteins are coding regions in the genome that have an unknown function. One way to tackle the problem is to search these regions against other databases with the hope of finding a similar, functionally annotated, gene.

- How can you evaluate the quality of the obtained functional annotation?

We can compare our annotation with the already reported annotations for the genome of our organism. Even if our sequenced organism has suffered mutations across several genes, our annotation should still be comparable to other annotations.

- How comparable are the results obtained from two different structural annotation softwares?

We can compare the results of two different structural annotation softwares by comparing their resulting annotations to other annotations taken from literature. If both tools use the same databases then we should be able to make a fair comparison with regards to the algorithms employed by each one of them.

# RNA-Seq reads alignment against the assembled genome

In order to map our RNA-Seq reads to our assembly we used BWA.

**Extra Questions**
- What percentage of your reads map back to your contigs? Why do you think that is?

   * ERR1797969.bam: 98.25%
   * ERR1797970.bam: 98.35%
   * ERR1797971.bam: 98.30%
   * ERR1797972.bam: 98.59%
   * ERR1797973.bam: 98.65%
   * ERR1797974.bam: 98.64%

Quite a high percentage map to the assembled contigs. Probably there is some degree of contamination in our RNA-Seq data.

- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

mRNA reads might not map properly due to contamination. Another reason might be reads that map into many genomic regions, such as rRNA reads. Usually this type of reads are dismissed by the aligner.

Eukaryotic genomes are harder to map to due to alternative splicing, therefore the RNA-Seq reads might be harder to map to the eukaryotic genome when compared to prokaryotes.

- What percentage of reads map to genes?

Around 98% of the reads map to genes.

- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?

**Extra Questions Post-Mapping Analyses**
- What is the structure of a SAM file, and how does it relate to a BAM file?

SAM files are a file format used to store sequence alignments. A BAM file is just a compressed SAM file.

- What is the structure of vcf and bcf files?

VCF (Varian Call Format) is a type of format used to store variations in gene sequences. Since storing all information about a certain genome would be redundant, a VCF only stores the gene variants that differ from the reference genome. This greatly reduces the size of the file. 

Main fields in a VCF are: 

    CHROM: The name of the chromosome
    POS: the position on the chromosome at which we can find the variant
    ID: the identifier of the variant
    REF: the bases that can be found at the current position in the reference
    ALT: the alternative alleles at this position
    QUAL: a quality score for our variant
    FILTER: displays PASS if the variation has passed all filters. Displays the failed filters otherwise
    INFO: List of key-value pairs containing information about the variation

<!--EndFragment-->
</body>
</html>


- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the fastq quality?
- How are these variantes distributed along the genome?

# Differential expression analysis

## Read counting

**Extra Questions**
- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?
- In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

## Expression analyses

**Extra Questions**
- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?
- Do you need a normalization step? What would you normalize against? Does DESeq do it?
- What would you do to increase the statistical power of your expression analysis?
- In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data?1	CHROM	The name of the sequence (typically a chromosome) on which the variation is being called. This sequence is usually known as 'the reference sequence', i.e. the sequence against which the given sample varies.
2	POS	The 1-based position of the variation on the given sequence.
3	ID	The identifier of the variation, e.g. a [dbSNP](https://en.wikipedia.org/wiki/DbSNP) rs identifier, or if unknown a ".". Multiple identifiers should be separated by semi-colons without white-space.
4	REF	The reference base (or bases in the case of an [indel](https://en.wikipedia.org/wiki/Indel)) at the given position on the given reference sequence.
5	ALT	The list of alternative [alleles](https://en.wikipedia.org/wiki/Alleles) at this position.
6	QUAL	A quality score associated with the inference of the given alleles.
7	FILTER	A flag indicating which of a given set of filters the variation has failed or PASS if all the filters were passed successfully.
8	INFO