This guide explains users how to create a new project in ViziQuer, where the visual schema diagrams and diagrams with visual queries can be created.

To start using ViziQuer, log in to [ViziQuer Playground](https://viziquer.app) or your [[Local Installation]], see [[Getting Started]] for the login guidelines, if needed.


# Create a New Project

A project is a collection of visual schema and query diagrams. To enable the visual schema drawing and the visual query creation, the project needs to have  a provided data schema (DSS schema), stored in the ViziQuer support database (technically - served by a Data Shape Server, DSS).

[ViziQuer Playground](https://viziquer.app) has a list of data schemas pre-loaded. In [[Local Installation]] the local installation administrator needs to make sure that the desired schema is available in the DSS database.

The data schema parameter can be set up during the project creation time (e.g., by selecting the needed DSS schema from the project creation dialogue), or it can be set later within project's property dialogue.

## 1. Create a new project

On the "Projects" screen, click the "New project" button and the "Create project" form will appear. 

In the "Create project" form follow one of the three options:
- A. Choose a data schema (DSS Schema) from the offered schema options
- B. Select a pre-defined example project (if available), or
- C. Choose to start an empty project and enter the project name (leave the project configuration for later):

<img width="500" alt="Screenshot: ViziQuer create project screen" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/83b47830-b1c9-488a-a0db-715aaed8d3cf">

Click "OK".

Click on the newly created Project and you will see the **Diagrams view**. On this view, you can work with diagrams and fine-tune the Project configuration settings, if necessary.

## 2. Configure the project (optional)

To configure (fine-tune) the Project settings, click the "gear" icon (Settings) at the top of the screen:

<img width="450" alt="Settings icon" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/d4166d52-96d9-485a-982d-1881fee437b6">

Choose at least the DSS Schema setting from the drop-down list. Other settings will get populated based on the chosen DSS Schema.

<img width="500" alt="Screenshot: project settings" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/0c850347-6a02-4db3-b4dd-b1ab5eb3221d">

> Note: You may also leave the DSS Schema setting blank and just configure the SPARQL Endpoint but in this case ViziQuer will lack schema information that is necessary for suggesting class and property names.

> If you need to work with a custom SPARQL endpoint please refer to the ["Knowledge Graph Schemas" section](https://github.com/LUMII-Syslab/viziquer/wiki/Getting-Started#knowledge-graph-schemas) of the "Getting Started" page.

Once a project has been created, there are options of [[Creating Visual Queries]] and Exploring [[Visual Schema Diagrams]].

## 3. Modifying the project's Data Schema (Advanced)

The data schema of the project can be changed within the project's Settings dialogue. It is possible that different diagrams in the project are created in the context of different data schemas (this can be relevant, for instance, when collections of schema visualizations are created as sets of diagrams in a single project). Still, for each diagram to work in its data environment, this data environment needs to be set up, using the project's Parameters dialogue.

# Additional Information

- Consider Wiki [[Home]] for further options in visual schema drawing and visual query creation.

- [ViziQuer User Manual](https://viziquer.lumii.lv/VQ_UserManual.pdf)
- [ViziQuer Visual Notation Examples](https://viziquer.lumii.lv/DBPedia_ShortIntro.pdf)




