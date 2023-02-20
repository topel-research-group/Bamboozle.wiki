# Analysing amplicon sequencing data to quantify Bamboozle-derived barcodes

## Trim the input data
Tools used (example):
* [Cutadapt version 3.2](https://cutadapt.readthedocs.io/en/stable/installation.html)
* [FastQC version 0.11.9](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [MultiQC version 1.9](https://multiqc.info/)

As per good practice, perform quality control on the data, being sure to trim off adapters and primer sequences, and check the quality of the resultant sequences. The specifics will ultimately depend on your own data, but as an example, we used a command like this for Cutadapt:
```
ILLUMINA="AGATCGGAAGAG"
FWDPRIMER=""
REVPRIMER=""

cutadapt -a $ILLUMINA -A $ILLUMINA -g $FWDPRIMER -G $REVPRIMER -n 2 -q 28 -m 180 -o sample.R1.trimmed.fastq.gz -p sample.R2.trimmed.fastq.gz sample.R1.fastq.gz sample.R2.fastq.gz

fastqc sample.R1.trimmed.fastq.gz sample.R2.trimmed.fastq.gz
```
The resultant FastQC files can then be summarised in an interactive plot using MultiQC:
```
multiqc -ip -o MultiQC_Report .
```

## Pre-merging reads (optional)
Tools used:
* [BBmerge (part of BBmap version 38.86)](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/installation-guide/) (requires Java)

Depending on your barcode and sequencing strategy, read merging can either be performed via BBmerge, or in the subsequent dada2 quantification step (see below).  
With a long barcode and a short read pair overlap, we opted for BBmerge, retaining fewer reads but fewer false positives, but your mileage may vary.
```
bbmerge.sh in1=sample.R1.trimmed.fastq.gz in2=sample.R2.trimmed.fastq.gz out=sample.merged.fastq.gz outu1=sample.unmerged.R1.fastq.gz outu2=sample.unmerged.R2.fastq.gz
```
## Denoising reads
Tools used:
* [dada2 version 1.26.0](https://benjjneb.github.io/dada2/dada-installation.html)

### dada2 only
Input the relevant file paths into the following R script, then run: [rundada2.PE.R](https://github.com/topel-research-group/Bamboozle/blob/master/scripts/BarcodeQuantification/rundada2.PE.R).  
As is, the script assumes your forward and reverse reads are named `sample.R1.trimmed.fastq.gz` and `sample.R2.trimmed.fastq.gz`, respectively. If not, adjust this in the script before continuing.

### BBmerged reads -> dada2
Input the relevant file paths into the following R script, then run: [rundada2.BBmerged.R](https://github.com/topel-research-group/Bamboozle/blob/master/scripts/BarcodeQuantification/rundada2.BBmerged.R).  
As is, the script assumes your reads are named `sample.merged.fastq.gz`. If not, adjust this in the script before continuing.

## Quantification of reads
Tools used:

Add the number of samples to the script below, and run
```
SAMPLENO=
for i in {2..${SAMPLENO}}; do
        SAMPLE=$(head -n1 ASV_table.tsv | cut -f${i})
        cut -f1,${i} ASV_table.tsv | grep -v -P '\t0$' > ASV_table.${SAMPLE}.tsv
done
```
## Visualisation
Visualisation script currently available [here](https://github.com/Bearstar85/Cu_evolution/tree/master/Barcodes/Barcoding_C12W1).