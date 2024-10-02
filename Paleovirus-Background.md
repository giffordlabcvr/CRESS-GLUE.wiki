### **Endogenous CRESS virus (ECV) data**

* * * * *

These web pages provide a description of CRESS-GLUE-EVE, an extension to CRESS-GLUE that extends CRESS-GLUE through the inclusion of CRESS DNA virus-derived endogenous viral elements (EVEs).

Sequences derived from CRESS DNA viruses commonly occur in metazoan genomes. These **endogenous cress virus (ECV)** provide unique information about the evolution and biology of the ***Cressdnaviricota***, being similar in some ways to '**viral fossils**'. ECV sequences have revealed a wealth of new information about CRESS DNA virus evolution. **CRESS-GLUE** represents and organises the fossil record of CRESS DNA viruses.

![Species with endogenous CRESS DNA viruses](file:///Users/robertgifford/CRESS-GLUE/website/assets/images/ecv-header.jpg)

> Some of the species in which we identified EVEs that are derived from **CRESS DNA viruses**, left to right: icefish (*Chaenocephalus aceratus*), wels catfish CRESS DNA virus (*Siluris glanis*), black & white tegu (*Salvator merianae*), Sunda flying lemur (*Galeopterus variegatus*).

### **Relevance to virology**

* * * * *

Endogenous viral sequences can inform our understanding of contemporary viruses in a wide variety of ways. Perhaps most importantly, EVEs allow calibration of the long-term evolutionary history of virus groups, which greatly influences how we understand their biology.

Importantly, once time calibrations have been established, a far richer range of comparative genomic studies can be performed. By examining variation in the light of a known evolutionary history, these studies can provide invaluable insights into the biological mechanisms through which viruses replicate and spread.

In some cases, studies of paleoviruses can go a step further - EVE sequences can be used to guide the reconstitution of functional nucleic acids and proteins via gene synthesis, so that their biological properties may be empirically investigated. This in turn, can greatly expand the scope of comparative/theoretical approaches in paleovirology.

![Circovirus host species](file:///Users/robertgifford/CRESS-GLUE/website/assets/images/ecv-midlevel.jpg)

> Some more of the species in which we identified EVEs derived from CRESS DNA viruses, left to right: inshore hagfish (*Eptatretus burgeri*), Ryukyu mouse (*Mus caroli*), dust mites (*Tropilaelaps mercedesae*), *Pseudomyrmex* ants.

### **Relevance to viral metagenomics**

* * * * *

The ECV sequences in CRESS-GLUE can provide a useful resource for those interested in identifying and characterising CRESS DNA viruses in metagenomic datasets.

Firstly, these sequences be used to exclude any potential 'false positive' hits (i.e. sequences that seem to represent new CRESS DNA viruses but in fact derive from genomic DNA).

In addition, when new CRESS DNA virus species are identified, inclusion of EVEs in phylogenetic analyses can often provide useful information about their broader ecology and evolution, including (uniquely) their long-term evolution. For example, see [Dennis et al. (2018)](http://jvi.asm.org/content/92/16/e00145-18.full), and [Kinsella et al. (2020)](https://www.nature.com/articles/s41467-020-18474-w).

### **Relevance to genomics**

* * * * *

ECVs are not only useful genetic markers, several lines of evidence indicate they may have, or have had, functional roles as host alleles. The prevalence of multicopy ECV lineages in some species suggests that germline incorporation of CRESS DNA virus sequences might have influenced the evolution of host genomes in important ways.

### **Where do the ECV data come from?**

* * * * *

EVE sequences were recovered from whole genome sequence (WGS) assemblies via **database-integrated genome screening (DIGS)** using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/).

All data pertaining to this screen are included in this repository, or in the associated "DIGS-for-EVEs" project.

-   The complete list of **vertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/digs/vertebrate-genomes-screened.csv).
-   The complete list of **invertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/digs/invertebrate-genomes-screened.csv).
-   The set of **CRESS DNA virus** polypeptide sequences used as probes can be found [**here**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/digs/cress-probes.faa).
-   The final set of **CRESS DNA virus** and **ECV** polypeptide sequences used as references can be found [**here**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/digs/cress_refs.faa).
-   Input parameters for screening using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/) can be found [**here**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/digs/eve_1_cress.ctl).

### **Nomenclature for ECVs**

* * * * *

We have applied a systematic approach to naming ECV, following a convention developed for [**endogenous retroviruses (ERVs)**](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1). Each element was assigned a unique identifier (ID) constructed from a defined set of components.

