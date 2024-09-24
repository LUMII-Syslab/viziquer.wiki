# Local Installation of ViziQuer

There are two main use cases for a local installation of ViziQuer:

* To query your own set of SPARQL endpoints that do not have their schemas preloaded on [viziquer.app](https://viziquer.app)
* To participate in the development of ViziQuer

## Architecture

The ViziQuer tool suite consists of:

* ViziQuer visual query tool itself
* [Data Shape Server (DSS)](https://github.com/LUMII-Syslab/data-shape-server) for serving the data schemata to ViziQuer
  * DSS stores its data in a PostgreSQL database which also needs to be present
* The [utility for data schema extraction](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor) from a SPARQL endpoint (OBIS Schema extractor) and the utility for storing the data in the DSS schema database (provided within the DSS repository), see [[Schema Extraction]] for details.

## Data Shape Server (DSS)

The Data Shape Server serves a stored knowledge graph schema information (classes, properties and their connections) to ViziQuer.

In order to run ViziQuer, DSS needs to be installed and running. 

Please follow installation instructions in the [Data Shape Server repository](https://github.com/LUMII-Syslab/data-shape-server).

## Installing ViziQuer

Prerequisites:

* Download and install Meteor framework following instructions at https://www.meteor.com/install

Instructions for installing ViziQuer:

1. Clone ViziQuer github repository
1. Change to the `./viziquer/app` directory of the cloned repository
1. Create `.env` file based on the `sample.env` file provided. It should contain the URL of the DSS server, e.g. `SCHEMA_SERVER_URL=http://localhost:3344/api`
1. Execute the command `meteor npm ci` to install the required packages
1. To run the ViziQuer tool, type `meteor` in the ViziQuer directory. To run on a specific port: `meteor --port 4000`.

## Using ViziQuer

Open the ViziQuer tool in a web browser, e.g., `localhost:3000`.

Now you can create a new user and start using ViziQuer (see [[Getting Started]]).
* Start a new ViziQuer project by pressing the "New project" button

The first user to sign up to the new instance will get administrator rights (the rights to manage tool configurations).

## Additional Information

Information about the architecture of the ViziQuer tool can be found at:

* J. Ovčiņņikova, A. Šostaks, K. Čerāns. *[Visual Diagrammatic Queries in ViziQuer: Overview and Implementation](https://www.bjmc.lu.lv/fileadmin/user_upload/lu_portal/projekti/bjmc/Contents/11_2_07_Ovcinnikova.pdf)*. Baltic J. Modern Computing, Vol. 11 (2023), No. 2, 317-350.