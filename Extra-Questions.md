## Reads quality control

- What is the structure of a FASTQ file?

A FASTQ file contains 4 lines for each entry. The first line is a sequence identifier. The second row is the sequence. The third row is a "+" sign separator. The fourth row has the phred quality scores for each nucleotide in the sequence.

- How is the quality of the data stored in the FASTQ files? How are paired reads identified?

The quality of the data is stored on the 4th line of each entry and is phred encoded. The paired reads should be identifiable through the sequence identifier present on the first line. At the end of this sequence identifier we have "x:N:0:28.", where "x" is usually 1 for the forward read and 2 for the reverse read.

- How is the quality of your data?

Based on the FastQC report, the quality of the data is generally good and passes all quality checks.

- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

The data looks mostly fine. The quality of the reads decreases visibly towards the end, especially in the case of the reverse reads, however, this is a common and well known phenomenon that surrounds Illumina reads. Even if the quality of the reads is not perfect towards the end, they are still regarded as good reads, so their negative impact on the analysis should be minimal.



## Reads preprocessing

- How many reads have been discarded after trimming?

672 (0.04%) of the whole number of reads

- How can this affect your future analyses and results?

Probably it will improve the analysis since the discarded reads were of low quality. The number of discarded reads is low enough so it does not remove a considerable amount of signal from the data.

- How is the quality of your data after trimming?

The quality has improved especially in the case of the reverse reads. However, the read lengths vary a lot after trimming.

- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: Given a certain threshold of quality, cut the bases at the beginning of the read that are under that threshold.

TRAILING: Given a certain threshold of quality, cut the bases at the end of the read that are under that threshold.

SLIDINGWINDOW: Given a certain threshold of quality, use a sliding window and cut once the average quality within the window falls below the given threshold.


## Genome Assembly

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

 

## Assembly evaluation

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

## Annotation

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


## Homology search

- How relevant is the output format that you choose?

The output can help us easily visualize the synteny of the genes from our assembly with the help of Artemis. 

- How do the resulting hits vary when you change the minimum e-value?

The e-value is a value that tells us the statistical significance of each individual blast hit. It describes the number of hits one can expect to see by chance. Decreasing the e-value will reduce the number of hits we have at our disposal, but the remaining hits will be more significant.

- How is the alignment score calculated?

The alignment score is calculated by adding substitution and gap scores in the alignment.

- How important is the number of threads when you blast against a database, or
against a particular sequence?

A larger number of threads will result in a faster execution of the algorithm since we can run it concurrently. Multithreading might especially come in handy if we run blast on a cluster.


## Mapping

- What percentage of your reads map back to your contigs? Why do you think that is?

  ```
   ERR1797969.bam: 98.25%
   ERR1797970.bam: 98.35%
   ERR1797971.bam: 98.30%
   ERR1797972.bam: 98.59%
   ERR1797973.bam: 98.65%
   ERR1797974.bam: 98.64%
  ```

Most reads map back to the contigs. 

In the case of the small percentage of reads that do not map, we might have had some contamination in our reads or there was an error somewhere in the analysis. 

- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

mRNA reads might not map properly due to contamination. Another reason might be reads that map into many genomic regions, such as rRNA reads. Usually this type of reads are dismissed by the aligner. When it comes to mapping to the eukaryotic genome, the complexity is increased even further due to alternative splicing.

- What percentage of reads map to genes?

  ```
   ERR1797969.bam: 82.2%
   ERR1797970.bam: 82.9%
   ERR1797971.bam: 82.0%
   ERR1797972.bam: 94.9%
   ERR1797973.bam: 95.0%
   ERR1797974.bam: 94.8%
  ```

We can substract the number of reads that are not mapped to any genes (given by ht seq) from the total number of reads mapped (given by samtools flagstat). Then we can compute the percentage of reads that have been mapped to genes out of all the reads.

- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?

  ```
   ERR1797969.bam: 4201211
   ERR1797970.bam: 4529624
   ERR1797971.bam: 4562637
   ERR1797972.bam: 994092
   ERR1797973.bam: 975650
   ERR1797974.bam: 939526
  ```

