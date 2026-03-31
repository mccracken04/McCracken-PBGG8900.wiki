## Create New Folder

```
mkdir 3D-DNA
cd 3D-DNA
```

## Link Fasta and Juicer Output (Hifiasm data)
```
ln -s Path_to/Juicer/aligned/merged_nodups.txt .
ln -s Path_to/Juicer/references/*fasta .
```

## Run 3D-DNA
```
ml 3D-DNA/201008-foss-2023a-Python-2.7.18


#!/bin/bash
#SBATCH --job-name=3D-DNARun
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=40G
#SBATCH --time=06:00:00
#SBATCH --output=3D_%j.out
#SBATCH --error=3D_%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu
run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt


## Download Final .hic and .assembly files for Juicebox
Juicebox Documentation
```

## Save the new assembly (FASTA Format) after the Juicebox correction and run 3D-DNA again for updated assemblies.

# Accessing Completeness BUSCO
```
mkdir Busco
cd Busco
```

## Symbolically link the fasta file to the current directory
```
mv <path to file.fasta> .
```

## Run BUSCO (Submit Batch Job)
```
ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```
## Looking at Haps!!!

```

```