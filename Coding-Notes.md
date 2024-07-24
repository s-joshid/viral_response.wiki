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

```for directory in */; do find ${directory}  -name "*.faa" >> paths_to_faa_files.txt ; done```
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
Checks performed to see if faa files were properly cleaned:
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

To keep our top hits I ran the following command from Paul's script:
```
cat ./data/WH8109_blastx_cycog6.out | awk -F "\t" '!seen[$1]++' > ./data/WH8109_blastx_cycog6_tophit.out
```
Check:
```
head WH8109_blastx_cycog6.out
```
Output: 
Syncc8109_0001  2563723277      0.0     683     99.719  99      33
Syncc8109_0001  2708430874      0.0     669     97.191  99      33
Syncc8109_0001  2607301331      0.0     663     96.629  99      33
Syncc8109_0001  2717527112      0.0     662     96.348  99      33
Syncc8109_0001  2507313697      0.0     660     95.506  99      33
Syncc8109_0001  2717529535      0.0     649     94.101  99      33
Syncc8109_0001  2717604913      0.0     597     86.236  99      33
Syncc8109_0001  2606887034      0.0     593     86.517  99      33
Syncc8109_0001  2717562552      0.0     593     85.955  99      33
Syncc8109_0001  2717568499      0.0     591     85.955  99      33

Check:
```
 head WH8109_blastx_cycog6_tophit.out
```

Output:
Syncc8109_0001  2563723277      0.0     683     99.719  99      33
Syncc8109_0002  2563723278      2.16e-07        43.5    100.000 96      32
Syncc8109_0003  2563723279      9.27e-156       433     100.000 99      33
Syncc8109_0004  2563723280      0.0     1420    99.868  99      33
Syncc8109_0005  2563723281      0.0     995     100.000 99      33
Syncc8109_0006  2563723282      0.0     1548    100.000 99      33
Syncc8109_0007  2563723283      0.0     504     99.652  99      33
Syncc8109_0008  2563723284      0.0     627     100.000 99      33
Syncc8109_0009  2563723285      8.44e-96        281     99.487  90      30
Syncc8109_0010  2563723286      3.43e-172       477     99.590  99      33


To create the table I used paul's command
```
cat ./data/WH8109_blastx_cycog6_tophit.out |
 awk 'BEGIN {FS="\t"} ; {OFS="\t"} ; {print $1,$2}' > ./data/WH8109_cycog6_table.tsv sed -i -r 's/\|/\t/' ./data/WH8109_cycog6_table.tsv
```

Output
Syncc8109_0001  2563723277
Syncc8109_0002  2563723278
Syncc8109_0003  2563723279
Syncc8109_0004  2563723280
Syncc8109_0005  2563723281
Syncc8109_0006  2563723282
Syncc8109_0007  2563723283
Syncc8109_0008  2563723284
Syncc8109_0009  2563723285
Syncc8109_0010  2563723286

Last step to match up genes to cycog with ortholog metadat csv 

then spend next couple days getting preliminary results

Notes for script: 
have echo statements to state at what point the script currently is performing
comments denoting which steps take longer--> also include this in the documentation 
make number of threads as a variable in your script as ppl will change this according to their needs 

Goal: 
script ready by next week for review and then will debug 

next steps:
get the rest of the genomes up 
spend some time creating a plan of how to summarize infection related data



