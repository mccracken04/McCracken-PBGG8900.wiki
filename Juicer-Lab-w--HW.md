```
mkdir Juicer
cd Juicer/

# Primary
mkdir Primary
cd Primary

mkdir references #HAS TO BE LOWERCASE OR PROGRAM GETS MAD
cd references/
cp </pwd/Hifiasm_output.bp.p_ctg.fasta> .

ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.p_ctg.fasta
cd ..

mkdir restriction_sites
cd restriction_sites/
ml Python/3.12.3-GCCcore-13.3.0
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.p_ctg ../references/Hifiasm_output.bp.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.p_ctg_DpnII.txt > Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes
cd ..

mkdir fastq
cd fastq/
cp /path_to/subset_SRR29288224_R1.fastq .
cp /path_to/subset_SRR29288224_R2.fastq .
cd ..

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.txt
```

**Output files are in my aligned directory**

## Homework

Use awk to convert into fasta files 

```
awk '/^S/{print ">"$2; print $3}' Hifiasm_output.bp.hap1.p_ctg.gfa > Hifiasm_output.bp.hap1.p_ctg.fasta
awk '/^S/{print ">"$2; print $3}' Hifiasm_output.bp.hap2.p_ctg.gfa > Hifiasm_output.bp.hap2.p_ctg.fasta
```

Run what I did earlier, but on the Hap1/2 fasta files

```
# Make enzymes DpnII

mkdir restriction_sites
cd restriction_sites/
ml Python/3.12.3-GCCcore-13.3.0
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py \
    DpnII \
    Hifiasm_output.bp.hap1.p_ctg \
    Hifiasm_output.bp.hap1.p_ctg.fasta

awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.hap1.p_ctg_DpnII.txt > \
    Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes

#Same for Hap2
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py \
    DpnII \
    Hifiasm_output.bp.hap2.p_ctg \
    Hifiasm_output.bp.hap2.p_ctg.fasta

awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.hap2.p_ctg_DpnII.txt > \
    Hifiasm_output.bp.hap2.p_ctg_DpnII.chrom.sizes

#BE SURE TO RUN BWA TO INDEX FIRST! THEN RUN .SH FILE!!!
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.hap1.p_ctg.fasta
bwa index Hifiasm_output.bp.hap2.p_ctg.fasta
```

# .SH File
```
juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/HHifiasm_output.bp.hap1.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.hap1.p_ctg_DpnII.txt

#Same for hap2 
juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/HHifiasm_output.bp.hap2.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.hap2.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.hap2.p_ctg_DpnII.txt
```
