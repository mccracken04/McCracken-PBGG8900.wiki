# Code for Cherokee Rose Genomescope HW

**Copy Illumina Data from Instructor Files**

```
cp *.fastq /scratch/tm31024/CherokeeRose
```

**Create .sh File to Run a Batch Job**

```
vim CRoseJellyfish.sh
```

*Inside .sh File*

```
#!/bin/bash
#SBATCH --job-name=CRoseJellyread
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=10G
#SBATCH --time=02:00:00
#SBATCH --output=CRosejellyread%j.out
#SBATCH --error=CRosejellyread%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu
#SBATCH --chdir=/scratch/tm31024/CherokeeRose

ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o CRosereads.jf
jellyfish histo CRosereads.jf > CRosereads.histo

```

**Run Batch Job**

```
sbatch CRoseJellyfish.sh
```

**Extract .histo file to Local Computer**

```
scp tm31024@txfer.gacrc.uga.edu:/scratch/tm31024/CherokeeRose/CRosereads.histo \
/Users/trentmccracken/Desktop/Spring2026UGAMasters/PBGG8900/
```

**Plug into Genomescope!**

http://genomescope.org/analysis.php?code=UQRkCQMwykGG6EoB966P