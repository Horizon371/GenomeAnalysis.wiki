# Reads pre processing

## Trimmomatic

[Trimmomatic](https://www.osc.edu/book/export/html/4385) is a fast command line tool that can be used for trimming and removing adapters from Illumina reads.  

## FastQC

[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) aims to provide a quick tool to perform some quality checks on sequence data in order to give a quick impression of any issues that might lie in our reads. 

# Genome Assembly

## SPAdes

[SPAdes](https://github.com/ablab/spades) ( St. Petersburg genome assebmbler ) is an assembly toolkit that contains various assembly pipelines. We used it for a hybrid assembly of short Illumina reads and long Oxford Nanopore reads. 

## Canu

[Canu](https://github.com/marbl/canu) is a fork of the Celera Assembler. It is a hierarchical assembly pipeline. We used it for the assembly of PacBio reads.

# Assembly evaluation

## Quast

[Quast](https://github.com/ablab/quast) is an assembly quality assessment tool. It evaluates assemblies by employing various metrics. It can evaluate both genome and metagenome assemblies. The scope of our project only requires genome assembly evaluation.

# Plasmid Identification

[PlasmidFinder-2.0](https://cge.food.dtu.dk/services/PlasmidFinder/) is a tool developed by Center for Genomic Epidemiology, DTU.

# Annotation

## Prokka

[Prokka](https://github.com/tseemann/prokka) is a software tool that enables whole genome annotation. It can annotate bacterial, archaeal and viral genomes quickly and produce standards-compliant output files.

# RNA-Seq reads alignment against the assembled genome

## BWA

[BWA](https://github.com/lh3/bwa) ( or Burrow-Wheeler Aligner ) is a software tool that can be used for mapping short reads to large genomes. In our case it proves to be useful when it comes to mapping RNA-Seq reads to our assembly.

Here is an example of a bwa command:

```

 bwa mem ref.fa reads.fq > aln.sam

```

# Differential expression analysis

## HtSeq

Counting the number of RNA-Seq reads that are mapped to a specific region in our genome is a great indicator for the levels of expression for the gene we are targeting. 

[HTSeq](https://htseq.readthedocs.io/en/master/) is a Python package that can be used for the analysis of sequencing data. We used it to count the number of mapped RNA-Seq reads for each gene in our assembly.

Here is an example of an HTSeq command:

```

 htseq-count <options> <mapping file> <anotation> > <read count table>

```

## DESeq

[DESeq](http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#theory) is an R package that enables us to analyze the RNA-Seq count data outputed by HtSeq in order to detect differential expression. It does this by using negative binomial generalized linear models.
