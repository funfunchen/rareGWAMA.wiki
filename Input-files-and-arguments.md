------------------------------------------------------
### TIPs
:point_right: **All the score statistics files and imputation quality files should be tabix indexed.**      
Say if you have such files: `study1.gz(score statistics files), study2.gz, study1.R2.gz(imputation quality files), study2.R2.gz`in your folder, and already added **tabix** to your `$PATH` environment variable, you could use:   

```for file in study*;do g=`zcat $file | head -200 | grep -n CHROM | cut -f1 -d":"`; tabix -f -S $g -s 1 -b 2 -e 2 $file; done```

to tabix each file.

------------------------------------------------------


- [Input files and arguments](#input-files)
    - [Score statistic files files (Summary statistics)](#Score-statistics-files)
    - [Imputation quality files](#Imputation-quality-files)
    - [VCF reference files](#vcf-reference-files)
    - [Annotation files](#annotation-files)
    - [Ancestry files](#ancestry-files)

## Input files and arguments <a name="input-files"></a> 

### Score statistics files:  
If you use <sup>[1](#myfootnote1)</sup> [RVTESTS](https://github.com/zhanxw/rvtests), the output is ready to go:
```
CHROM   POS     REF     ALT     N_INFORMATIVE   AF      INFORMATIVE_ALT_AC      CALL_RATE       HWE_PVALUE      N_REF   N_HET   N_ALT   U_STAT  SQRT_V_STAT     ALT_EFFSIZE     PVALUE
1       10177   A       AC      2352    0.5     2352    1       0       0       2352    0       1.67496 2.51553 0.264695        0.505508
1       10235   T       TA      2352    0       0       1       1       2352    0       0       -0.108472       0.207841        -2.51104        0.601742
1       10352   T       TA      2352    0.5     2352    1       0       0       2352    0       0.665562        2.61389 0.0974122       0.799013
1       10539   C       A       2352    0       0       1       1       2352    0       0       -0.00020902     0.0626305       -0.0532862      0.997337
```

### Imputation quality files:
An example file has the following format:  
```
CHROM   POS     REF     ALT     Rsq
1       10177   A       AC      0.00581
1       10235   T       TA      0.00396
1       10352   T       TA      0.00608
1       10539   C       A       0.00154
1       10616   CCGCCGTTGCAAAGGCGCGCCG  C       0.02085
1       10642   G       A       0.00013reference allele
```
There are five columns, which are `Chromosome #`, `Position`, `Reference allele`, `Alternative allele` and `R square quality`. The higher of `R square quality`(the 5th column) value, the better of the genotype imputation quality.


### VCF reference files: <a name="vcf-reference-files"></a>
The file names of the reference panel file.  
You could download the files from **1000 Genomes Project**: <ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502>.   
Also, you could subset the ranges you want by using **tabix**, with command looks like:   

`tabix -h ALL.2of4intersection.20100804.genotypes.vcf.gz 2:39967768-39967768`   

For more details, please see: [How do I get a sub-section of a VCF file?](http://www.internationalgenome.org/faq/how-do-i-get-sub-section-vcf-file/);

### Annotation files: <a name="annotation-files"></a>
```
       chrom      pos ref alt         af          anno    gene
112207     1 32247432   G   A 0.03425920 Nonsynonymous FAM167B
112208     1 32247598   A   G 0.07993410          Exon FAM167B
112209     1 32247709   G   T 0.00645166        Intron FAM167B
112210     1 32248405   G   C 0.00290383 Nonsynonymous FAM167B
140157     1 41479019   C   T 0.09314330          Utr3    EDN2
140158     1 41479369   C   T 0.06422470          Utr3    EDN2
```

### Ancestry files: <a name="ancestry-files"></a>
1. ref.ancestry. 

You should have a original file (i.e. `ref.ancestry.ori`) as:
```
head(ref.ancestry.ori)
        fid ancestry study
1 samp1      HIM  HCHS
2 samp2      HIM  HCHS
3 samp3      HIM  HCHS
4 samp4      HIM  HCHS
5 samp5      HIM  HCHS
6 samp6      HIM  HCHS
```
Then, you use:
`ref.ancestry <- cbind(ref.ancestry.ori[,1], paste(ref.ancestry.ori[,2], ref.ancestry.ori[,3], sep=","))`

So, the final format should be a *matrix*:
```
     [,1]        [,2]
[1,] "samp1" "HIM,HCHS"
[2,] "samp2" "HIM,HCHS"
[3,] "samp3" "HIM,HCHS"
[4,] "samp4" "HIM,HCHS"
[5,] "samp5" "HIM,HCHS"
[6,] "samp6" "HIM,HCHS"
```

2. study.ancestry.  

Just a vector, as
```
[1] "AACAC" "AMISH" "ARIC"  "BAGS"  "CFS"   "CHS"
```
