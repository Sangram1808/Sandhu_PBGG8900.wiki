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
5. 