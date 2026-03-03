**Making two new directories**

```
mkdir LongQC Jellyfish
```

**Going to interactive node**

```
interact -c 4 --mem=40g
```

**Copy subset datasets from the instructor's folder**

```
singularity exec /apps/singularity-images/longqc_1.2.1.sif longQC.py sampleqc -x pb-sequel -o longqc_output subset_SRR29286022.fastq
```

**Jellyfish Data Sets**

```
ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```

**Run LongQC on Pacbio data**

```
#COME BACK TO THIS
```

**Run Jellyfish on Illumina**

```
#Make .sh 

vim jellyfishreads.sh

#inside

#!/bin/bash
#SBATCH --job-name=jellyread
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=10G
#SBATCH --time=02:00:00
#SBATCH --output=jellyread%j.out
#SBATCH --error=jellyread%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu


ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```

**Export Histo**

```
 scp tm31024@txfer.gacrc.uga.edu:/scratch/tm31024/CherokeeRose/CRosereads.histo \
/Users/trentmccracken/Desktop/Spring2026UGAMasters/PBGG8900/
```

**Plug into GenomeScope**

http://genomescope.org/analysis.php?code=fKMDoeHswmxJA32ajXHX