# Local Installation of ViziQuer

There are two main use cases for a local installation of ViziQuer:

* To query your own set of SPARQL endpoints that do not have their schemas preloaded on [viziquer.app](https://viziquer.app)
* To participate in the development of ViziQuer

## Architecture

The ViziQuer tool suite consists of:

* ViziQuer visual query tool itself
* [Data Shape Server (DSS)](https://github.com/LUMII-Syslab/data-shape-server) for serving the data schemata to ViziQuer
  * DSS stores its data in a PostgreSQL database which also needs to be present
* The [utility for data schema extraction](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor) from a SPARQL endpoint (OBIS Schema extractor) and the utility for storing the data in the DSS schema database (provided within the DSS repository)

> Additional information about the architecture of the ViziQuer tool can be found in:
> * J. Ovčiņņikova, A. Šostaks, K. Čerāns. *[Visual Diagrammatic Queries in ViziQuer: Overview and Implementation](https://www.bjmc.lu.lv/fileadmin/user_upload/lu_portal/projekti/bjmc/Contents/11_2_07_Ovcinnikova.pdf)*. Baltic J. Modern Computing, Vol. 11 (2023), No. 2, 317-350.