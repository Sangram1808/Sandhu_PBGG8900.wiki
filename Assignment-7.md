1. Change into analysis directory.
```
cd /scratch/ss11394/Rose_genome_assembly/Analysis
```
2. Create a 3D_DNA directory, and change to it.
```
mkdir 3D_DNA
cd 3D_DNA
```
3. Link the fasta and Juicer output
```
ln -s /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/aligned/merged_nodups.txt .
ln -s /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/references/Hifiasm_output.bp.p_ctg.fasta .
```
4. Create a nano script named: 3D_DNA.sh
```
#!/bin/bash

#SBATCH --job-name=juicer_3D_DNA
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_3D_DNA_%j.out
#SBATCH --error=juicer_3D_DNA_%j.err


#Run 3D-DNA

ml 3D-DNA/201008-foss-2023a-Python-2.7.18

run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt

```
5. Download Final .hic and .assembly files for Juicebox
<img width="656" height="661" alt="image" src="https://github.com/user-attachments/assets/002602b1-143c-489c-9b57-d03e10d5f47d" />

6. Run 3D-DNA again for updated assemblies by creating new nano script and change your fasta file by new fasta, run 3D-DNA again for updated assemblies.

```
nano 3D_DNAupdated.sh
```
```
#!/bin/bash

#SBATCH --job-name=juicer_3D_DNA_updated
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_3D_DNA_updated_%j.out
#SBATCH --error=juicer_3D_DNA_updated_%j.err


#Run 3D-DNA

ml 3D-DNA/201008-foss-2023a-Python-2.7.18

run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.final.fasta merged_nodups.txt

```
7. Make a directory under Analysis named Busco
```
mkdir Busco
cd Busco
```
8. Copy fasta file here
```
cp /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/references/Hifiasm_output.bp.p_ctg.fasta .
```
9. Create a nano script named: Busco.sh.
```
#!/bin/bash

#SBATCH --job-name=juicer_Busco
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_Busco_%j.out
#SBATCH --error=juicer_Busco_%j.err


#Run BUSCO

ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results
```
10. Submit the job.
```
sbatch Busco.sh
```
11. Go to busco_results.
```
cd busco_results
less short_summary.specific.embryophyta_odb12.busco_results.txt
```
<img width="1217" height="680" alt="image" src="https://github.com/user-attachments/assets/09b0f626-95be-4eff-8648-f1b2589569f4" />

12. Make directory Syri in Analysis folder and change to this directory.
```
mkdir Syri
cd Syri
```
13. Copy from the path.
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Syri/*.fa .
```
14. Create .txt file named as genome.txt
```
nano genome.txt
```
15. Create a nano script named: genome.sh, and run the following command.
```
nano genome.sh
```
```
#!/bin/bash

#SBATCH --job-name=Syri
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Syri_%j.out
#SBATCH --error=Syri_%j.err


#Run command

ml purge
ml minimap2/2.29-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
minimap2 --eqx -ax asm5 hap1_subset_9.fa hap2_subset_9.fa > hap1-vs-hap2.sam
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
ml purge
ml SyRI/1.7.1-foss-2023a
syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
ml purge
ml plotsr/1.1.0
plotsr --sr syri.out --genomes genome.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

```
16. Download.png file by opening a new terminal
```
cd Desktop/PBGG\ 8900/
scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/Syri/ChBrave_chr9-vs-K2_chr9.png .

``` 
<img width="1329" height="1085" alt="image" src="https://github.com/user-attachments/assets/2452981c-bacd-43fd-9b9b-e8cd4bbae9b9" />
