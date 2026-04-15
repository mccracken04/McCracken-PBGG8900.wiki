## Let's talk software

**Sabre** - demultiplex your samples

**FastQC** - Examine read quality metrics

**Cutadapt** - Trim adapters and low-quality bases from reads

**BWA** - Algin DNA reads to a reference genome

**Samtools** - Manipulates SAM/BAM, alignment viewer

**IGV** - Alignment viewer (GUI)

**GATK** - Identify sequence variation in germline DNA data

**Picard** - Manipulate VCF format files

**SnpEFF** - Annotate sequence variation and predict functional impact

**Stacks** - call variants for samples w/o a reference genome


Look for the barcode files in the demultiplex step (not running this in this course)

### When storing samples for a long time, store the original multiplex samples that they send because this is the smallest compressed sample - STORE THE BARCODE DATA WITH IT!!!

The -a and -A in the cutadapt are a universal primer sequence, -q is trimming bases from 5' and 3', -m is the PHRED score, -o is trimmed R1, -p is trimmed R2 

Have to trim based on FastQC results 

# Use SRA toolkit to grab my SRR number from NCBI

```
ml SRA-Toolkit/3.2.0-gompi-2024a

prefetch SRR7774164

cd SRR7774164/

vim srrfasterq.sh

fasterq-dump --split-files SRR7774164.sra

vim srrfastq.sh

#!/bin/bash
#SBATCH --job-name=SRR7774164_1_2_fastq
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=10G
#SBATCH --time=02:00:00
#SBATCH --output=SRR777_1_2%j.out
#SBATCH --error=SRR777_1_2%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu


ml FastQC/0.12.1-Java-11
ml Java/17.0.6
ml SRA-Toolkit/3.2.0-gompi-2024a
interact
fastqc –o results_1  SRR7774164_1.fastq
fastqc –o results_2  SRR7774164_2.fastq
```

## Download .html file to see fastqc results to determine how much we cut using Cutadapt

```
#cut adapt script

#!/bin/bash
#SBATCH --job-name=SRR7774164_cutadapt
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=10G
#SBATCH --time=02:00:00
#SBATCH --output=SRR7774164cutadapt%j.out
#SBATCH --error=SRR7774164cutadapt%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu


cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 20,20 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7776164_1.fastq SRR7776164_2.fastq
```

Upload the cut adapt to hw file /work/pbgg8900/myid

Download Theobrome cacao genome for variant calling

# Index and Read Align

```
#!/bin/bash
#SBATCH --job-name=alignment
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=40G
#SBATCH --time=05:00:00
#SBATCH --output=readalign%j.out
#SBATCH --error=readalign%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu

bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | samtools view -bSh -o SRR7774156_sorted.bam
```

## Turning BAM into SAM

```
samtools view -h SRR7774156_sorted.bam > SRR7774156_sorted.sam
```

## % of Reads Mapped

```
samtools flagstat SRR7774156_sorted.bam
```
37652063 + 0 in total (QC-passed reads + QC-failed reads)
14174099 + 0 mapped (37.64% : N/A)

**37.64% of reads mapped**

Lab steps from Wednesday did not save come back and trace back steps


## Step 13 Calling Variants

putting both into a .sh file
filtering SNPs and INDELs

```
#!/bin/bash
#SBATCH --job-name=Variants
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=40G
#SBATCH --time=05:00:00
#SBATCH --output=variant%j.out
#SBATCH --error=variant%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu

gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type SNP \
        -O Final_SRR7774156_SNP_raw.vcf


gatk SelectVariants \
        -R Tcacao_523_v2.Chrom.0.fa \
        -V Final_SRR7774156_Variant_raw.vcf \
        -select-type INDEL \
        -O Final_SRR7774156_INDEL_raw.vcf
``` 

## Variant Calling Step 19

```
gatk HaplotypeCaller \
        -R Tcacao_523_v2.Chrom.0.fa \
        -I Final_SRR7774156_BR_reads.bam \
        -O Final_SRR7774156_BR_Variant_raw.g.vcf \
        -ERC GVCF
```

## Joint Genotyping: Merge VCF

```
#!/bin/bash
#SBATCH --job-name=merge
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=40G
#SBATCH --time=05:00:00
#SBATCH --output=merge%j.out
#SBATCH --error=merge%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu

ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk GenomicsDBImport --genomicsdb-workspace-path my_database --intervals Chromosome_1 --intervals Chromosome_2 --intervals Chromosome_3 --intervals Chromosome_4 --intervals Chromosome_5 --intervals Chromosome_6 --intervals Chromosome_7 --intervals Chromosome_8 --intervals Chromosome_9 --intervals Chromosome_10 --variant Final_SRR7774157_BR_Variant_raw.g.vcf
```

Using BCF tools figure out how many SNPs are in the data set!
