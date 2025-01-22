# Using Bamboozle to identify regions suitable for barcoding between samples

## A note on runtimes
Both the variant calling and the Bamboozle sections of this pipeline can be time-consuming, depending on the number and size of samples.
* Running GATK on one strain (i.e. diploid dataset plus two phased datasets) took around 24 hours total on 20 CPU cores.
* Running Bamboozle on 54 _Skeletonema marinoi_ datasets took around 16.5 hours on 40 CPU cores.

## Preparation

Tools used:
* Samtools version 1.12
* BCFtools version 1.12
* GATK version 4.1.8.0
* Bowtie2 version 2.3.4.3

1.) Prepare the relevant index files for your reference genome file using samtools and GATK
```
samtools faidx reference.fasta
gatk --java-options "-Xmx2g" CreateSequenceDictionary -R reference.fasta -O reference.dict
```

2.) Generate sorted BAM files (and associated index files) for all of your sequencing files using the bowtie2 -> samtools pipeline
```
bowtie2 --no-unal -x reference.fasta -1 seq.R1.fastq -2 seq.R2.fastq -S sample.sam

samtools view -@ $NSLOTS -b -o sample.bam sample.sam
rm sample.sam
samtools sort -@ $NSLOTS -o sample_sorted.bam sample.bam
rm sample.bam
samtools index sample_sorted.bam sample_sorted.bai
```
2.5.) If investigating a diploid, phase the files using samtools phase
```
samtools phase -b sample_sorted sample_sorted.bam
samtools index sample_sorted.0.bam sample_sorted.0.bai
samtools index sample_sorted.1.bam sample_sorted.1.bai
```
3a.) For each of your samples, run the GATK variant calling pipeline for either a haploid...
```
INFILE1=sample_sorted.bam
INFILE2=sample.ReadGroups
INFILE3=sample.g.vcf.gz
OUTFILE1=sample.vcf.gz
OUTFILE2=sample.filtered.vcf.gz
OUTFILE3=sample_sorted.vcf.gz

gatk --java-options "-Xmx4g" AddOrReplaceReadGroups \
        -I $INFILE1 \
        -O ${INFILE2}.bam \
        -LB foo \
        -PL ILLUMINA \
        -PU bar \
        -SM sample

samtools index ${INFILE2}.bam ${INFILE2}.bai

gatk --java-options "-Xmx4g" HaplotypeCaller \
        -R reference.fasta \
        -I ${INFILE2}.bam \
        -O $INFILE3 \
        -ERC GVCF \
        -bamout sample.realigned.bam

samtools index sample.realigned.bam sample.realigned.bai

gatk --java-options "-Xmx4g" GenotypeGVCFs \
        -R reference.fasta \
        -V $INFILE3 \
        -O $OUTFILE1

bcftools filter --threads $NSLOTS -i "%QUAL>20" -Oz -o $OUTFILE2 $OUTFILE1

        ln -s $OUTFILE2 $OUTFILE3

        bcftools index --threads $NSLOTS $OUTFILE3
done
```
3b.) ... or a diploid
```
for i in "" .0 .1; do
        INFILE1=sample_sorted${i}.bam
        INFILE2=sample${i}.ReadGroups
        INFILE3=sample${i}.g.vcf.gz
        OUTFILE1=sample${i}.vcf.gz
        OUTFILE2=sample${i}.filtered.vcf.gz
        OUTFILE3=sample_sorted${i}.vcf.gz

        gatk --java-options "-Xmx4g" AddOrReplaceReadGroups \
                -I $INFILE1 \
                -O ${INFILE2}.bam \
                -LB foo \
                -PL ILLUMINA \
                -PU bar \
                -SM sample

        samtools index ${INFILE2}.bam ${INFILE2}.bai

        gatk --java-options "-Xmx4g" HaplotypeCaller \
                -R reference.fasta \
                -I ${INFILE2}.bam \
                -O $INFILE3 \
                -ERC GVCF \
                -bamout sample.realigned${i}.bam

        samtools index sample.realigned${i}.bam sample.realigned${i}.bai

        gatk --java-options "-Xmx4g" GenotypeGVCFs \
                -R reference.fasta \
                -V $INFILE3 \
                -O $OUTFILE1

        bcftools filter --threads $NSLOTS -i "%QUAL>20" -Oz -o $OUTFILE2 $OUTFILE1

        ln -s $OUTFILE2 $OUTFILE3

        bcftools index --threads $NSLOTS $OUTFILE3
done
```
You should now have the following files:

