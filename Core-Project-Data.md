## Genome Features

CRESS-DNA (Circular Rep-encoding Single-Stranded DNA) viruses have **small genomes**, typically ranging from **1800 to 2000 nucleotides**. They possess a **single-stranded, circular DNA** genome. Replication is carried out via a **rolling-circle mechanism**, initiated by the viral **Replicase (Rep)** protein. Their genomes exhibit moderate nucleotide compositional bias - the guanine+cytosine (G+C) content of CRESS-DNA viruses typically ranges from **48.4% to 53.1%**.

### Protein-Coding Genes

-   **Replicase Protein (Rep)**: The **Rep protein** is central to the replication of CRESS-DNA viruses. It contains essential domains such as an **endonuclease**, **oligomerization**, and **ATPase domain** that enable the virus to replicate its genome through the rolling-circle mechanism.
-   **Capsid Protein (Cap)**: The **capsid protein** encapsulates the viral genome and is known to be structurally diverse among CRESS-DNA viruses. This diversity suggests that capsid proteins have been **acquired from RNA viruses** over evolutionary time. Importantly, the capsid proteins often feature a **jelly-roll fold**, a structural motif common to many viruses.

### Additional Features

-   **Hypothetical Proteins**: In addition to the well-characterized **Rep** and **Cap** proteins, CRESS-DNA viruses sometimes encode **hypothetical proteins** with as-yet-unknown functions. These proteins may play roles in viral replication, host interactions, or viral packaging, although their exact functions remain to be elucidated.
    -   Some viruses may encode additional proteins such as **ORFs** (Open Reading Frames), which are thought to contribute to the viral lifecycle in specialized ways.

### Non-Coding Regions

-   **Intergenic Regions**: CRESS-DNA viruses contain **intergenic regions** that separate coding regions and do not code for proteins. These regions may serve regulatory roles in the replication and expression of viral genes.
-   **Flanking Regions**: These include **5'** and **3' genomic flanks**, untranslated sequences that flank the coding regions of the genome
-   **Nonanucleotide Motif**: A highly conserved **nonanucleotide sequence** plays a critical role in initiating the rolling-circle replication process.

### Replication and Capsid Diversity

-   **Rolling-Circle Replication**: A defining feature of CRESS-DNA viruses is their use of **rolling-circle replication**, which allows the virus to efficiently replicate its circular genome. This process is initiated and sustained by the **Rep** protein.
-   **Capsid Protein Diversity**: The capsid proteins in CRESS-DNA viruses are notably diverse. The **structural diversity** of these proteins suggests multiple instances of **horizontal gene transfer**, likely from RNA viruses. Despite this diversity, many CRESS-DNA capsid proteins share the common structural feature of a **jelly-roll fold**.

* * * * *

## Sequence Data

The viral sequence data in this project have been organised into the following sources:

1.  **ncbi refseqs**: Genome-length **master reference** sequences of CRESS DNA virus species representing major lineages, and linked to auxiliary data in [tabular format](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/tabular/genus/circoviridae/cress-refseqs-side-data.tsv).
2.  **ncbi refseqs-circo**: Genome-length reference sequences of representative circovirus species, linked to auxiliary data in [tabular format](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/tabular/genus/circoviridae/circo-refseqs-side-data.tsv).
3.  **ncbi refseqs-cyclo**: Genome-length reference sequences of representative cyclovirus species, linked to auxiliary data in [tabular format](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/tabular/genus/circoviridae/cyclo-refseqs-side-data.tsv).

[XML-formatted files](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/sources/core/ncbi-refseqs) are downloaded directly from [NCBI](https://www.ncbi.nlm.nih.gov/genbank/) and are uniquely identified within this project by their GenBank accession numbers.

* * * * *

## Multiple Sequence Alignments

Multiple sequence alignment constructed in this study are linked together using GLUE's 'alignment tree' data structure. Alignments in the project include:

1.  A single '[**root**](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/alignments/root/cress-root.fna)' alignment constructed to represent proposed homologies between representative members of major CRESS virus lineages
2.  '[**genus-level**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/alignments/internal/)' alignments constructed to represent proposed homologies between the genomes of representative members of specific CRESS virus genera.
3.  '[**Tip**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/alignments/tip)' alignments in which all taxa are derived from a single virus species.

### **Data quick links**

1.  Rep [polypeptide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-rep.faa)
2.  Rep [nucleotide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-rep.fna)
3.  Cap [polypeptide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-cap.faa)
4.  Cap [nucleotide sequences](https://github.com/giffordlabcvr/CRESS-GLUE/blob/master/export/circo-cap.fna)


* * * * *

## Phylogenies 

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the alignments included in our project.

Trees were constructed at distinct taxonomic levels:

1.  Recursively populated [**root**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/trees/phylum-root) phylogeny (Rep)
2.  [**Genus-level**](https://github.com/giffordlabcvr/CRESS-GLUE/tree/master/trees/genus-level-with-eves/) phylogenies

* * * * *