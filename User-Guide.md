This page describes how to use D2Refine Platform for viewing and transforming data dictionaries into clinical models.

The user of D2Refine plugins should have knowledge of OpenRefine and how to load and browse content from various resources.  The documentation on OpenRefine and few videos can be found on their web page to get <a href="http://openrefine.org" target="_blank">started</a>.

D2Refine works with data dictionaries, which comes from various formats that OpenRefine supports. Following example uses a dbGAP data dictionary, using its URL, to create an OpenRefine project. It is standardized using reconciliation features of OpenRefine and then transformed into a clinical model and eventually exported as a model described in OpenEHR's [Archetype Definition Language (ADL)](http://www.openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) format.  Even though the example also includes the same model in OMG [Archetype Modeling Language (AML)](http://www.omg.org/spec/AML), transformation of a data dictionary into AML model is still being implemented.

__Getting Data Dictionary content__
-  Once D2Refine is installed and configured, it should be accessible using the URL and default port of 3333 (The URL might be different if it is installed on a server with changed port number. Please consult the system administrator in that case).  

> ![OpenRefine URL](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/OpenRefine_URL.png)

- Create a project using URL of a data dictionary. A project can also be created by importing the document (in supported formats like Microsoft Excel, Comma (or Tab) Separated Values (CSV) Files etc.)

> ![Create Project with dbGAP DD URL](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Create_Project_URL.png)

- Choose granularity - data dictionary is list of variables, so we choose *variable*:

> ![Granularity](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Create_Project_Granularity.png)

- Project is created with the source (dbGAP DD), it shows list of variables in a tabular form and their organization as it comes from dbGAP:

> ![Browse DD Contents](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/dbGAPDD_Structure.png)

__Terminology Binding with CTS2 Services__

- D2Refine leverages the reconciliation feature of OpenRefine. Column values could be standardized with controlled terminologies through CTS2 Reconciliation Services.
The context menu for reconciliation can help *bind* a cell value to a term in controlled terminology.

> ![Reconciliation Menu](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Reconcile_menu.png)

- D2Refine comes with a default CTS2 Reconciliation Service named *D2Refine*.  This service is configured for [NCI LexEVS CTS2 Services](https://wiki.nci.nih.gov/display/LexEVS/LexEVS+6.x+CTS2).

> ![Reconciliation Dialog](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Reconcile_Dialog.png)

- Upon pressing the *Start Reconciling* button, D2Refine's CTS2 Reconciliation Service for the chosen column

> ![Reconciliation Progress](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Reconciliation.png)

- The reconciliation process returns with matches based on their *similarity* score. Current implementation calculates scores of matching of the phrase text (cell value) with its occurrence in term's name or description text.  The strength of match is determined by the [Levenshtein Algorithm](http://www.levenshtein.net) as implemented by Apache [Lucene](http://lucene.apache.org) (which provides the default implementation of this algorithm for LexEVS CTS2 Service).

> ![Matches1](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Matches1.png)

- Term binding is displayed by the vocabulary term text overlaying the original cell value:

> ![Matches2](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Matches2.png)

- A custom search for match can be launched by clicking on *Choose new match* link.  This pops up the search dialog for manual search using the same chosen CTS2 service:

> ![Custom Search](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/SearchMatchRequest.png)

__Adding a CTS2 reconciliation service__

- D2Refine plugin allows any CTS2 Service to be added as a reconciliation service.

> ![Custom Reconciliation Service](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/AddCTS2Service.png)

- All it needs is a name of the CTS2 service and its *base URL*:

> ![Custom Reconciliation Service](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/AddCTS2Service2.png)

- Once saved it shows up a new reconciliation service, which can be used to reconcile cell values to the newly added CTS2 Service:

> ![Custom Reconciliation Service2](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/AddCTS2Service3.png)

__Transforming into a CIMI ADL/AML archetype__

A data dictionary can be transformed and exported in CIMI formalism of describing it as a model. At this time a data dictionary can be exported as ADL model (one of the approved formalism by CIMI).  The model can be represented using either OpenEHR Reference Model or CIMI's own CIMI Reference Model.

> ![Export Extensions](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/ExportExtensions.png)

> <img src="https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/ExportMenu.png" width=400 height=400 />
