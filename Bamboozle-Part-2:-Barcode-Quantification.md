# Analysing amplicon sequencing data to quantify Bamboozle-derived barcodes

This tutorial will run through how to quantity your barcodes once you have performed amplicon sequencing.  
The steps will assume a certain file structure as used in this tutorial, but the commands can be adapted to suit your own needs.  

## Setup step
In order to set up a directory structure for the quality control of your data, firstly make a file called `index_file.lst` directory, whose first column is the names of your samples.  
Then, follow the steps below.

Note: This assumes that the forward read files are labelled as 'R1', and that reverse read files are labelled as 'R2'.
```
# Make a directory for your data, and move into it
mkdir 00_data
cd 00_data

# Define the absolute path to where all of the raw data is kept
INDATA="/full/path/to/raw/data"

# Make a subdirectory for each sample, and create links to the raw data in the relevant subdirectory
# This saves space versus copying the data
while read i; do
        SAMPLE=$(echo $i | cut -f1)
        mkdir ${SAMPLE}

        FWDREADS=$(find "${INDATA}/${SAMPLE}" -type f -name "*R1*fastq.gz")
        REVREADS=$(find "${INDATA}/${SAMPLE}" -type f -name "*R2*fastq.gz")

        ln -s $FWDREADS ${SAMPLE}/
        ln -s $REVREADS ${SAMPLE}/
done < ../index_file.lst
```

**Result:** You should now have a subdirectory for each of your samples, each containing two links to `.fastq.gz` files - forward reads, and reverse reads.

