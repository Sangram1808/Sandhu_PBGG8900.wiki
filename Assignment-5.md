1. Make new directory.
```
mkdir Rose_genome_assembly
```
2. Change into this directory.
```
cd Rose_genome_assembly
````
3. Make three different directories inside this directory.
```
mkdir Analysis
mkdir Raw_Data
mkdir Results
```
4. Change into Analysis directory.
```
cd Analysis
```
5. Make a new directory inside Analysis directory.
```
mkdir 01_Hifiasm
``` 
6. Go back into result directory and make new directory named 01_Hifiasm_results.
```
cd ..
cd Results/
mkdir 01_Hifiasm_Results
```
7. Go back into your Raw_Data directory and make new directories inside Raw_Data named: Hi-C Data and Pacbio_Hifi_Data.
```
mkdir Hi-C_Data
mkdir Pacbio_Hifi_Data
```
8. Change into Pacbio_Hifi_Data directory.
```
Change into Pacbio_Hifi_Data directory
```
9. Copy the subset dataset into Pacbio_Hifi_Data.
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/subset_SRR29286022.fastq .
```
10. Go to Hi-C data and copy the subset dataset into Hi-C_Data
```
cd Hi-C_Data
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .
```
11. Go to 01_Hifiasm directory.
```
cd Analysis/01_Hifiasm/
```
12. Soft link the dataset into your working directory
``` 
n -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq .
```
13. Create a nano script named: Cherokeerose_without_Hi-C.script.sh
```
nano Cherokeerose_without_Hi-C.script.sh
```
14. Write code for running batch job and run hifiasm without Hi-C data.
```
#!/bin/bash
#SBATCH --job-name=Hifiasm_output_Hi-C
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Hifiasm_output_Hi-C_%j.out
#SBATCH --error=Hifiasm_output_Hi-C_%j.err


#Load Hifiasm module and run the command
ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m subset_SRR29286022.fastq
```
15. Submit the batch job.
```
sbatch Cherokeerose_without_Hi-C.script.sh

```
16. Convert the .gfa file to a FASTA file
```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta
```
17. Create a BBmap nano script.
```
#!/bin/bash
#SBATCH --job-name=BBmap
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=BBmap_%j.out
#SBATCH --error=BBmap_%j.err



#Load BBMap and Access the assembly statistics

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output.bp.p_ctg.fasta > Hifiasm_output.bp.p_ctg.stats.txt

```
18. Submit the batch job.
```
sbatch BBmap.script.sh

```
19. Look into this file: Hifiasm_output.bp.p_ctg.stats.txt
<img width="937" height="560" alt="image" src="https://github.com/user-attachments/assets/7983606c-ae84-4447-84b8-7dc7db6bf0e7" />

20. Repeat the above steps with Hi-C files being used in for Hifiasm assembly.
21. Make new directory of name 02_Hifiasm in analysis directory.
```
mkdir 02_Hifiasm
```
22. Also make new result directory as well.
23. Soft link the dataset into 02_Hifiasm directory.
```
cd 03_Hifiasm
ln -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq .
ln -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq .
ln -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq .
```
24. Create a nano script named: Cherokeerose_Hi-C.script.sh
```
nano Cherokeerose_Hi-C.script.sh
```
```
#!/bin/bash
#SBATCH --job-name=Hifiasm_output_with_Hi-C
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Hifiasm_output_with_Hi-C.%j.out
#SBATCH --error=Hifiasm_output_with_Hi-C.%j.err


#Load Hifiasm module and run the command

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_with_Hi-C -t 16  --hg-size 50m --h1 subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq

```
25. Submit batch job.
```
sbatch Cherokeerose_Hi-C.script.sh 
```
26. Convert the .gfa file to a FASTA file.
```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta
```
27. Create a BBmap nano script named: BBmapHiC.script.sh.
```
#!/bin/bash
#SBATCH --job-name=BBmapHiC
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=BBmapHiC_%j.out
#SBATCH --error=BBmapHiC_%j.err


#Load BBMap and Access the assembly statistics

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_with_Hi-C.hic.p_ctg.fasta > Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt

```
28. Submit the batch job.
```
sbatch BBmapHiC.script.sh

```
29. Look into this file: Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt
```
less Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt
```
<img width="821" height="563" alt="image" src="https://github.com/user-attachments/assets/b0ea8dfe-b7d4-49e9-95ec-49b0181cc368" />
