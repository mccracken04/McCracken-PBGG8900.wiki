**Make new directory for HiC files**

```
mkdir 02_Hifiasm_Results
#Inside my results directory /scratch/tm31024/CherokeeRose_Genome_Assembly/Results

#This will store the results so it is not hanging out in the Analysis folder
```

**Soft Link the Pacbio HiFi Data Into the Analysis Folder**

```
#Inside Analysis/ Directory
ln -s /scratch/tm31024/CherokeeRose_Genome_Assembly/Raw_Data/HiC_Data .
#Shows up light blue, which shows it is soft-linked
```

**Creating .sh script for batch job**

```
vim YesHiC.sh
```

*Inside script*

```
#!/bin/bash
#SBATCH --job-name=WithoutHiC
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=40G
#SBATCH --time=012:00:00
#SBATCH --output=With_HiC%j.out
#SBATCH --error=With_HiC%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu




ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1 subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq

[esc] :wq
```

**Execute** 

```
sbatch YesHiC.sh

#check to see if running!
sq --me
```

**Sanity check to make sure CPUs are being used (meaning script is actually running)**

```
sstat -j 11072.batch --format=JobID,AveCPU,MaxRSS
```

**Change File Name**

```
#awk is saying wherever you see the prefix to cut it out and make a fasta file
Hifiasm_output_Hi-C.hic.hap1.p_ctg.gfa
Hifiasm_output_Hi-C.hic.hap2.p_ctg.gfa

awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.hap1.p_ctg.gfa > Hifiasm_output_Hi-C.hic.hap1.p_ctg.fasta
awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.hap2.p_ctg.gfa > Hifiasm_output_Hi-C.hic.hap2.p_ctg.fasta
```

**See Assembly Stats**

```
#bbmap is the easiest for this
#create a batch script for this!
vim bbmapHiC.sh

#!/bin/bash
#SBATCH --job-name=bbmapHiC
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=10G
#SBATCH --time=02:00:00
#SBATCH --output=bbmapHiC%j.out
#SBATCH --error=bbmapHiC%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_Hi-C.hic.hap1.p_ctg.fasta > Hifiasm_output_Hi-C.hic.hap1.p_ctg.stats.txt
stats.sh Hifiasm_output_Hi-C.hic.hap2.p_ctg.fasta > Hifiasm_output_Hi-C.hic.hap2.p_ctg.stats.txt
```

### Output from Hap 1 txt

<img width="653" height="380" alt="Screenshot 2026-03-05 at 1 57 20 PM" src="https://github.com/user-attachments/assets/e3133ede-c41a-4772-bbca-71e396839f17" />


### Output from Hap2 txt

<img width="641" height="375" alt="Screenshot 2026-03-05 at 1 58 15 PM" src="https://github.com/user-attachments/assets/f87c5c3e-9594-4782-bd26-181ec7611c21" />

