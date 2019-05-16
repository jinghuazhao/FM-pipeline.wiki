Regions as given at https://bitbucket.org/nygcresearch/ldetect-data are used to generate population-specific data as shown in 1KG/LD-blocks for European population.

Secction LDetect from [software-notes](https://github.com/jinghuazhao/software-notes) association analysis shows how a region tag is added to the population-specific bed files.
```bash
if [ $clumping -eq 1 ]; then
   awk "NR>1{gsub(/chr/,"",$1);print}" $FM_location/1KG/EUR.bed > rlist-EURLD
fi
```
so the regions are defined and we proceed with
```bash
plink-1.9 --bfile $f \
          --clump $rt.tab --clump-range rlist-EURLD --clump-range-border 250 \
          --clump-snp-field snpid \
          --clump-field P \
          --clump-p1 5e-8 --clump-p2 0.01 --clump-r2 0 \
          --mac 50 \
          --out $f
```
However, it is more involved with GCTA since it only works on a single region. 

We present a computationally efficient algorithms as follows,
1. tag GWAS sumstats by AILD blocks;
2. form trait-region pairs containing genomewide significant signals.
3. extract lists of variants for each AILD region from the LD reference panel. This is feasible since they only use small storage space.
4. Conduct analysis for each trait-region pairs.

Note that step 3 is independent of steps 1 and 2, the results of which could be useful for any trait using the same LD reference panel. Steps 1 and 2 actually enable fast analysis involving both PLINK and GCTA while do away with uncertainty in specification of slide windows.
