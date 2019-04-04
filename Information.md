## Description of each step of the pipeline  
![pipeline flowchart 5](https://user-images.githubusercontent.com/42669709/52559213-fbb93580-2df4-11e9-96f6-a8e6877352b6.png)
***  
### Input
* FASTQ files
* BAM files
* Sorted BAM files  
### Bowtie2
If the input are FASTQ files the program will run Bowtie2 build to build an index using a reference FASTA file that is provided when running the program. Then it will run Bowtie2 align to map the reads against the reference and save the information in a SAM file. The pipeline expects paired reads.  

### SAMtools  
SAMtools is used for converting SAM files to BAM files if FASTQ files are provided. The BAM files are then sorted and indexed using SAMtools sort and SAMtools index. If the input are BAM files the pipeline will skip the Bowtie2 step and jump straight to the SAMtools sort and index step.  

### BCFtools  
The sorted BAM files will be input to the BCFtools step. This step will run bcftools mpileup, which generates genotype likelihoods, bcftools call for SNP calling and bcftools filter to filter the results. 

### SnpEff  
This step includes annotating the results from the SNP calling in previous step, effect prediction and optional GFF parsing. This step will output bgzipped vcf files. [SnpEff](http://snpeff.sourceforge.net/SnpEff_manual.html#cmdline) will also give you a summary of the results in a html file. Options for running the program can be specified using the `--snpeff` flag, for more information about the flag, visit the [Manual](https://github.com/topel-research-group/Bamboozle/wiki/Manual) page.     

### SnpSift  
Optional step. This step will filter the vcf output from previous step and make a text summary, possibly viewed in excel or similar. 

## Utility scripts  
There are currently two ways to calculate Fst.   

### ANGSD  
Using [ANGSD](https://github.com/ANGSD/angsd), a software useful for analysing low and medium depth of next generation sequencing data. This step uses BAM files from the SAMtools step as input and calculates genotype likelihood to use for the Fst statistics. The input BAM files can be GFF parsed using the gff and feature flag. The window size and step size is selected using flags. This script will give you a table and a csv file with the name of the contigs, midposition and the Fst value and a plot summarising the results. [Example.](https://github.com/topel-research-group/Bamboozle/wiki/Examples)   

### VCFtools  
The other option uses [VCFtools](https://vcftools.github.io) --weir-fst-pop. This script takes the output from the SnpEff step and uses the bgzipped vcf files as input. If the GFF parser is used in previous step the input to this script is specified using the feature flag. Sliding window can be performed by using the window size and step size flags. The output is a table and a csv file with name of contig, position and Fst value and a plot of the results.   

### Interactive plot
The script [make_plot.py](https://github.com/topel-research-group/Bamboozle/blob/master/vilmas_pipeline/scripts/make_plot.py) uses [Highcharts](https://www.highcharts.com/) to make an interactive plot of a selected contig. This script takes the csv file from either ANGSD or VCFtools and plots the specified contig. A printed example is shown [here](https://github.com/topel-research-group/Bamboozle/wiki/Examples).  
___   

|Program/Tool|Using|Version|Command/Script|
|---|---|---|---|
|**Bowtie2**|bowtie2-build <br/> bowtie2|Bowtie2/v2.3.3.1|`bowtie2-build [SKELETONEMA_REFERENCE_GENOME] [BASE]` <br/> `bowtie2 -p [THREADS] --no-unal --very-sensitive –x base -1 [FILE1] -2 [FILE2]  -S [SAM_FILE]`|
|**SAMtools**|samtools view <br/> samtools sort <br/> samtools index|SAMtools/v1.9| `samtools view -@ [THREADS] -Sb [SAM_FILE] > [BAMFILE]` <br/> `samtools sort -@ [THREADS] [BAM_FILE] –o [SORT_BAM_OUT]` <br/> `samtools index [SORTED_BAM_OUT][SORTED_BAM_BAI]`|
|**BCFtools**|mpileup<br/>call<br/>filter|BCFtools/v1.9|<code>bcftools mpileup --threads [THREADS] -Ou -f [REF] [SORTED_BAM_FILE] &#124; bcftools call --threads [THREADS] -Ou -mv &#124; bcftools filter -s LowQual -e 'QUAL<20' -Oz -o [OUTPUT-FILE]</code>| 
|**SnpEff**|Annotation|snpEff/v.4.3t|`snpEff [OPTIONS] [BCFTOOLS_OUTPUT] > [SNPEFF_OUTPUT]`|
|**SnpSift**|Filtering|snpEff/v.4.3t|`java -jar /usr/local/packages/snpEff/SnpSift.jar extractFields -e "." -s "," [SNPEFF_OUTPUT] CHROM POS "EFF[*].GENE" REF ALT QUAL DP AF "EFF[*].EFFECT" "EFF[*].AA" "EFF[*].FUNCLASS" > [SNPSIFT_OUTPUT]`|
|**GFF parser**|Bedtools <br/> gffutils|Bedtools2/v2.27.1 <br/> gffutils/v0.9|`vilmas_pipeline.py`<br/>`angsd_fst.py`|	
|**Plots**|matplotlib.pyplot <br/> Highcharts|Highcharts/v6.2.0|`pandas_fst.py` <br/> `make_plot.py`|	
|**ANGSD**|FST analysis|angsd/v0.918|`angsd_fst.py`|	
|**VCFtools**|FST analysis|VCFtools/v0.1.13|`vcftools_fst.py`|	