The reads that do not map to genes probably contain ribosomal RNA or some type of regulatory RNA.


- What do you interpret from your read coverage differences across the genome?

The differences in gene coverage come from different expression patterns based on the medium (BH or Serum). The read coverage plots from Artemis show a similar coverage of the samples taken from the same medium. 


- Do you see big differences between replicates?

No, the expression statistics of the replicates are really similar. 

## Post-Mapping

- What is the structure of a SAM file, and how does it relate to a BAM file?

SAM files are a file format used to store sequence alignments. SAM files are made up of a header and an alignment section. Header lines start with ‘@’, while alignment lines do not. 

Each alignment line has 11 mandatory fields:

```
 QNAME: template name
 FLAG: bitwise flag
 RNAME: reference sequence name
 POS: leftmost mapping position
 MAPQ: mapping quality
 CIGAR: CIGAR string
 RNEXT: reference name of the mate/next read
 PNEXT: position of the mate/next read
 TLEN: template length
 SEQ: segment sequence
 QUAL: phred quality
```

A BAM file is just a binary, compressed, SAM file.

- What is the structure of vcf and bcf files?

VCF (Variant Call Format) is a type of format used to store variations in gene sequences. Since storing all information about a certain genome would be redundant, a VCF only stores the gene variants that differ from the reference genome. This greatly reduces the size of the file.  

Main fields in a VCF are: 

    CHROM: The name of the chromosome
    POS: the position on the chromosome at which we can find the variant
    ID: the identifier of the variant
    REF: the bases that can be found at the current position in the reference
    ALT: the alternative alleles at this position
    QUAL: a quality score for our variant
    FILTER: displays PASS if the variation has passed all filters. Displays the failed filters otherwise
    INFO: List of key-value pairs containing information about the variation

BCF is the binary, compressed, version of a VCF file

## Read counting


- What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

Based on our graph, we can see that there are 0 genes for which we have expression at value 1 on x axis. Given that x axis is displayed in a log2 scale, this would translate to a count value of 2 ( 1 = log2(2) ). Therefore we could consider that the log2 count values lower than 1=log2(2) come from noise. Thus, we can conclude that a number of counts higher than 2 will show significant evidence for gene expression.

There are 1068 genes that do not contain any RNA-Seq reads mapped to them. There are 298 + 210 genes that contain two or less reads mapped to them. Based on the previously set threshold for gene expression, this gives a total of 1576 genes that are not expressed, which is still a small fraction of the total number of genes.


![image](https://github.com/Horizon371/GenomeAnalysis/assets/45963302/c5a319b5-5f6c-4937-a059-16de968f685b)


## Expression Analyses

**Extra Questions**
- If your expression results differ from those in the published article, why could it be?

 This could be the case since we had diverging aspects in our analysis, such as opting for a different assembly program. This difference might also be attributed to errors in the analysis or the data.

- How do the different samples and replicates cluster together?

The samples from the BHI and Serum exhibit similar expression patterns across the most significant differentially expressed genes.

- What effect and implications has the p-value selection in the expression results?

The p-value is a measurement that lets us asses how statistically significant is the expression level of a given gene. A commonly agreed threshold for the p-value is 0.05, but the lower it can get, the better. Lowering the p-value will yield fewer results, but those results will be more statistically significant ( less likely to occur by chance ). 

- What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

The q-value is the p-value that has been adjusted for the false discovery rate. P-value gives us the probability of a false positive for only a single test. If we are running multiple tests on small samples we should use the q-value.

- Do you need a normalization step? What would you normalize against? Does DESeq do it?

The aim of normalization is to make expression levels comparable. DeSeq peforms normalization against against the mean as part of transformations such as variance stabilizing transformations ( vst ) or regularized logarithm ( rlog ).

- What would you do to increase the statistical power of your expression analysis?

One way would be to collect more samples. Another way would be to maximize the quality of both the raw samples, but also the quality of the intermediate outputs in the analysis.
