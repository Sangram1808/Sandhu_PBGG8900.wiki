1. First download the Zebrafish protein sequence.
````
curl -o zebrafish.1.protein.faa.gz.-L https://osf.io/68mgf/download
````
2. Search for available module NCBI BLAST dataset.
```
ml spider ncbiblastdb
```
3. Load a database by running the command module.
```
module load ncbiblastdb 20260203
```
4. Check the default latest BLAST module by runnig this command, in which we have D as default that module we need to use.
```
module avail Blast
```
BLAST+/2.16.0-gompi-2024a  is the latest default module.
5. Write a nano scipt blast.sh.
```
nano blast.sh
```
6. Write this script for making database in it.
```
#!/bin/bash
#SBATCH --job-name=j_Blast+
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=1:00:00
#SBATCH --output=Blast+.%j.out
#SBATCH --error=Blast+.%j.err

cd /scratch/ss11394/Blast

module load BLAST+/2.16.0-gompi-2024a
module load ncbiblastdb/20260203

makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafish_db

```
7. Run sbatch command
```
sbatch blast.sh
```
8. Download the query sequence by using this command.
```
cp /work/pbgg8900/instructor_data/mgProteome.fasta .
```
9. Make new nano script Blast_query.sh
```
nano Blast_query.sh
```
10. Write script in it.
```
#!/bin/bash
#SBATCH --job-name=j_Blast+
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=1:00:00
#SBATCH --output=Blast+.%j.out
#SBATCH --error=Blast+.%j.err

cd /scratch/ss11394/Blast

module load BLAST+/2.16.0-gompi-2024a
module load ncbiblastdb/20260203

blastp -query mgProteome.fasta -db zebrafish_db -out result_blast.txt
```
11. Run the script.
```
sbatch Blast_query.sh
````