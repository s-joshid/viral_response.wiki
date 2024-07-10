# Data input notes 
##
For the script to find cycogs that might be associated with antiphage defence systems we are using data inputs from [Doron et al (2018)](https://www.science.org/doi/10.1126/science.aar4120)

Supplemental table 1: <br>

* complication of pfams and COGs that are known to participate in antiphage defence  based on genes families in table S10 from Makarova et al. 2011, pfams/COGs in BREX and DISARM antiphage systems 
* fraction of defence-associated members out of total members calculated (defence score)
* for each member gene occuring w/ at least one defence gene in proximity, list of these are recorded and fraction of unique lists out of total lists represent this score. eg pfamX is near 20 genes, 15 have Cas9 closeby and 5 have an R-M type 1 closeby, this score is 2/20 so 0.1 <br>

Supplemental table 2: <br>

* pfams with defence scores of 65 or greater and defence context variability score of 0.1 or greater taken 
* the above list is supplemented with 35 non-pfam gene families from Makarova et al. 2011 predictions, and 23 pfams form that study that did not pass the above thresholds. 

Consensus
* take s1 and s3 and deduplicate, s2 contains all from s1 anyway

# steps to create cycog db
for directory in */; do find ${directory} -not -name "*.genes.fna" -not -name "*.intergenic.fna" -name "*.fna" >> paths_to_fna_files.txt ; done 
then did 
while read -r path; do sed 's/\(>[^ ]*\).*/\1/' ./${path} >> cleaned_fna_files.fna; done < paths_to_fna_files.txt
This got it into a clean format


# steps to create Protein DB 

```for directory in */; do find ${directory}  -name "*.faa" >> paths_to_fna_files.txt ; done```
and then did  
```while read -r path; do sed 's/\(>[^ ]*\).*/\1/' ./${path} >> cleaned_faa_files.faa; done < paths_to_faa_files.txt```
To make this into a db 
```
singularity exec --no-home --bind ${TO_MOUNT}:${TO_MOUNT} ./containers/blastx.sif makeblastdb -in ./data/img_data_cycog6/cleaned_faa_files.
faa -dbtype prot -parse_seqids -out ./data/cycog_db -title "cycog db"
```
Check by 
```
singularity exec --no-home --bind ${TO_MOUNT}:${TO_MOUNT} ./containers/blastx.sif blastdbcmd -db './data/cycog_db' -info
```
Then ran 
```
singularity exec --no-home --bind ${TO_MOUNT}:${TO_MOUNT} ./containers/blastx.sif blastdbcmd -db './data/cycog_db' -info
```

Checks performed:
```
grep ">" ./img_data_cycog6/cleaned_faa_files.faa| wc --l
```
output: 964870
```
wc -l ortholog-metadata.csv
```
output: 964923 ortholog-metadata.csv

To see if db was properly created:
```
singularity exec --no-home --bind ${TO_MOUNT}:${TO_MOUNT} ./containers/blastx.sif blastdbcmd -db './data/cycog_db' -info
```

Output: 
Database: cycog db
        964,870 sequences; 249,643,625 total residues

Date: Jul 9, 2024  11:39 PM     Longest sequence: 28,178 residues

BLASTDB Version: 5

Volumes:
        /home/djoshi89/viral_repsosne/data/cycog_db



