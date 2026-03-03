**Running multiqc on last week's data**

```
cd scratch/tm31024/SeqQClab
multiqc/1.28
multiqc *.fastq
```

**Exporting .html file to local computer**

```
scp tm31024@txfer.gacrc.uga.edu:/scratch/tm31024/SeqQClab/multiqc_report.html \
/Users/trentmccracken/Desktop/Spring2026UGAMasters/PBGG8900/
```

**Extract Rose data from NCBI**

```
vim rose_data.txt

#Inside txt file

SRR29288224
SRR29286067
SRR29286022
[esc] :wq

#Tells us which SRR we want from NCBI database

#Create shell script to grab the data

vim downloadscipt.sh

#Inside sh file

#!/bin/bash
#SBATCH --job-name=blast
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=10G
#SBATCH --time=02:00:00
#SBATCH --output=blast%j.out
#SBATCH --error=blast%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu


ml SRA-Toolkit/3.2.0-gompi-2024a
prefetch --option-file rose_data.txt
```
**Execute download**

```
sbatch downloadscript.sh
```

Files were too large to download at the time so not able to run QC on them. 