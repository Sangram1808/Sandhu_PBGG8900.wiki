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