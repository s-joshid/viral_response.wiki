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

while read -r path; do sed 's/\(>[^ ]*\).*/\1/' ./${path} >> cleaned_fna_files.fna; done < paths_to_fna_files.txt



