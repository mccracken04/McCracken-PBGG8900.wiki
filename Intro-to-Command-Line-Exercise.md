## Code for Intro to Command Line

```
cd /scratch/tm31024
```
**Creating a new directory, then entering, and checking contents**

```
mkdir Commandline_lab

cd Commandline_lab

ls -l Commandline_lab
```

**Creating text file**

```
vim text_1.txt
#Inside
Welcome to Emerging Topics Spring 2026
[esc] :wq
```
**Give new name**

```
mv text_1.txt Myfile_1.txt
```

**Export file**

```
scp tm31024@txfer.gacrc.uga.edu:/scratch/tm31024/Commandline_lab/Myfile_1.txt \
/Users/trentmccracken/Desktop/Spring2026UGAMasters/PBGG8900/ 
```

**Delete file**

```
rm Myfile_1.txt
```

**Importing file & Giving permissions**

```
cp /work/pbgg8900/instructor_data/mgGenes.txt .

chmod777 mgGenes.txt
```

**Look into txt file**

```
less mgGenes.txt
```

dTotal # of genes: 525
Positive strands: 299 ->  head
Negative strands: 227 ->  tail
The data set mixes CDs and RNAs
First 10 -> head use -n if I want to look at more than 10 
MG_001  686     1828    +       dnaN
MG_002  1828    2760    +       
MG_003  2845    4797    +       gyrB
MG_004  4812    7322    +       gyrA
MG_005  7294    8547    +       serS
MG_006  8551    9183    +       tmk
MG_007  9156    9920    +       
MG_008  9923    11251   +       
MG_009  11251   12039   +       
MG_010  12068   12724   +       

Last 10 -> tail use -n if I want to look at more than 10
MG_462  566186  567640  -       gltX
MG_463  567627  568406  -       
MG_464  568399  569556  -       
MG_465  569528  569914  -       rnpA
MG_466  569883  570029  -       rpL34
MG_467  570055  570990  -       
MG_468  570994  576345  -       
MG_526  576351  577205  -       
MG_469  577268  578581  -       
MG_470  579224  580033  -  

wc and grep works to count data 
grep "MG" mgGenes.txt | wc -l -> 525 genes

in vi to edit use “i” then to save and exit hit esc then “:wq”

MG_228	274653	275135	+	dhfR
To print the 250th line use 
sed -n "250p" mgGenes.txt
if I want it to be in a new file use > newfile.txt
To create a new file use ‘touch’ -> touch newfile.txt
