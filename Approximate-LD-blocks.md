# Approximately independent LD blocks

We use information directly from https://bitbucket.org/nygcresearch/ldetect-data,
```bash
git clone https://bitbucket.org/nygcresearch/ldetect-data
cd ldetect-data
for pop in AFR ASN EUR
do awk '
{
  OFS="\t"
  if (NR==1) print "#chrom", "Start", "End", "Region"
  else  print $1, $2, $3, "region" NR-1
}' EUR/fourier_ls-all.bed > $pop.bed
done
```
See also LDetect from [software-notes](https://github.com/jinghuazhao/software-notes).