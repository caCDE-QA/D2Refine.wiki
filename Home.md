D2Refine wiki
=============
**D2Refine** - stands for Data Dictionary (DD) Refine is a platform on top of an open-source
tool called [__OpenRefine__](www.openrefine.org).  __OpenRefine__ (formerly Google Refine) is designed to work with complex messy data and to transform it from one form to another. The most powerful feature of OpenRefine is its simple spreadsheet like interface and able to work bidirectionally with most common data storage format like Comma Separated Values (CSV), Microsoft Excel and XML.  

D2Refine leverages OpenRefine's simple interface and hides complex transformations and reconciliation mechanisms from user and provides an easy way to view data dictionaries and to standardize them using standard controlled terminologies.  

* [Installation](https://github.com/caCDE-QA/D2Refine/wiki/D2Refine-Installation)
* [Development Environment](https://github.com/caCDE-QA/D2Refine/wiki/D2Refine-Development)

Current State
-------------
At this time, D2Refine offers transformations to [Archetype Definition Language (ADL)](http://www.openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) but soon it will provide complete implementation for [Archetype Modeling Language (AML)](http://www.omg.org/spec/AML) too.

D2Refine can be configured to work with any standard [Common Terminology Services 2 (CTS2)] (http://informatics.mayo.edu/cts2/index.php/Main_Page) service. A CTS2 service can provide the terminologies to standardize the data dictionary elements.  This process is called *Terminology Binding*.

Resources
---------
D2Refine employs the functionality provided by following libraries and provides functionality that extends the OpenRefine's Export menu.

- ADL 2 Core (https://github.com/openEHR/adl2-core)
Provides libaries for ADL Parser, Archetype Model, Reference Model, OpenEHR Reference Model Implementation.
- [CIMI Reference Model] (https://github.com/semantix/model-rm-opencimi). CIMI RM implementation augments ADL2 Core libraries, which comes with OpenEHR Reference Model.
- [ADLWorks] (https://github.com/semantix/ADLWorks) - a library provides a layer of convenience methods for easier ADL serialization.

Data dictionaries
-----------------
This section describes the three popular data dictionaries being studied for their standardization and harmonization and development of a Standard Template inspired from ADL and AML formalisms.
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