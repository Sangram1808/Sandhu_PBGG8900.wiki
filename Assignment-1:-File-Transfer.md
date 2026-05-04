1. Download the files using link given in computer.
```
https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing

```
```
 https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing
```
2. Transfer the file from computer to gacrc by using command.
```
scp ./Fasta_1.txt.txt ss11394@txfer.gacrc.uga.edu:/scratch/ss11394/Exercise_1

```
```
scp ./Fasta_2.txt.txt ss11394@txfer.gacrc.uga.edu:/scratch/ss11394/Exercise_1
```
3. Create a nano script for counting fasta sequence present in the files.
```
nano script.sh
```
```
grep -c ">" /scratch/ss11394/Exercise_1/Fasta_1.txt.txt

```
4. Run this command to get the result.
```
bash script.sh
```
5. Result will come.
Output for 1st File is 11.
6. Same commands for other file.
Output for second file is 4.