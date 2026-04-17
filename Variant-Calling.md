1. First download SRA file.
2. Before downloading, first load module SRA.
``` 
module spider SRA
```
```
module load SRA-Toolkit/3.2.0-gompi-2024a
```
```
prefetch SRR7774171
```
```
cd SRR7774171
```
```
fasterq-dump --split-files SRR7774171.sra
```
3. After this, I have two files SRR7774171_1.fq and SRR7774171_2.fq
4. Now load module for fastqc.
```
ml spider Fastqc
```
```
module load FastQC/0.12.1-Java-11
```
5. Make a script for Fastqc
```
nano Fastqc_script.sh
```


