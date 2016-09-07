Reconciliation Services
-----------------------
* reconcile-csv: https://github.com/okfn/reconcile-csv
* http://okfnlabs.org/reconcile-csv/

```xml
* java -Xmx2g -jar reconcile-csv-0.1.2.jar <CSV-File> <Search Column> <ID Column>
* http://localhost:8000/reconcile
* cell.recon.match.id

$ java -Xmx2g -jar reconcile-csv-0.1.2.jar clinical_ug_ov-curated.csv tcga_name ncit_code
Starting CSV Reconciliation service
Point refine to http://localhost:8000 as reconciliation service
2015-11-01 00:38:48.548:INFO:oejs.Server:jetty-7.x.y-SNAPSHOT
2015-11-01 00:38:48.579:INFO:oejs.AbstractConnector:Started SelectChannelConnector@0.0.0.0:8000

```

Useful Links
------------
* NCIT CTS2 servcies: http://lexevs63cts2.nci.nih.gov/lexevscts2/codesystem/NCI_Thesaurus/version/15.09d/entity/C106950
* MDHT https://projects.eclipse.org/proposals/model-driven-health-tools
* EMF and UML2
  * http://download.eclipse.org/modeling/mdt/uml2/javadoc/5.0.0/
  * http://wiki.eclipse.org/MDT-UML2#Articles
  * https://www.eclipse.org/forums/index.php/t/151386/
  * https://wiki.eclipse.org/MDT/UML2/Getting_Started_with_UML2
  * http://wiki.eclipse.org/MDT/UML2/Introduction_to_UML2_Profiles
  * QVTo: https://wiki.eclipse.org/QVTo
  * http://www.programcreek.com/java-api-examples/index.php?api=org.eclipse.emf.common.util.EList
  * https://dzone.com/articles/emf-tips-accessing-model-meta
  * https://dzone.com/articles/creating-dynamic-emf-models
* OpenRefine: https://www.newschallenge.org/challenge/data/entries/improve-openrefine-s-extensibility-with-data-repository-and-processing-services
* OpenDataRise: https://github.com/opendatatrentino/OpenDataRise
* OpenDataRise Video: https://drive.google.com/file/d/0B3zPB8ad298hMHotTzhoQ3ozWjQ/view
