### Steps to Installing CRESS-GLUE

* * * * *

1. **Install GLUE Software Framework**: If you haven't already installed native GLUE, do so by following the [native installation instructions](http://glue-tools.cvr.gla.ac.uk/#/installation) on the GLUE website.

2. **Download the CRESS-GLUE Repository** Clone or download the CRESS-GLUE repository.

3. **Load or build the project**  The project can be installed by loading a prebuilt version, or via a local build process. The prebuilt database allows for quick setup, while the local build process allows for more customization.

### Loading the Prebuilt Project 

* * * * *

A prebuilt version of the CRESS-GLUE database is available in the repository, so you don’t need to build it locally. To load this database into your local MySQL system, use the following commands, adjusting to match your MySQL installation:

```
   gunzip cress_glue.sql.gz
   
   /usr/local/mysql/bin/mysql  --user=gluetools --password=glue12345 GLUE_TOOLS < cress_glue.sql
```

Once you have done this, start the GLUE command line interpreter and check to see if the project is there.

```
Mode path: /
GLUE> list project 
+==============+==========================================================================+
|     name     |                               description                                |
+==============+==========================================================================+
| cress        | A GLUE project for the circular Rep-encoding s...                        |
+==============+==========================================================================+
Projects found: 1
Mode path: /
GLUE> 
```

### Local Build Option 

* * * * *

If you prefer to build the project locally from scratch, follow these steps:

1. **Navigate to the CRESS-GLUE Directory** 

2. **Start the GLUE Command-Line Interpreter** 

3. **Build the Core Project** To build the core project run the following command:

```
   Mode path: /
   GLUE> run file buildCoreProject.glue
```

4. **Build Family-Level Extension Projects**: To incorporate a more extensive set of species run the following command:

```
Mode path: /
GLUE> run file buildFamilyLevelProjects.glue
```
