### **CRESS DNA virus project overview**

* * * * *

![Species with endogenous circoviruses](file:///Users/robertgifford/CRESS-GLUE/website/assets/images/circovirus-header.jpg)

> Farmed/domesticated species that are afflicted by pathogenic circoviruses: left to right: anseriforme birds (ducks & geese), pigs (family *Sulidae*), domestic dogs (*Canis familiaris*), domestic pigeons (*Columba livia domestica*).

The viral sequence data in this project have been organised into the following sources:

1.  **ncbi refseqs**: Genome-length **master reference** sequences of CRESS DNA virus species representing major lineages, and linked to auxiliary data in [tabular format](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/tabular/genus/circoviridae/cress-refseqs-side-data.tsv).
2.  **ncbi refseqs-circo**: Genome-length reference sequences of representative circovirus species, linked to auxiliary data in [tabular format](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/tabular/genus/circoviridae/circo-refseqs-side-data.tsv).
3.  **ncbi refseqs-cyclo**: Genome-length reference sequences of representative cyclovirus species, linked to auxiliary data in [tabular format](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/tabular/genus/circoviridae/cyclo-refseqs-side-data.tsv).

[XML-formatted files](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/sources/ncbi-refseqs) are downloaded directly from [NCBI](https://www.ncbi.nlm.nih.gov/genbank/) and are uniquely identified within this project by their [GenBank accession numbers](https://www.ncbi.nlm.nih.gov/Sequin/acc.html).

### **Project-specific schema extensions**

* * * * *

CRESS-GLUE extends GLUE's [**core schema**](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) through the incorporation of a number of additional fields in the sequence table (see [**here**](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/glue/core/cressSchemaExtensions.glue)).

Note that CRESS-GLUE also extends the GLUE [**core schema**](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) with an additional table: 'isolate'. This table is linked to the main 'sequence' table via the 'sequenceID' field, and contains isolate-specific information (e.g. species sampled, date and location of sample).

### **Multiple sequence alignments**

* * * * *

Multiple sequence alignment constructed in this study are linked together using GLUE's 'alignment tree' data structure. Alignments in the project include:

1.  A single '[**root**](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/alignments/root/cress-root.fna)' alignment constructed to represent proposed homologies between representative members of major CRESS virus lineages
2.  '[**genus-level**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/alignments/internal/)' alignments constructed to represent proposed homologies between the genomes of representative members of specific CRESS virus genera.
3.  '[**Tip**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/alignments/tip)' alignments in which all taxa are derived from a single virus species.

### **Phylogenetic trees**

* * * * *

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the alignments included in our project.

Trees were constructed at distinct taxonomic levels:

1.  Recursively populated [**root**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/trees/phylum-root) phylogeny (Rep)
2.  [**Genus-level**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/trees/genus-level-with-eves/) phylogenies

### **Data quick links**

* * * * *

1.  Rep [polypeptide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-rep.faa)
2.  Rep [nucleotide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-rep.fna)
3.  Cap [polypeptide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-cap.faa)
4.  Cap [nucleotide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-cap.fna)