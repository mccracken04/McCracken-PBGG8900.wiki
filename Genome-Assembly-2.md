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

#Without Hi-C data - 50m = 50Mb
ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m subset_SRR29286022.fastq

#With Hi-C data
ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1 subset_HiC_R1.fastq.gz --h2 subset_HiC_R2.fastq.gz subset_SRR29286022.fastq
```