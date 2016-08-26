The three popular data dictionaries studied for their standardization, harmonization and development of a Standard Template.  The Standard Template is inspired from CIMI AML's UML Profiles for Constraint, Reference Model and Terminology Bindings.
- [dbGAP](http://www.ncbi.nlm.nih.gov/gap) - The database of Genotypes and Phenotypes
  * Either search at main page https://www.ncbi.nlm.nih.gov/gap or use the advanced search page at https://www.ncbi.nlm.nih.gov/projects/gapsolr/facets.html
  * The dataset definition of a dbGAP study can be found by clicking on *Datasets* tab on the study page.
  * You can now click on *'Download Data Dictionary'* link to download the Data Dictionary locally or use the URL directly when creating a project in OpenRefine.
  * The dbGAP data dictionaries are published in XML format.
- [PheKB](https://phekb.org/) - The Phenotype KnowledgeBase
  * Select a Phenotype by searching at https://phekb.org/phenotypes
  * For a selected Phenotype, The *'Data Dictionary'* tab shows available data dictionaries.
  * These data dictionaries are published in Comma Separated Values (CSV) files and can be opened in Microsoft Excel to review and can be imported into OpenRefine to process and work with D2Refine.
- [TCGA](https://tcga-data.nci.nih.gov/docs/publications/tcga/) - The Cancer Genome Atlas
  * TCGA Data Portal is at https://tcga-data.nci.nih.gov/docs/publications/tcga/
  * TCGA XML Schemas are published at https://ncisvn.nci.nih.gov/svn/tcgainformatics/tcga-qc/trunk/TCGA-Core/binfs/bcr/.  These schemas define the data in the datasets (instance data *see next bullet point*) availble to download from TCGA's Genomic Data Commons.  We use these schemas to transform them to ADL or AML.
  * If needed, TCGA Instance data can be found at [NIH Genomic Data Commons Data Portal](https://gdc-portal.nci.nih.gov/)
    *  At this portal we can slide-n-dice our search parameters to get access to the instance data conformed to the TCGA Schemas.  Click on *'Files'* tab on the left and select *'BCR XML'* format to download XML files.
    * You will not need the instance data to work with D2Refine.
- Standard Template - This template is being created for D2Refine and will harmonize three data dictionaries import and transformation soon.  The Standard Template is based on Archetype Modeling Language (AML)](http://www.omg.org/spec/AML).