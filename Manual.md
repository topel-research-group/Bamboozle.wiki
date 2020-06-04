## Manuals    
* [Bamboozle](#Bamboozle)  
* [angsd_fst](#angsd_fst)  
* [vcftools_fst](#vcftools_fst)  
* [make_plot](#make_plot)  
* [make_plot_wholefile_3col](#make_plot_wholefile_3col)  
* [pandas_fst_plot](#pandas_fst_plot)  
* [SVCaller](#SVCaller)
## Bamboozle  

### Usage  
**bamboozle.py** [--ref REF] [--forward FASTQ FILE] [--reverse FASTQ FILE] [--bamfile BAMFILE] [--sortbam SORTED BAMFILE] [--gff GFF] [--feature FEATURE] [--contigsizes FILE] [-t THREADS] [--snpeff] [--snpsift] [--clean] [--done] [--coverage] [--consensus] [--zero] [--deletion1] [--deletion2] [--deletion3] [--deletionx] [--homohetero] [--median] [--long_coverage] [--complex] [--simple] [--contig CONTIG] [--threshold [THRESHOLD]] [--range RANGE] [--mutations MUTATIONS] [--exons EXONS] [--limits LIMITS LIMITS] [--verbose]  

### Description  
A pipeline that performs bioinformatic analysis including SNP calling, effect prediction, GFF parsing and BAM parsing of FASTQ or BAM files.  

### Optional arguments:
```
-h/--help                   Show help message and exit.  

-f/--ref <FASTA FILE>       Reference file in FASTA format, required.  

-F/--forward <FASTQ FILE>   Path to forward FASTQ file/files.   
 
-R/--reverse <FASTQ FILE>   Path to reverse FASTQ file/files.  

-b/--bamfile <BAMFILE>      Path to BAM file.  

--sortbam <SORTED BAMFILE>  Path to sorted BAM file. The program assumes that the file 
                            name include "*sorted.bam". If used, the program skips 
                            the sorting step and jumps to BCFtools for SNPcalling. Or 
                            input to bamparser.

--gff <GFF>                 GFF file.  

--feature <string>          Name of feature for GFF parser, e.g. --feature exon.  

--contigsizes <FILE>        The chrom/contig sizes file should be tab delimited and 
                            structured as follows: <chromName><TAB><chromSize>  
 
-t/--threads <int>          Number of threads. 

-e/--snpeff <argument>      Input options for SnpEff, without the '-' before, if the flag 
                            is used but no argument is given the program will 
                            run SnpEff without any options. Otherwise (flag not used): -
                            no-downstream -no-upstream -no-intron -no-intergenic -classic. 
                            See manual for SnpEff for options.

-s/--snpsift                Run SnpSift, gives a summary of SnpEff results in text format.  
 
-r/--clean                  Removes the SAM and BAM files but leaves the sorted BAM files.  

-p/--done                   Add an empty file to mark the directory as done.  


Bamparser:

--coverage                  Print a statistic for what percentage of bases in an
                            assembly have >=Nx coverage

--consensus                 Extract the consensus sequence of aligned reads from a
                            specific region of the reference sequence (WIP)

--zero                      Find areas of zero coverage and print the reference
                            sequence, along with a GC percentage

--deletion1                 Find deletions

--deletion2                 Find deletion events

--deletion3                 Find frameshift deletion events

--deletionx                 Find deletions occurring within exons

--homohetero                Attempt to determine whether a deletion is homozygous
                            or heterozygous

--median                    Find regions differing from contig median by +/- 50%,
                            or just contig medians

--long_coverage             Find the longest region between given coverage limits
                            for a given contig

--complex                   Print full bed output for median

--simple                    Print median coverage only for median

-c CONTIG, --contig CONTIG  Gives per-contig coverage stats
  
-d [THRESHOLD], --threshold [THRESHOLD]
                            Threshold for calculating coverage percentage; default
                            20
  
-a RANGE, --range RANGE     somethingsomsing
  
-m MUTATIONS, --mutations MUTATIONS
                            List of mutation events; currently requires output
                            from bamboozle deletion function
  
-x EXONS, --exons EXONS
                            Bed file containing exon coordinates (0-based); -m
                            also required
  
-l LIMITS LIMITS, --limits LIMITS LIMITS
                            Specify lower and upper limits for long_coverage
                            function; two arguments required
  
-v, --verbose               Be more verbose


BarcodeSearch:

--barcode             Search the input (sorted) BAM files for suitable
                      barcode regions
--window_size WINDOW_SIZE
                      Window size for barcode search
--primer_size PRIMER_SIZE
                      Desired size of conserved regions at beginning and end
                      of barcode
-o OUTFILE, --outfile OUTFILE
                      Output filename

SVCaller:
  --lof                 Run loss-of-function pipeline
  -GFF REFERENCE_GFF, --reference_gff REFERENCE_GFF
                        Reference GFF with gene models for the reference
                        genome
  -M MASKING, --masking MASKING
                        Masks found SVs by subtracting SVs found for e.g.
                        additional reads used to correct an assembly
``` 

## Utility scripts  
Additional scripts to the pipeline that can be used to calculate Fst and plot the results.  

## angsd_fst    

### Usage  
**angsd_fst.py** [--pop1 POP1] [--pop2 POP2] [--ref REFERENCE] [--gff GFF] [--feature FEATURE] [--window WINDOWSIZE] [--step STEPSIZE] [--clean]  

### Description  
Fst statistics using BAM file from the SAMtools step as input. Uses genotype likelihoods to calculate Fst values, preferred if coverage is low or medium.     

### Optional arguments:
```
-h/--help                 Show help message and exit.

-1/--pop1 <DIRECTORY>     Path to population 1 input directory.

-2/--pop2 <DIRECTORY>     Path to population 2 input directory.

-f/--ref <FASTA FILE>     Reference file in FASTA format, required.

--gff <GFF>               GFF file.  

--feature <string>        Name of feature for GFF parser, e.g. --feature exon.  

-w/--window <int>         Size of window.

-s/--step <int>           Size of step.

-c/--clean                Remove tmp files.
``` 
## vcftools_fst    

### Usage  
**vcftools_fst.py** [--pop1 POP1] [--pop2 POP2] [--feature] [-w WINDOW] [-s STEP] [--clean] 

### Description  
Fst statistics using VCFtools **--weir-fst-pop** takes vcf files from the SnpEff step as input.   
 
### Optional arguments:
```
-h/--help                 Show help message and exit.

-1/--pop1 <DIRECTORY>     Path to population 1 input directory.

-2/--pop2 <DIRECTORY>     Path to population 2 input directory.

--feature <string>        Name of GFF feature if GFF parser was used in previous 
                          step and you want to specifically calculate 
                          Fst on the parsed vcf files.  

-w/--window <int>         Size of window.  

-s/--step <int>           Size of step.  

-c/--clean                Remove tmp files.
``` 
## make_plot  

### Usage  
**make_plot.py** [--inputfile INPUTFILE] [--grep CONTIGNAME]  

### Description  
Makes an interactive plot of either the ANGSD csv results or the VCFtools csv results by specifying the contig you want to plot. Outputs a html file.  

### Optional arguments:
```
-h/--help                 Show help message and exit.    
                                  
-i/--inputfile <CSV>      Path to csv input file.      
                                    
-g/--grep <string>        Name of contig name (in quotation marks) that you want to plot.
``` 

## make_plot_wholefile_3col  

### Usage  
**make_plot_wholefile_3col.py** [--inputfile INPUTFILE] [--yaxis COLUMNNAME]  

### Description  
This script makes a highcharts plot of the file provided.
The input file should be a csv file with headers "CHROM,POS,VALUE"
If the file is big use the `make_plot.py` utility script instead 
by using the same input file but only plotting a selected contig.  
Or big files can be plotted using the `pandas_fst_plot.py` (a non-interactive plot). 

### Optional arguments:
```
-h/--help                 Show help message and exit.    
                                  
-i/--inputfile <CSV>      Path to csv input file.      
                                    
-y/--yaxis <COLUMNNAME>   Name of the column in the csv file that will be the values in the
                          y axis in the plot.  
``` 

### pandas_fst_plot  
 
### Usage  
**pandas_fst_plot.py** [--inputfile INPUTFILE] [--yaxis COLUMNNAME]  

### Description  
Makes a plot using pandas and matplotlib.pyplot. 
Input file should be csv with headers:
CHROM,POS,VALUE

### Optional arguments:   
```
-h/--help                 Show help message and exit.    
                                  
-i/--inputfile <CSV>      Path to csv input file.      

-y/--yaxis <COLUMNNAME>   Name of the column in the csv file that will be the values in the
                          y axis in the plot.  
```    

### SVCaller
**HERE GOES ALL THE FANCY INFO ON SVCALLER**
