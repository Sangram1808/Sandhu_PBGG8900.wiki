1. Make a new directory.
``` 
mkdir SRA
```
2. Move the file in it.
```
mv SRR7774156_2.fastq SRA
```
3. make sh script.
```
nano FastQC_script.sh
```
```
#!/bin/bash
#SBATCH --job-name=FastQC
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=ss11394@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=4gb
#SBATCH --time=00:30:00
#SBATCH --output=FastQC.out
#SBATCH --error=FastQC.error

cd SRA
module load FastQC/0.12.1-Java-11
fastqc SRR7774156_2.fastq

```
4. Run command.
```
sbatch FastQC_script.sh
```
5. Got 2 files in result.
SRR7774156_2_fastqc.html  SRR7774156_2_fastqc.zip
6. Result: Quality score is low.