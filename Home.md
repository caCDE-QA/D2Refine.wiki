**D2Refine** - stands for *Data Dictionary (DD) Refine*, is a platform on top of an open-source
tool called [__OpenRefine__](www.openrefine.org).  __OpenRefine__ (formerly Google Refine) is designed to work with complex messy data and to transform it from one form to another. The most powerful feature of OpenRefine is its simple spreadsheet like interface and able to work bidirectionally with most common data storage format like Comma Separated Values (CSV), Microsoft Excel and XML.  

D2Refine leverages OpenRefine's simple interface and hides complex transformations and reconciliation mechanisms from user and provides an easy way to view data dictionaries and to standardize them using standard controlled terminologies. 
* [Installation](https://github.com/caCDE-QA/D2Refine/wiki/D2Refine-Installation) 
* [__D2Refine User Guide__](https://github.com/caCDE-QA/D2Refine/wiki/User-Guide)
* [Development Environment](https://github.com/caCDE-QA/D2Refine/wiki/Development-Environment)
* [Data Dictionaries](https://github.com/caCDE-QA/D2Refine/wiki/Data-Dictionaries)
* [CTS2 Services](https://github.com/caCDE-QA/D2Refine/wiki/CTS2-Services)
* [Architecture](https://github.com/caCDE-QA/D2Refine/wiki/Architecture)

Current State
-------------
As of August 2016, D2Refine offers transformations to [Archetype Definition Language (ADL)](http://www.openehr.org/releases/AM/latest/docs/ADL2/ADL2.html) but soon it will provide complete implementation for [Archetype Modeling Language (AML)](http://www.omg.org/spec/AML) too.

D2Refine can be configured to work with any standard [Common Terminology Services 2 (CTS2)] (http://informatics.mayo.edu/cts2/index.php/Main_Page) service. A CTS2 service can provide the terminologies to standardize the data dictionary elements.  This process is called *Terminology Binding*.

Resources
---------
D2Refine employs the functionality provided by following libraries and provides functionality that extends the OpenRefine's Export menu.

- ADL 2 Core (https://github.com/openEHR/adl2-core)
Provides libaries for ADL Parser, Archetype Model, Reference Model, OpenEHR Reference Model Implementation.
- [CIMI Reference Model] (https://github.com/semantix/model-rm-opencimi). CIMI RM implementation augments ADL2 Core libraries, which comes with OpenEHR Reference Model.
- [ADLWorks] (https://github.com/semantix/ADLWorks) - a library provides a layer of convenience methods for easier ADL serialization.
