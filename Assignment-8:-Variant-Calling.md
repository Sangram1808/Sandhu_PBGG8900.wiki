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
```
#!/bin/bash

#SBATCH --job-name=picardhw
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=picardhw_%j.out
#SBATCH --error=picardhw_%j.err

module spider picard

module load picard/3.3.0-Java-17

java -jar $EBROOTPICARD/picard.jar \
AddOrReplaceReadGroups \
I=SRR7774168.sorted.bam \
O=Final_SRR7774168_sorted_read_groups.bam \
RGSM=SRR7774168 \
RGLB=SRR7774168 \
RGPL=illumina \
RGPU=@SRR7774168.1

```
18. Run batch job for indexing the Picard output:picardindex.sh.
```
#!/bin/bash

#SBATCH --job-name=picardhw_index
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=picardhw_index_%j.out
#SBATCH --error=picardhw_index_%j.err


ml SAMtools/1.21-GCC-13.3.0

module spider picard

module load picard/3.3.0-Java-17

samtools index Final_SRR7774168_sorted_read_groups.bam
```
19. Run batch job: alignment matrices using Picard: nano alignmat.sh.
```
#!/bin/bash

#SBATCH --job-name=alignmat
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=alignmat_%j.out
#SBATCH --error=alignmat_%j.err


module load picard/3.3.0-Java-17

module load SAMtools/1.21-GCC-13.3.0


java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
  R=Tcacao_523_v2.Chrom.0.fa \
  INPUT=Final_SRR7774168_sorted_dup_reads.bam \
  OUTPUT=Final_SRR7774168_Alignment_metrics.txt
```
20. Final_SRR7774168_Alignment_metrics.txt
<img width="1341" height="568" alt="image" src="https://github.com/user-attachments/assets/0a7b3455-8595-48c7-8a26-a29c57362a73" />

21. Run batch job: calling variant: calling_variant.sh.
```
#!/bin/bash

#SBATCH --job-name=calling_variant
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=calling_variant_%j.out
#SBATCH --error=calling_variant_%j.err


module load SAMtools/1.21-GCC-13.3.0

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa

samtools faidx Tcacao_523_v2.Chrom.0.fa

gatk HaplotypeCaller \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774168_sorted_dup_reads.bam \
 -O Final_SRR7774168_Variant_raw.vcf

```
22. Run batch job: Filter SNPs and Indels: filterSNP_Indels.sh
```
#!/bin/bash

#SBATCH --job-name=filter_SNP_indels
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=filter_SNP_indels_%j.out
#SBATCH --error=filter_SNP_indels_%j.err


#Run command to filter SNPs and Indels
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Run VariantFiltration for SNPs
gatk VariantFiltration \
  -R Tcacao_523_v2.Chrom.0.fa \
  -V Final_SRR7774168_SNP_raw.vcf \
  --filter-name "QD_filter" --filter "QD < 2.0" \
  --filter-name "FS_filter" --filter "FS > 60.0" \
  --filter-name "MQ_filter" --filter "MQ < 40.0" \
  --filter-name "SOR_filter" --filter "SOR > 4.0" \
  -O Final_SRR7774168_SNP_filtered.vcf

# Run VariantFiltration for INDELs
gatk VariantFiltration \
  -R Tcacao_523_v2.Chrom.0.fa \
  -V Final_SRR7774168_INDEL_raw.vcf \
  --filter-name "QD_filter" --filter "QD < 2.0" \
  --filter-name "FS_filter" --filter "FS > 200.0" \
  --filter-name "MQ_filter" --filter "MQ < 40.0" \
  --filter-name "SOR_filter" --filter "SOR > 10.0" \
  -O Final_SRR7774168_INDEL_filtered.vcf

```
23. Run batch job: Remove Filtered Variants: rmfiltered_variants.sh.
```
#!/bin/bash

#SBATCH --job-name=remove_filter_SNP_indels
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=remove_filter_SNP_indels_%j.out
#SBATCH --error=remove_filter_SNP_indels_%j.err


#Load modules
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Run command to only keep variants that pass out filter
gatk SelectVariants \
  --exclude-filtered \
  -V Final_SRR7774168_SNP_filtered.vcf \
  -O Final_SRR7774168_BR_SNP_filtered.vcf

# Remove filtered INDELs
gatk SelectVariants \
  --exclude-filtered \
  -V Final_SRR7774168_INDEL_filtered.vcf \
  -O Final_SRR7774168_BR_INDEL_filtered.vcf


```
24. Run batch job: Apply Base recalibration: recalibrateBAM.sh.
```
#!/bin/bash

#SBATCH --job-name=recalibrate_BAM
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=recalibrate_BAM_%j.out
#SBATCH --error=recalibrate_BAM_%j.err


#Load modules
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17


#Apply base recalibration

gatk ApplyBQSR \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774168_sorted_dup_reads.bam \
 -bqsr Final_SRR7774168_Recalibration_data.table \
 -O Final_SRR7774168_BR_reads.bam
```
25. Run batch job: Variant calling: variant_Calling_final.sh
```
#!/bin/bash

#SBATCH --job-name=variant_calling_final
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --cpus-per-task=8
#SBATCH --ntasks=1
#SBATCH --mem=32gb
#SBATCH --time=12:00:00
#SBATCH --output=variant_calling_final_%j.out
#SBATCH --error=variant_calling_final_%j.err

# Load modules
module purge
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk HaplotypeCaller \
  -R Tcacao_523_v2.Chrom.0.fa \
  -I Final_SRR7774168_BR_reads.bam \
  -O Final_SRR7774168_BR_variant_raw.g.vcf \
  -ERC GVCF \
  --native-pair-hmm-threads 8
```