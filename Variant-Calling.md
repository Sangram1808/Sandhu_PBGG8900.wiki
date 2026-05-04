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
6. Make a nano script: cutadapt.sh to trim your reads, and run fastqc of trimmed data.
```
nano cutadapt.sh
```
7. Run and submit batch job: cutadapt.sh
```
#!/bin/bash

#SBATCH --job-name=cutadapt
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=cutadapt_%j.out
#SBATCH --error=cutadapt_%j.err

ml cutadapt/4.9-GCCcore-13.3.

cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 10,10 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774168_1.fastq  SRR7774168_2.fastq

```
8. I got this error.
<img width="2158" height="188" alt="image" src="https://github.com/user-attachments/assets/0f35d62a-c4b9-442e-b278-13ba3c456e97" />

9. Then I changed the file number from list. Then worked on SRR7774168.
10. Repeat the above steps again to this file.
11. Copy the reference genome
```
cp /work/pbgg8900/instructor_data/Chocolate_Genome/Tcacao_523_v2.Chrom.0.fa .

```
12. Index the reference genome.
```
nano mapping.sh
```
```
#!/bin/bash
#SBATCH --job-name=mapping
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=4
#SBATCH --ntasks=1
#SBATCH --mem=16gb
#SBATCH --time=24:00:00
#SBATCH --output=mapping_%j.out
#SBATCH --error=mapping_%j.err

module load BWA
module load SAMtools/1.21-GCC-13.3.0
 
bwa index Tcacao_523_v2.Chrom.0.fa
```
13. Align trimmed reads to the reference genome and convert SAM to BAM.
```
bwa mem -t 4 Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | \
samtools view -bS -o SRR7774168.bam
```
14. Sort BAM file
```
samtools sort -@ 4 SRR7774168.bam -o SRR7774168.sorted.bam
```
15. Index sorted BAM file
```
samtools index SRR7774168.sorted.bam
```
16. Adding read groups
```
head -n1 /scratch/ss11394/Variant_Calling/2_Chocolategenome/trimmed_R1.fastq | cut -f 1 -d ' '

```
17. Run batch job: picardhw.sh