**One per analysis**
|            File            | Haploid? | Diploid? |               Description                 |
|----------------------------|----------|----------|-------------------------------------------|
| reference.fasta            |    Y     |    Y     | Reference genome sequence in FASTA format |
| reference.fasta.fai        |    Y     |    Y     | Index file for the reference FASTA        |
| reference. dict            |    Y     |    Y     | Dictionary file for the reference FASTA   |

**One per sample being analysed**  
Note: All files for a single sample should be in the same (sub)directory; whichever directory `sample_sorted.bam` is in, Bamboozle will look for all other files related to that sample in that directory.
|            File            | Haploid? | Diploid? |                       Description                         |
|----------------------------|----------|----------|-----------------------------------------------------------|
| sample_sorted.bam          |    Y     |    Y     | Unphased read mapping file (sorted)                       |
| sample_sorted.bai          |    Y     |    Y     | Index file for unphased BAM file                          |
| sample_sorted.vcf.gz       |    Y     |    Y     | Compressed variant-calling file for unphased BAM          |
| sample_sorted.vcf.gz.csi   |    Y     |    Y     | Index file for variant-calling file for unphased BAM      |
|----------------------------|----------|----------|-----------------------------------------------------------|
| sample_sorted.0.bam        |    N     |    Y     | First phased read mapping file (sorted)                   |
| sample_sorted.0.bai        |    N     |    Y     | Index file for first phased BAM file                      |
| sample_sorted.0.vcf.gz     |    N     |    Y     | Compressed variant-calling file for first phased BAM      |
| sample_sorted.0.vcf.gz.csi |    N     |    Y     | Index file for variant-calling file for first phased BAM  |
|----------------------------|----------|----------|-----------------------------------------------------------|
| sample_sorted.1.bam        |    N     |    Y     | Second phased read mapping file (sorted)                  |
| sample_sorted.1.bai        |    N     |    Y     | Index file for second phased BAM file                     |
| sample_sorted.1.vcf.gz     |    N     |    Y     | Compressed variant-calling file for second phased BAM     |
| sample_sorted.1.vcf.gz.csi |    N     |    Y     | Index file for variant-calling file for second phased BAM |

## Running Bamboozle

Tools used:
* Python 3
* Samtools version 1.12
* BCFtools version 1.12
* Bedtools2 version 2.27.1

Non-standard Python packages used
* [Levenshtein](https://maxbachmann.github.io/Levenshtein/installation.html)
* [VCFPy](https://vcfpy.readthedocs.io/en/stable/)

1.) Run the following command:
```
bamboozle.py barcode -f reference.fasta \
-b sample1_sorted.bam sample2_sorted.bam [...] \
-o Live2Tell_p21_w500_GATK \
--ploidy XXploid
```

|  Required flags   |                                                                     |
|-------------------|---------------------------------------------------------------------|
| `-f, --ref`       | Reference genome in FASTA format                                    |
| `-b, --bamfile`   | Alignment file in BAM format (one per sample, space-separated list) |
| `-o, --outprefix` | Prefix for output files                                             |
| `--ploidy`        | Ploidy of the target organism (either `haploid` or `diploid`)       |

| Optional flags  |                                                                                        | Default |
|-----------------|----------------------------------------------------------------------------------------|---------|
| `--window_size` | Size of window to scan for variants (inc. terminal conserved regions ['primer sites']) |   500   |
| `--primer_size` | Size of desired conserved regions at each end of the variable region                   |    21   |
| `-t, --threads` | Number of threads for parallelisation                                                  |     1   |
| `--resume`      | If a run is interrupted, use this flag to resume                                       |     -   |

## Output

|        File             |                                          Description                                                     |
|-------------------------|----------------------------------------------------------------------------------------------------------|
| `<outprefix>.bed`       | A BED file containing the coordinates of potential barcode regions                                       |
| `<outprefix>.txt`       | A tab-separated CSV file containing additional information on the potential barcode regions (coordinates, min./max. differences between strains, reference sequences for conserved and variable regions) |
| `<outprefix>_alleles/`  | A directory containing a FASTA file for each potential barcode region                                    |
| `<locus>_alleles.fasta` | A FASTA file in `<outprefix>_alleles/` containing the sequence(s) for each individual at the given locus |
| `barcoding.<date>.log`  | A log file giving details about loci identified at each step in the analysis                             |
| `time.log`              | A log file showing the time taken for each step in the analysis                                          |

Once you've sequenced one of these barcodes, proceed to [quantification](https://github.com/topel-research-group/Bamboozle/wiki/Bamboozle-Part-2:-Barcode-Quantification).

## Pipeline flowchart

![BamboozleFlowChart](https://user-images.githubusercontent.com/17095894/111293182-48614180-8649-11eb-8a11-8eaff1daedc7.png)