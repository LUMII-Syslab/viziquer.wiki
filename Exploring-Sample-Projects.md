# Exploring Sample Projects

This guide explains users how to explore sample projects provided on [ViziQuer Playground](https://viziquer.app). Sample projects can be installed on local installation, as well, as described in [[Local Installation]].

For exploration of projects that are provided as .json files outside the visual environment, consult 'Project Import' section of [[Import and Export]].

For the rest of this guide we will use the **Europeana sample project**.

To start using ViziQuer log in to [ViziQuer Playground](https://viziquer.app), see [[Getting Started]] for the login guidelines, if needed.

## 1. Create a new sample project

On the "Projects" screen, click the "New project" button and the "Create project" form will appear. 

In the "Create project" form you can choose: 
- to start an empty project (by providing the project's name, or DSS schema information; see [[Creating a New Project]]), or
- to initialize your project by using a predefined configuration and diagram examples (e.g., 'Initialise by DBPedia sample project' or 'Initialise by Europeana sample project').

<img alt="Screenshot: ViziQuer create project screen" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/832d4929-915d-4f93-b113-821c34550926" height=600>

To explore the sample projects, choose the second option (initialize by some sample project).

For the rest of this document we will use the **Europeana sample project**. Create a new project, choosing the "Initialise by Europeana sample project" option (radio button), and proceed to the next step.

The sample project shall be created as a new project, with the contents copied from the original sample project, so you shall have full query execution, diagram creation and editing rights over it.

If you wish to create an empty project instead, fill in at least the project Name field and click "OK". See [[Creating a New Project]] for more information.

## 2. Select a diagram

Clicking on the newly created Project will bring you into the **Diagrams view** of the project. Please be patient with the initial loading of the project, especially in the case of larger project diagrams. Choose a diagram to work with.

Here you can: 
- explore the example queries included in the sample project
- create new queries

<img width="700" alt="ViziQuer diagrams view" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/9a5e2c44-0e64-4e77-b3aa-6ebac112f76e">


If you want to create new queries (to the Europeana SPARQL endpoint in this case) you can choose to work either in an existing diagram, or in a new diagram (choose the "New Working Area" diagram or click the "New diagram" button).

See [[Creating Visual Queries]] for more information about creating new queries.

Another option is exploring the queries provided in the sample project. The Europeana project offers two diagrams: "Example (Europeana PRO)" and "Initial_Example_Analyzed".

Let's select the diagram **"Initial_Example_Analyzed"**.

## 3. Explore the visual queries

A diagram may contain multiple queries (connected graphs that start with orange rectangles – query "seed" nodes). 

Right-click on the query (orange rectangle) you are interested in and choose:
- **Generate query SPARQL** – to generate a SPARQL query
- **Execute query** – to generate and execute the SPARQL query

<img width="480" alt="ViziQuer visual query example" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/c92f26d9-6e20-4ec8-add8-cfd0871f6a5d">

The result will be shown at the bottom of the screen.

## 4. View the result

The result – a SPARQL query (if you chose "Generate query SPARQL") or a result of its execution (if you chose "Execute query") – will appear at the bottom of the screen.

Here you can fine-tune the generated query if necessary.

Generated query:

<img width="449" alt="Generated SPARQL query" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/00bb13ba-69c5-406b-8f03-a0652b08668b">

Query results:

<img width="986" alt="SPARQL query results" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/42eb4e55-deeb-40e2-916a-bb26d663530b">

---

## Additional Information

- Consider Wiki [[Home]] for further options in visual schema drawing and visual query creation.




