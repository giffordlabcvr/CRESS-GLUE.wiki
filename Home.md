Welcome to the **CRESS-GLUE** User Guide!

### Project Overview

* * * * *

CRESS-GLUE is a specialized resource designed to support the comparative genomic analysis of circular Rep-encoding single-stranded DNA (CRESS DNA) viruses (phylum Cressdnaviricota), developed using the **[GLUE software framework](https://github.com/giffordlabcvr/gluetools)**.

This resource leverages the GLUE software framework, providing an efficient, standardized platform for analyzing viral genomes. By integrating sequences, annotations, and relational data into a comprehensive, extensible system, CRESS-GLUE facilitates advanced computational analysis, reducing the need for manual data handling and enabling researchers to focus on scientific discovery.

This **CRESS-GLUE**  project can be extended with additional layers, including **[CRESS-GLUE-EVE](https://github.com/giffordlabcvr/CRESS-GLUE-EVE)**, which adds CRESS DNA virus-derived **endogenous viral elements (EVEs)**.

### Key Features

* * * * *

1.  **Comprehensive Genomic Database**: CRESS-GLUE integrates a curated collection of CRESS DNA virus genome sequences from various species, providing a robust foundation for comparative genomics research.

2.  **GLUE Framework Integration**: Built on the GLUE software framework, CRESS-GLUE offers an extensible platform for efficient, standardized, and reproducible computational genomic analysis of CRESS DNA viruses. The GLUE framework links sequences with complex metadata, allowing for rich, context-driven queries and analyses. It supports customizable genomic analyses tailored to specific research questions, allowing flexibility in research design.

3.  **Standardized Data Formats**: All genomic data, including sequences, alignments, and annotations, are standardized, ensuring consistency and interoperability across analyses. The resource includes fully-annotated reference sequences for CRESS DNA virus species, providing a robust foundation for comparative research. All sequences use the coordinate space of a chosen reference sequence, maintaining consistency across analyses. Alignments constructed at distinct taxonomic levels are linked via a common set of reference sequences, facilitating genomic comparisons.

4.  **Built for Comparative Genomics**: Sequence data in CRESS-GLUE is organized in a phylogenetically-structured manner, allowing users to explore evolutionary relationships more completely. Richly anotated reference sequences enable rigorous comparative genomic analysis related to conservation, adaptation, structural context, and genotype-to-phenotype associations.

5.  **Efficient and Reproducible Data Management**: CRESS-GLUE enhances efficiency through the reuse of high-value data items, such as multiple sequence alignments, while ensuring reproducibility by providing a platform for sharing standardized analyses.

### Getting Started

* * * * *

To begin using CRESS-GLUE for comparative genomic analysis, follow these steps:

1. **Install GLUE**: First, install the GLUE software framework, which forms the backbone of Parvovirus-GLUE. You can either opt for a native installation or use Docker, depending on your preferences and system setup.

2. **Download and Build/Import the Core Project**: Once GLUE is installed, download and build/import the CRESS-GLUE core project, which contains the essential parvovirus sequences, annotations, and alignment data. After downloading, import the core project into GLUE to start working with the data.

3. **Optionally Build/Import Family Extensions**: Expanded sets of taxa representing specific CRESS DNA families can be imported.

4. **Build additional project layers**: CRESS-GLUE can be extended with additional project layers, which contain specific datasets and analysis tools. For example, the CRESS-GLUE-EVE extension integrates endogenous viral element (EVE) sequences derived from CRESS DNA viruses.


* * * * *