![ECV Nomenclature](file:///Users/robertgifford/CRESS-GLUE/website/assets/images/ecv-nomenclature.png)

The **first component** is the classifier 'ECV' (endogenous CRESS virus).

The **second component** is a composite of two distinct subcomponents separated by a period: (i) the name of ECV group; (ii) a numeric ID that uniquely identifies the insertion. The numeric ID is an integer that identifies a unique insertion locus that arose as a consequence of an initial germline infection. Thus, orthologous copies in different species are given the same number.

Where an ECV sequence is thought to have been duplicated within the germline following it's initial incorporation (e.g. via segmental duplication or transposition) we have appended an additional 'duplicate id' to the numeric ID, separated by a period. Please note that we have not yet resolved the orthologous relationships among sets of eHBV sequences belonging to multicopy ECV lineages. We have therefore assigned unique duplicate IDs to each sequence within these lineages.

The **third component** of the ID defines the set of host species in which the ortholog occurs, or did occur prior to being deleted.

### **ECV reference sequences and data**

* * * * *

We constructed reference sequences for using alignments of ECV sequences derived from the same initial germline colonisation event - i.e. orthologous elements in distinct species, and paralogous elements that have arisen via intragenomic duplication of ECV sequences.

Reference sequence data in tabular format can be found at the following links:

-   ECVs derived from genus [***Circovirus***](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-circo-refseqs-side-data.tsv)
-   ECVs derived from genus [***Cyclovirus***](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-cyclo-refseqs-side-data.tsv)
-   ECVs derived from [**unclassified CRESS DNA viruses**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-cress-refseqs-side-data.tsv)

**Nucleotide level data:**

| Taxonomic group | Tabular data | Full-length ECV nucleotides | Full-length ECV |
| --- | --- | --- | --- |
| *Genus Circovirus* | [*2020-07-15*](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-circo-refseqs-side-data.tsv) | FASTA MSA | [Individual FASTA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/sources/eve/circoviridae/fasta-refseqs-circo-ecv) |
| *Genus Cyclovirus* | [*2020-07-15*](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-cyclo-refseqs-side-data.tsv) | FASTA MSA | [Individual FASTA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/sources/eve/circoviridae/fasta-refseqs-cyclo-ecv) |
| *Unclassified CRESS* | [*2020-07-15*](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-cress-refseqs-side-data.tsv) | - | [Individual FASTA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/sources/eve/circoviridae/fasta-digs-unc-cress-ecv) |

**Protein level data:**

| Taxonomic group | Rep protein | Rep protein | Cap protein | Cap protein |
| --- | --- | --- | --- | --- |
| *Genus Circovirus* | [FASTA MSA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/export/ecv-circo-rep.polypeptide.aln.faa) | [Individual FASTA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/export/ecv-circo-rep-polypeptide-fasta) | [FASTA MSA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/export/ecv-circo-cap.polypeptide.aln.faa) | [Individual FASTA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/export/ecv-circo-cap-polypeptide-fasta) |
| *Genus Cyclovirus* | [FASTA MSA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/export/ecv-circo-rep.polypeptide.aln.faa) | [Individual FASTA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/export/ecv-circo-rep-polypeptide-fasta) | [FASTA MSA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/export/ecv-circo-cap.polypeptide.aln.faa) | [Individual FASTA](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/export/ecv-circo-cap-polypeptide-fasta) |

### **Multiple sequence alignments**

* * * * *

Multiple sequence alignment constructed in this study are linked together using GLUE's 'alignment tree' data structure. Alignments in the project include:

1.  A single '[**root**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/alignments/root/cress-root+eve.fna)' alignment constructed to represent proposed homologies between representative members of major CRESS virus lineages (including extinct lineages represented only by ECVs).
2.  '[**Genus-level**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/alignments/internal)' alignments for each CRESS DNA virus family. These alignments have been constructed to represent homologies between the genomes of representative members of specific CRESS virus genera and ECV reference sequences.
3.  '[**Tip**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/alignments/tip)' alignments in which all taxa are derived from a single ECV lineage.

### **Phylogenetic trees**

* * * * *

We used GLUE to implement an automated process for deriving midpoint rooted, annotated trees from the alignments included in our project.

Trees were constructed at distinct taxonomic levels:

1.  Recursively populated [**root**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/trees/phylum-root) phylogeny (Rep)
2.  [**Genus-level**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/trees/genus-level-with-eves/) phylogenies
3.  [**ECV lineage-level**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/trees/eve-orthologs/) phylogenies

### **Raw ECV sequences and data**

* * * * *

These are the raw data generated by [database-integrated genome screening (DIGS)](https://giffordlabcvr.github.io/DIGS-tool/). The tabular files contain information about the genomic location of each EVE. EVEs were classified by comparison to a polypeptide sequence reference library designed to represent the known diversity of CRESS viruses - this includes extinct lineages represented only by endogenous viral elements (EVEs).

These data were obtained via [DIGS](https://giffordlabcvr.github.io/DIGS-tool/) performed in vertebrate genome assemblies downloaded from [NCBI genomes](https://www.ncbi.nlm.nih.gov/genome/browse) (2020-07-15).

| Taxonomic Group | ECV locus data in tabular format | Individual FASTA files |
| --- | --- | --- |
| Genus *Circovirus* | [2020-07-15](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-circo-side-data.tsv) | [2020-07-15](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/sources/fasta-digs-circo-ecv) |
| Genus *Cyclovirus* | [2020-07-15](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-cyclo-side-data.tsv) | [2020-07-15](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/sources/fasta-digs-cyclo-ecv) |
| Unclassified *CRESS* | [2020-07-15](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/tabular/eve/circoviridae/ecv-cress-side-data.tsv) | [2020-07-15](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/tree/master/sources/fasta-digs-cress-ecv) |

### **Paleovirus-specific schema extensions**

* * * * *

The paleovirus component of CRESS-GLUE extends GLUE's [**core schema**](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) to allow the capture of EVE-specific data. These schema extensions are defined in [**this file**](https://github.com/giffordlabcvr/CRESS-GLUE-EVE/blob/master/glue/core/cressSchemaExtensionsPaleovirus.glue) and comprise two additional tables: '**locus_data**' and '**refcon_data'**. Both tables are linked to the main '**sequence**' table via the 'sequenceID' field.

The '**locus_data**' table contains information pertaining to individual EVE sequences: e.g. species in which they occur, genome assembly version, genomic location(i.e. scaffold, location coordinates, and orientation).

The '**refcon_data**' table contains information pertaining to our ECV reference sequences, which we have constructed in an effort to reconstruct, as closely as possible, the sequences of the progenitor viruses that gave rise to EVEs.