# Local Setup of ViziQuer

There are two ways of setting up and running ViziQuer locally:
* using [ViziQuer Tools](https://github.com/LUMII-Syslab/viziquer-tools) docker-based environment, and
* installing the ViziQuer tool suite components individually (advanced).

Each of these options would allow:
* To build schemas and queries over SPARQL endpoints that do not have their schemas preloaded on [ViziQuer Playground](https://viziquer.app),
* Obtain and environment, where you are in charge of the created schemas, projects (involving schema diagrams and queries) and users.

The second option may be more convenient:
* To participate in the development of ViziQuer

Both options follow the same architecture and both of them require obtaining the data schemas that are used to support the schema diagrams and visual query auto-completion in the ViziQuer tool (cf. [[Schema Extraction]]).

There are known clones of the [ViziQuer Tools](https://github.com/LUMII-Syslab/viziquer-tools) repository:
- [ViziQuer Tools LOD24]([ViziQuer Tools](https://github.com/LUMII-Syslab/viziquer-tools) involving schemas of 24 prominent Linked Open Data data sets, and
- [ViziQuer Tools KG](https://github.com/LUMII-Syslab/viziquer-tools-kg) involving examples of using ViziQuer internal structures as Knowledge Graph.

## Architecture

The ViziQuer tool suite consists of:

* [ViziQuer](https://github.com/LUMII-Syslab/viziquer) visual query tool itself
* [Data Shape Server (DSS)](https://github.com/LUMII-Syslab/data-shape-server) for serving the data schemata to ViziQuer
  * DSS stores its data in a PostgreSQL database which also needs to be present
* The [utility for data schema extraction](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor) from a SPARQL endpoint (OBIS Schema extractor) and the utility for storing the data in the DSS schema database (provided within the DSS repository), see [[Schema Extraction]] for details.

[ViziQuer Tools](https://github.com/LUMII-Syslab/viziquer-tools) (and its clones) provide wrappers involving ViziQuer, DSS and its PostGres database, as well as shorthands for initialization with built-in data schemas and (optionally) the sample projects.

## Installation

Please follow the guidelines of installing and running [ViziQuer Tools](https://github.com/LUMII-Syslab/viziquer-tools) from its [GitHub repository](https://github.com/LUMII-Syslab/viziquer-tools), or

Please follow instructions for manual [ViziQuer](https://github.com/LUMII-Syslab/viziquer) and [Data Shape Server (DSS)](https://github.com/LUMII-Syslab/data-shape-server) installation and configuration at their repositories.

Please note that in either option the schema database needs to be filled with the schemas of interest, as described in [[Schema Extraction]]. The clones of [ViziQuer Tools](https://github.com/LUMII-Syslab/viziquer-tools) may have some data schemas pre-installed. The data schemas can be transferred among ViziQuer installations on the database management level.

## Running the tools

Upon the successful installation (in either option) and startup (either as a docker container, or as a meteor application), the tool environment is available via web browser at the specified port (e.g. localhost:3000), where the users can sign up.

Note that the first user to sign up to the new instance will get administrator rights (the rights to manage tool configurations).

After the sign up and sign in, the user can create projects ([[Creating a New Project]]) and work with schema diagrams and queries therein (cf. Wiki [Home](https://github.com/LUMII-Syslab/viziquer/wiki/Home) for available options described).

## Additional Information

Information about the architecture of the ViziQuer tool can be found at:

* J. Ovčiņņikova, A. Šostaks, K. Čerāns. *[Visual Diagrammatic Queries in ViziQuer: Overview and Implementation](https://www.bjmc.lu.lv/fileadmin/user_upload/lu_portal/projekti/bjmc/Contents/11_2_07_Ovcinnikova.pdf)*. Baltic J. Modern Computing, Vol. 11 (2023), No. 2, 317-350.