## Trim the input data
Tools used (example):
* [Cutadapt version 3.2](https://cutadapt.readthedocs.io/en/stable/installation.html)
* [FastQC version 0.11.9](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [MultiQC version 1.9](https://multiqc.info/)

As per good practice, perform quality control on the data, being sure to trim off adapters and primer sequences, and check the quality of the resultant sequences. The specifics will ultimately depend on your own data, but as an example, we used a command like this for Cutadapt:
```
# Define the adapters and primers to trim off
ILLUMINA="AGATCGGAAGAG"
FWDPRIMER=""
REVPRIMER=""

# Trim each pair of read files, and produce a FastQC summary file
# Note: the -a/-A flags refer to 3' adapters, the -g/-G flags refer to 5' primers, and -n 2 tells cutadapt to remove two sequences (i.e. adapter AND primer)
# Parameters for quality (-q) and minimum length (-m) can be adjusted according to your requirements)
while read i; do
        FWDREADS=$(ls ${i}/${i}*R1*fastq.gz)
        REVREADS=$(ls ${i}/${i}*R2*fastq.gz)
        cutadapt -a $ILLUMINA -A $ILLUMINA -g $FWDPRIMER -G $REVPRIMER -n 2 -q 28 -m 180 \
                -o ${i}/${i}.R1.trimmed.fastq.gz -p ${i}/${i}.R2.trimmed.fastq.gz $FWDREADS $REVREADS
        fastqc -o ${i} ${i}/${i}.R1.trimmed.fastq.gz ${i}/${i}.R2.trimmed.fastq.gz
done < ../index_file.lst
```
The resultant FastQC files can then be summarised in an interactive plot using MultiQC:
```
multiqc -ip -o MultiQC_Report .
```

**Result:** Each sample's subdirectory should now include two `.trimmed.fastq.gz` files for the forward and reverse reads, respectively, as well as associated `.zip` and `.html` files for each trimmed file from FastQC.  
You should also have a `MultiQC_Report` directory containing a `multiqc_report.html` report file (and a `multiqc_data` subdirectory).

## Pre-merging reads (optional)
Tools used:
* [BBmerge (part of BBmap version 38.86)](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/installation-guide/) (requires Java)

Depending on your barcode and sequencing strategy, read merging can either be performed via BBmerge, or in the subsequent dada2 quantification step (see below).  
With a long barcode and a short read pair overlap, we opted for BBmerge, retaining fewer reads but fewer false positives, but your mileage may vary.
```
while read i; do
        bbmerge.sh in1=${i}/${i}.R1.trimmed.fastq.gz in2=${i}/${i}.R2.trimmed.fastq.gz \
        out=${i}/${i}.merged.fastq.gz outu1=${i}/${i}.unmerged.R1.fastq.gz outu2=${i}/${i}.unmerged.R2.fastq.gz
done < ../index_file.lst
```
**Result:** Each subdirectory should now contain a `.merged.fastq.gz` file of merged reads, and two files of unmerged reads - `.unmerged.R1.fastq.gz` and `.unmerged.R2.fastq.gz`.

## Setup step
In order to separate the reads from the downstream analysis files, here we recommend making a new subdirectory for the next steps of the analysis, and symbolic linking to the relevant files.
```
mkdir -p ../01_dada2/infiles
cd ../01_dada2/infiles
```

## Denoising reads
Tools used:
* [dada2 version 1.26.0](https://benjjneb.github.io/dada2/dada-installation.html)

The script required for the next step is dependent on whether you ran BBmerge or not.  
In either case, if you've followed the tutorial to this point, the `path` variable in the script should be set to `../00_data`.

**Important:** Your reference fasta file (which the script expects to be called `reference.fasta`, though this can be adjusted) should have headers formatted as `>ID Genus species`, [as described under Formatting Custom Databases in the dada2 manual](http://benjjneb.github.io/dada2/training.html). In our case, as we're working with intraspecific barcodes, we replace the `species` with `strain_allele` (e.g. `>strain1_1 MySpecies strain1_1`).

The formatting of these scripts borrows heavily from [the nf-core/ampliseq pipeline](https://nf-co.re/ampliseq).

### dada2 only
Download the [rundada2.PE.R](https://github.com/topel-research-group/Bamboozle/blob/master/scripts/BarcodeQuantification/rundada2.PE.R) file, edit the script to include the relevant file paths, then run the R script:
```
Rscript rundada2.PE.R
```
As is, the script assumes your forward and reverse reads are named `sample.R1.trimmed.fastq.gz` and `sample.R2.trimmed.fastq.gz`, respectively. If not, adjust this in the script before continuing.

### BBmerged reads -> dada2
Download the [rundada2.BBmerged.R](https://github.com/topel-research-group/Bamboozle/blob/master/scripts/BarcodeQuantification/rundada2.BBmerged.R) file, edit the script to include the relevant file paths, then run the R script:
```
Rscript rundada2.BBmerged.R
```
As is, the script assumes your reads are named `sample.merged.fastq.gz`. If not, adjust this in the script before continuing.

**Result of dada2 analysis:** Regardless of which of the scripts you use, you should have an output directory (name defined by you in the script) containing the following:
|                        |                                                                                                                      |
|------------------------|----------------------------------------------------------------------------------------------------------------------|
| `1.stats.tsv`          | A breakdown of how many read pairs made it through each step in the pipeline                                         |
| `ASV_seqs.fasta`       | Sequences of all the ASVs found across the samples (with md5 hashes as IDs)                                          |
| `ASV_table.tsv`        | Quantities of each ASV found in each sample                                                                          |
| `DADA2_stats.tsv`      | _Same as `1.stats.tsv`_                                                                                              |
| `DADA2_table.tsv`      | As `ASV_table.tsv`, but contains an additional column for the ASV sequence                                           |
| `filtered/`            | Directory containing sequences filtered by dada2's `filterAndTrim`, and accompanying summary stats                   |
| `logs/`                | Directory containing logfiles and `.rds` files for each step in the pipeline, to resume analyses in case of failures |
| **`strain_table.tsv`** | **Quantities of each ASV found in each sample, including exact matches to the reference database**                   |

## Quantification of reads

We can parse `strain_table.tsv` to get a per-sequence quantification file.  
As the file contains expected strains as well as unexpected ASVs, we use `grep` to get out the sequences we need, assuming we named our barcodes with a shared, consistent pattern (this filtering can also be performed within the R script using `grepl`).

```
# Define the results directory from dada2 (the directory you defined as `outpath` in the script)
OUTDIR=""

# Define how many samples you've analysed
SAMPLENO=

# Define a shared string among your barcode names so that you only get the known barcodes
BARCODEPATTERN=""

# Make a directory to store the new result files
mkdir Quantification

# Now we loop through `strain_table.tsv` column by column and create new, per-sample quantification files
for i in $( eval echo {2..$(($SAMPLENO + 1))} ); do
        SAMPLE=$(head -n1 ${OUTDIR}/strain_table.tsv | cut -f${i})
        echo -e "Barcode\tTotal" > Quantification/${SAMPLE}.quantification.tsv
        tail -n+2 ${OUTDIR}/strain_table.tsv | cut -f1,${i} | grep $BARCODEPATTERN >> Quantification/${SAMPLE}.quantification.tsv
done
```

**Result:** A `Quantification` directory containing one file per sample, containing that sample's barcode frequencies.

## Visualisation
Visualisation script currently available [here](https://github.com/Bearstar85/Cu_evolution/tree/master/Barcodes/Barcoding_C12W1).