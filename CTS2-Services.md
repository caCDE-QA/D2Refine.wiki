D2Refine uses and extends OpenRefine's feature of Reconciliation Services. Any standard [Common Terminology Services 2 (CTS2)] (http://informatics.mayo.edu/cts2/index.php/Main_Page) service can be added just like any other reconciliation service you would add to OpenRefine.

D2Refine provides an in-built (already configured) reconciliation service named *'D2Refine'* to connect to [NCI's LexEVS CTS2 Service](https://wiki.nci.nih.gov/display/LexEVS/LexEVS+6.x+CTS2) to access and reconcile against NCI Vocabularies.

Example of CTS2 REST Implementations:

Service Name|Base URL
------------|--------
NCI LexEVS CTS2 Services|http://lexevscts2.nci.nih.gov/lexevscts2  
Py4CTS2|http://informatics.mayo.edu/py4cts2/

Examples:

Code Systems:  
http://lexevscts2.nci.nih.gov/lexevscts2/codesystemversions?format=xml    
http://informatics.mayo.edu/py4cts2/license/?from_page=/codesystems  
http://informatics.mayo.edu/py4cts2/codesystem/SNOMED_CT  

Term/Entity:  
http://informatics.mayo.edu/py4cts2/codesystem/SNOMED_CT/version/20150131/entity/74400008  
http://lexevscts2.nci.nih.gov/lexevscts2/entities?matchvalue=aa&format=xml  
