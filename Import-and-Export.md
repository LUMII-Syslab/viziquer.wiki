# Project Export

A project (see [[Create a New Project]]) in ViziQuer can be exported to a .json file (Download Project icon in the Diagrams view). 

![Ekrānuzņēmums 2025-01-13 140750](https://github.com/user-attachments/assets/8979fb2c-b2e2-4b59-bae9-357a677fe965)

After pressing the icon the project file is prepared in the browser and offered to be saved into your local file system. Please be patient with the download of larger project files.

The information to be exported with a project involves the project diagram structure, as well as the projects' parameters (DSS schema and others).

The project export can be used for backup purposes, as well as for transferring the project from one ViziQuer environment to another one.

# Project Import

To create a working project by means of the project import, please make sure that a corresponding data schema (DSS schema) needed for the project is available on the ViziQuer data server (by importing the project back to the same server, where it has been exported from, the data schema most likely will be there, if it is not explicitly deleted).

An exported project file can be imported into ViziQuer in the following two steps:
1) Create a new project (no need to specify any particular data schema, it is going to be overriden), and
2) In the Diagrams view of the project activate the Upload Project icon

![Ekrānuzņēmums 2025-01-13 140803](https://github.com/user-attachments/assets/ed00912b-b67f-4337-9cf3-8063c853d35b)

Upon pressing the icon a choice of uploading the project from a File, URL, or list of built-in sample projects shall appear.

To upload a .json file from your local file system, activate File and then choose the desired file from the system dialogue.

After importing the project file, the diagrams from the imported project shall be added to the list of the diagrams of the created project and the settings of the project shall be overriden by the settings of the imported project.

N.B. If the name of the data schema in the imported project does not match exactly the name of the data schema on the server where the data is imported to, the DSS Schema parameter after the import shall be empty and the tool functionality shall be limited. If the data schema exists on the server under different name, set the DSS Schema parameter manually after the import (it might be a good idea to check the DSS Schema parameter after the project import in any case).

N.B.2. If the ViziQuer configuration on the server is different from the configuration of the diagram on the server where it has been exported from, the common elements from both configurations shall be aligned. In the rare case, if there are elements in the configuration used to create the diagram that do no longer exist in the server configuration, these elements may be lost (similar principles apply also in migrating the projects from one configuration to another).
