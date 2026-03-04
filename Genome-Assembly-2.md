**Make Folder for Data Set**

```
#This keeps navigation easy and terminal clean
mkdir Raw_Data, Analysis, Results

#Two different types of Raw Data
mkdir Pacbio_Hifi_Data
mkdir HiC_Data

```

**Copy Data into Respective Folders**

```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/subset_SRR29286022.fastq .
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .
```

**Inside HiC_Data make individual files so you know what is in them in the Raw data and analysis directory**

```
mkdir 01_Hifiasm #In raw data folder
mkdir 01_Hifiasm_Results #In Results folder
```

**Soft Link Data into Working Directory**

Making this so that we do not have to copy lots of data between folders
```
#Command to softlink is ln -s
/scratch/tm31024/CherokeeRose_Genome_Assembly/Raw_Data/Pacbio_Hifi_Data #Path to raw data
#Cd into Analysis folder
ln -s /scratch/tm31024/CherokeeRose_Genome_Assembly/Raw_Data/Pacbio_Hifi_Data/ .
```

**Run Hifiasm without Hi-C data**

```
#Make a batch script
vim NoHiC.sh
vim YesHiC.sh

#!/bin/bash
#SBATCH --job-name=WithoutHiC
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=40G
#SBATCH --time=02:00:00
#SBATCH --output=WithoutHiC%j.out
#SBATCH --error=WithoutHiC%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu


ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m subset_SRR29286022.fastq

#Soft linking allows me to use the .fastq file in this script without linking the whole pwd to the correct directory!!

#Without Hi-C data - 50m = 50Mb
ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m subset_SRR29286022.fastq


#With Hi-C data
ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1 subset_HiC_R1.fastq.gz --h2 subset_HiC_R2.fastq.gz subset_SRR29286022.fastq
```

** Convert the .gfa file to FASTA file**

```
#awk is saying wherever you see the prefix to cut it out and make a fasta file

awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta
```
**Once we have the .fasta file, we need to see the assembly statistics!**

```
#bbmap is the easiest for this
#create a batch script for this!
vim bbmap.sh

#!/bin/bash
#SBATCH --job-name=WithoutHiC
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=10G
#SBATCH --time=02:00:00
#SBATCH --output=WithoutHiC%j.out
#SBATCH --error=WithoutHiC%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output.bp.p_ctg.fasta > Hifiasm_output.bp.p_ctg.stats.txt
```

**Output from .txt file**

A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.2999  0.1994  0.1987  0.3020  0.0000  0.0000  0.0000  0.3981  0.0331

Main genome scaffold total:             36
Main genome contig total:               36
Main genome scaffold sequence total:    1.935 Mb
Main genome contig sequence total:      1.935 Mb        0.000% gap
Main genome scaffold N/L50:             12/49.088 Kbp
Main genome contig N/L50:               12/49.088 Kbp
Main genome scaffold N/L90:             30/35.916 Kbp
Main genome contig N/L90:               30/35.916 Kbp
Max scaffold length:                    299.379 Kbp
Max contig length:                      299.379 Kbp
Number of scaffolds > 50 KB:            11
% main genome in scaffolds > 50 KB:     49.78%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig  
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                     36              36       1,934,956       1,934,956   100.00%
 25 Kbp                     36              36       1,934,956       1,934,956   100.00%
 50 Kbp                     11              11         963,231         963,231   100.00%
100 Kbp                      2               2         432,666         432,666   100.00%
250 Kbp                      1               1         299,379         299,379   1
