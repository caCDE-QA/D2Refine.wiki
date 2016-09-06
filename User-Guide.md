This page describes how to use D2Refine Platform for viewing and transforming data dictionaries into clinical models.

The user of D2Refine plugins should have knowledge of OpenRefine and how to load and browse content from various resources.  The documentation on OpenRefine and few videos can be found on their web page to get <a href="http://openrefine.org" target="_blank">started</a>.

D2Refine works with data dictionaries, which comes from various formats that OpenRefine supports. Following example uses a dbGAP data dictionary, using its URL, to create an OpenRefine project. It is standardized using reconciliation features of OpenRefine and then transformed into a clinical model and eventually exported as a model described in OpenEHR's [Archetype Definition Language (ADL)](http://www.openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) format.  Even though the example also includes the same model in OMG [Archetype Modeling Language (AML)](http://www.omg.org/spec/AML), translating a data dictionary into AML model still being implemented.

-  Once D2Refine is installed and configured, it should be accessible using the URL and default port of 3333 (The URL might be different if it is installed on a server with changed port number. Please consult the system administrator in that case).  

> ![OpenRefine URL](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/OpenRefine_URL.png)

- Create a project using URL of a data dictionary. A project can also be created by importing the document (in supported formats like Microsoft Excel, Comma (or Tab) Separated Values (CSV) Files etc.)

> ![Create Project with dbGAP DD URL](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Create_Project_URL.png)

- Choose granularity - data dictionary is list of variables, so we choose *variable*:

> ![Granularity](https://github.com/caCDE-QA/D2Refine/blob/master/docs/img/Create_Project_Granularity.png)
