1. Change into directory named: Rose_genome_assembly.
```
cd /scratch/ss11394/Rose_genome_assembly
```
2. Change into Analysis directory.
```
cd Analysis
```
3. Make a directory inside Analysis, named: 03_Juicer and enter inside.
```
mkdir 03_Juicer
cd 03_Juicer
```
4. Make a directory inside 03_Juicer named: Primary and move inside.
```
mkdir Primary
cd Primary
```
5. Make three folder inside Primary directory named:fastq, references, restriction_sites
```
mkdir fastq
mkdir restriction_sites
mkdir references
```
6. Go to references folder under Primary directory.
7. Copy the fasta file from 01_Hifiasm_Results in this references directory.
```
cp /scratch/sp36431/Rose_genome_assembly/Results/01_Hifiasm_Results/Hifiasm_output.bp.p_ctg.fasta .
```
8. Look into bwa module, and load the module and indexing.
```
module spider bwa
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.p_ctg.fasta
```
9. See the python module, load it and run the following commands.
````
which python (Note: this shows if Python is already loaded or not)

ml Python/3.12.3-GCCcore-13.3.0

python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.p_ctg ../references/Hifiasm_output.bp.p_ctg.fasta

ls -l


awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.p_ctg_DpnII.txt > Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes
cd ..


````
10. Go to fastq folder of Primary, and here, copy fastq Hi-C files.
```
cd fastq
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .
```
11. Go to primary directory create a nano script.
```
nano juicer.sh
```
```
#!/bin/bash
#SBATCH --job-name=Juicer_output
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Juicer_output_%j.out
#SBATCH --error=Juicer_output_%j.err


#load the juicer module and run the command

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.txt


```
12. Submit the batch job.
```
sbatch juicer.sh
```
13. Open .out file.
```
less Juicer_output_11659.out
```
14. Open the new terminal, and transfer the inter.hic and merged_nodups.txt files into your local computer.
```
scp ss11394@teach.gacrc.uga.edu:/scratch/ss11394/Rose_genome_assembly/Analysis/03_Juicer/Primary/aligned/inter.hic .

scp ss11394@teach.gacrc.uga.edu:/scratch/ss11394/Rose_genome_assembly/Analysis/03_Juicer/Primary/aligned/merged_nodups.txt .

```
15. Open the [Juicebox](https://aidenlab.org/juicebox/), and upload your local .hic file