# **HapSeq2 Tutorial**

**HapSeq2** is a program for haplotype phasing and genotype calling from next-generation sequencing (NGS) data. This page is to demonstrate a pipeline that can generate phased genotypes (VCF format) from read alignments (BAM format).

**Warning:** This tutorial assumes you are using Linux operating system.

## **Download HapSeq2** 

Go to [here] (http://www.ssg.uab.edu/hapseq/) to check out the HapSeq2 program. 

## **Tools/Softwares Required**

Tool/Software   Info

vcftools	v0.1.9.0

Perl	        v5.8.8

hapseq2	        use 64-bit precompiled binary packaged and attached to this page.

bam_parser	use precompiled binary packaged and attached to this page.

Overview

The starting point are three things:

1. A file containing a list of individuals.

1. A directory containing set of BAM files, sorted and indexed, each corresponding to one individual in the list above. 

1. A VCF file containing a SNP site list. Currently HapSeq2 ignore non-SNP polymorphic sites. No genotype information is needed.

The output is a VCF file contained the phased genotypes called over the sites.

**Tutorial files**
Go to [here](http://wiki.ssg.uab.edu/download/attachments/17793094/HapSeq2_pipeline.tgz?version=3&modificationDate=1387214776000&api=v2) to download a toy example, which is a subset of the 1000 Genomes Project Phase 1 data.

To deploy the tutorial:
>tar zxvf HapSeq2_pipeline.tgz

This will generate a directory named HapSeq2_pipeline. Go in and get started
>cd HapSeq2_pipeline

## **Run bam_parser to prepare input for HapSeq2**
bam_parser is a program that go over a list of BAM files and extract all relevant input files required by HapSeq2.

We have a wrapper run_bam_parser.pl to call bam_parser for each BAM file and put the resulting files into a temporary directory tmp_input. This can take some time.

>mkdir tmp_input

>perl run_bam_parser.pl CEU.sample.ID.txt BAMs sites.vcf tmp_input

>cat tmp_input/*.count.txt > count.txt 

>cat tmp_input/*.jump1.txt > jump1.txt 

>cat tmp_input/*.jump2.txt > jump2.txt

>cat tmp_input/*.read.txt > read.txt

>cat sites.vcf | grep -v '#' | cut -f 2,4,5 > sites.txt

Now count.txt contains the allele count information of reads covering single sites (R1); jump1.txt contains double site allele count information for reads covering any consecutive sites (R2); and read.txt contains long range read-site coverage information (R3). sites.txt file contains sites information. jump2.txt contains similar information as jump1.txt, but currently is unused. For the detailed description of these files, please refer to HapSeq2 Manual from [this web site](http://www.ssg.uab.edu/hapseq/).

 Now we are ready to run HapSeq2.
