**Commands for Blast**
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
12. Got the BLast result in text file.
```
Program used: BLASTP 2.16.0+
Query protein: DnaJ domain protein (Length = 310 aa)
Database searched: Danio rerio (zebrafish) protein database
53,088 sequences
~38.5 million amino acids
**Top hit:** NP_997830.1 DnaJ subfamily A member 2-like
Score: 60.1 bits
E-value: 1e-09
```

**Commands for diamond**

1. Use same file for making database and query.
2. Search for available module 

```
ml spider diamond
```
3. Load the latest module 
```
module load DIAMOND/2.1.15-GCC-13.3.0
```
4. Make nano script for making database.
```nano Diamond_db.sh```
5. Type Script in it.
```
#!/bin/bash
#SBATCH --job-name=j_DIAMOND+
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=1:00:00
#SBATCH --output=DIAMOND+.%j.out
#SBATCH --error=DIAMOND+.%j.err

cd /scratch/ss11394/Blast

module load DIAMOND/2.1.15-GCC-13.3.0
diamond makedb --in zebrafish.1.protein.faa -d zebra_diamond_db

```
6. Run Diamond with query sequence
``` #!/bin/bash
#SBATCH --job-name=j_DIAMOND+
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=1:00:00
#SBATCH --output=DIAMOND+.%j.out
#SBATCH --error=DIAMOND+.%j.err

cd /scratch/ss11394/Blast

module load DIAMOND/2.1.15-GCC-13.3.0
diamond blastp -q mgProteome.fasta -d zebra_diamond_db.dmnd -o result_diamond.txt

```
7. I got file in text file.