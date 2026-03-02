# Script and Answers for Exercise 1

**New Directory in Folder**
```
mkdir Exercise_1
```

**Transfer Fasta 1/2 Files from Local to Cluster**

```
scp /path/to/local/file/ myuser123@txfer.gacrc.uga.edu:/scratch/tm31024/Exercise_1/ .
```

**Create File**
```
vim script.sh
```

**Edit script.sh File to Run Counts**
```
vim script.sh
```
**Creating a Command to Count Fasta Sequences in script.sh**
Inside vim, use 'i' to insert (edit)
```
#!/bin/bash
grep ">" Fasta_1.txt.txt Fasta_2.txt.txt | wc -l
```
When finished, use 'esc' to stop editing, then use ':wq' to save and quit

**Run Script**
```
bash script.sh
```

**Final Count**

$$Fasta_1 =  11$$
$$Fasta_2 = 4$$
