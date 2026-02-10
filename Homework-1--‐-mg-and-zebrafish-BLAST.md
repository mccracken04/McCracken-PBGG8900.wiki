# Shell Script for Blast vs. Diamond Exercise

**Create .sh file**
```
vim blast.sh 
```

**Inside blast.sh**

```
#Use 'i' to insert (edit) the .sh file in vim

#!/bin/bash
echo "=== START ==="
date
echo "Host: $(hostname)"
echo "Workdir: $(pwd)"

module purge
module load BLAST+/2.14.1-gompi-2023a
module load DIAMOND/2.1.15-GCC-13.3.0

echo "Modules:"
module list

echo "Input files:"
ls -lh zebrafish.1.protein.faa mgProteome.fasta

echo "=== makeblastdb ==="
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafish_db -parse_seqids

echo "=== blastp ==="
blastp -query mgProteome.fasta -db zebrafish_db \
  -out mg_vs_zfish.blastp.tsv -outfmt 6 -evalue 1e-5 \
  -num_threads "$SLURM_CPUS_PER_TASK"

echo "=== diamond makedb ==="
diamond makedb --in zebrafish.1.protein.faa -d zebrafish_dmnd

echo "=== diamond blastp ==="
diamond blastp --query mgProteome.fasta --db zebrafish_dmnd \
  --out mg_vs_zfish.diamond.tsv --outfmt 6 --evalue 1e-5 \
  --threads "$SLURM_CPUS_PER_TASK"


echo "=== summaries ==="
echo "BLAST hits:"; wc -l mg_vs_zfish.blastp.tsv
echo "DIAMOND hits:"; wc -l mg_vs_zfish.diamond.tsv
echo "Unique mg proteins with hits (BLAST):"; cut -f1 mg_vs_zfish.blastp.tsv | sort -u | wc -l
echo "Unique mg proteins with hits (DIAMOND):"; cut -f1 mg_vs_zfish.diamond.tsv | sort -u | wc -l

echo "=== END ==="
date

#Hit esc then use :wq to quit and save in vim
```

**Run the script**
This will return mg_vs_zfish.blastp.tsv and mg_vs_zfish.diamond.tsv 

