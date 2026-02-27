1. Copy the illumina data.

```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/SRR SRR29286067_1.fastq /scratch/ss11394/Flower

```
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/SRR SRR29286067_2.fastq /scratch/ss11394/Flower

```
2. Run Jellyfish command in sbatch form. Make nano file and type the script.
```
#!/bin/bash
#SBATCH --job-name=j_Jellyfish+
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --nodes=4
#SBATCH --ntasks=5
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=Jellyfish+.%j.out
#SBATCH --error=Jellyfish+.%j.err

cd /scratch/ss11394/Flower

ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo


```
3. Transfer the reads.histo file to local computer with scp command and than upload the file on Genomescope.
I got the results.
<img width="1060" height="485" alt="Screenshot 2026-02-26 213833" src="https://github.com/user-attachments/assets/577ad8c7-48a5-4f8e-83d9-2f73ba78612b" />
<img width="2230" height="1113" alt="Screenshot 2026-02-26 213821" src="https://github.com/user-attachments/assets/37d1c9c2-0ceb-41c7-8a7b-862358d40af0" />