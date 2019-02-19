## Using the program  
# Example 1
**Input:** FASTQ files  
`vilmas_pipeline.py --ref Reference.fst --forward *R1*fastq.gz --reverse *R2*fastq.gz --snpsift --clean`  
* `--ref` Reference in FASTA format  
* `--forward` Forward reads  
* `--reverse` Reverse reads  
* `--snpsift` Creates a summary in text format using the SnpEff output
* `--clean` Removes tmp files and SAM files but keeps the sorted BAM files
### Output:  
![screen shot 2019-01-11 at 16 09 32](https://user-images.githubusercontent.com/42669709/51042175-f2e9ff80-15bb-11e9-829e-d0402868f577.png)

**Fst statistics:** ANGSD  
`angsd_fst.py --pop1 Pop_1/ --pop2 Pop_2/ --ref Reference.fst --window 5000 --step 1000 --clean`  
* `--pop1` Directory with individuals from population 1   
* `--pop2` Directory with individuals from population 2     
* `--ref` Reference in FASTA format    
* `--window` Window size    
* `--step` Step size   
* `--clean` Removes tmp files  

### Output:  
![screen shot 2019-01-11 at 13 24 49](https://user-images.githubusercontent.com/42669709/51033642-5cf6aa80-15a4-11e9-85d6-4f4587073f2e.png)

### Using make_plot.py  
**Command:**    
`make_plot.py --inputfile angsd_fst_headers.csv --grep "Sm_000000F"`  

The tooltip shows the position and Fst value when hovering over a specific column. Zoom in by clicking and then dragging over an area.  

![screen shot 2019-01-11 at 15 44 13](https://user-images.githubusercontent.com/42669709/51040468-e5327b00-15b7-11e9-82ba-ef372177cd56.png)

![screen shot 2019-01-11 at 15 44 30](https://user-images.githubusercontent.com/42669709/51040488-efed1000-15b7-11e9-9867-e3231fcffd8b.png)

![screen shot 2019-01-11 at 15 44 46](https://user-images.githubusercontent.com/42669709/51040503-f4192d80-15b7-11e9-9b4e-fc33b46d4d91.png)

# Example 2
**Input:** BAM files  
`vilmas_pipeline.py --ref Reference.fst --bamfile *.bam --clean`  
* `--ref` Reference in FASTA format  
* `--bamfile` BAM files as input, the program will skip the Bowtie2 step  
* `--clean` Removes tmp files and SAM files but keeps the sorted BAM files
 
**Fst statistics:** VCFtools  
`vcftools_fst.py --pop1 Pop_1/ --pop2 Pop_2/ --feature exon --clean`  
* `--pop1` Directory with individuals from population 1   
* `--pop2` Directory with individuals from population 2 
* `--feature` Name of GFF feature
* `--clean` Removes tmp files  

### Output:  
![screen shot 2019-01-17 at 14 31 16](https://user-images.githubusercontent.com/42669709/51322040-a04d8f00-1a64-11e9-962c-d5b37581546d.png)
 
The plot shows the Fst results when using the gff parsed output.  

**Fst statistics:** VCFtools  
`vcftools_fst.py --pop1 Pop_1/ --pop2 Pop_2/ --window 5000 --step 1000 --clean`  
* `--pop1` Directory with individuals from population 1   
* `--pop2` Directory with individuals from population 2 
* `--window` Window size    
* `--step` Step size
* `--clean` Removes tmp files  
### Output:  
![screen shot 2019-01-18 at 10 46 41](https://user-images.githubusercontent.com/42669709/51378858-62a54080-1b0e-11e9-81b0-11e454820fe7.png)  

The plot shows the Fst results when using sliding window.  
