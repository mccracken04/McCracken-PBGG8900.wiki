**Download Arabidopsis Genome**

```
wget https://www.arabidopsis.org/api/download-files/download?filePath=Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz

#Unzip
gunzip TAIR10_chr_all.fas.gz

#Rename
mv TAIR10_chr_all.fas Arabidopsis.fa
```

**Look @ Genome**

```
less Arabidopsis.fa
```

**Counting base pairs**

```
#Chromosome number
grep ">" Arabidopsis.fa | wc -l
7

grep "A" Arabidopsis.fa | wc -l
1513095

grep "T" Arabidopsis.fa | wc -l
1513076

 grep "C" Arabidopsis.fa | wc -l
1512779

grep "G" Arabidopsis.fa | wc -l
1512609

```