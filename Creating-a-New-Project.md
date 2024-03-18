# Creating a New Project

This guide explains users how to start using ViziQuer by creating a new project.

## 1. Log in to ViziQuer

To start using ViziQuer log in to https://viziquer.app/

Sign up if you do not have an account yet.

For signing up any e-mail-like string will work as an account name, e-mail verification is not performed.

Next, you will see the "Projects" screen (this screen can also be accessed by choosing "Projects" in the left sidebar).

## 2. Create a new project

On the "Projects" screen, click the "New project" button and the "Create project" form will appear. 

In the "Create project" form choose to start an empty project:

<img width="500" alt="Screenshot: ViziQuer create project screen" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/83b47830-b1c9-488a-a0db-715aaed8d3cf">

Fill in at least the project Name field and click "OK".

## 3. Configure the project

Click on the newly created Project and you will see the **Diagrams view**. On this view, you can configure Project settings and work with Diagrams.

Next, configure Project settings by clicking the "gear" icon (Settings) at the top of the screen:

<img width="450" alt="Settings icon" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/d4166d52-96d9-485a-982d-1881fee437b6">

Choose at least the DSS Schema setting from the drop-down list. Other settings will get populated based on the chosen DSS Schema.

<img width="500" alt="Screenshot: project settings" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/0c850347-6a02-4db3-b4dd-b1ab5eb3221d">

> Note: You may also leave the DSS Schema setting blank and just configure the SPARQL Endpoint but in this case ViziQuer will lack schema information that is necessary for suggesting class and property names.

> If you need to work with a custom SPARQL endpoint please refer to the ["Knowledge Graph Schemas" section](https://github.com/LUMII-Syslab/viziquer/wiki/Getting-Started#knowledge-graph-schemas) of the "Getting Started" page.

## 3. Select a diagram

Click on the newly created Project and you will see the **Diagrams view**. Choose a diagram to work with.

> To create a new diagram in an empty project, click on the diagram pane. The tabs for classes, properties and individuals shall be to the right. Double-click an item in a list to seed a query from it.



Here you can: 
- explore the example queries included in the sample project
- create new queries

<img width="800" alt="ViziQuer diagrams view" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/9a5e2c44-0e64-4e77-b3aa-6ebac112f76e">


If you want to create new queries (to the Europeana SPARQL endpoint in this case) you can choose to work in a new diagram (choose the "New Working Area" diagram or click the "New diagram" button).

> Working with creating new queries is described here (ToDo: add a link)

> In essence: The tabs for classes, properties and individuals shall be to the right. Double-click an item in a list to seed a query from it.

Another option is exploring the queries predefined in the sample project. The Europeana project offers two diagrams: "Example (Europeana PRO)" and "Initial_Example_Analyzed".

Let's select the diagram **"Initial_Example_Analyzed"**.

## 4. Explore the visual queries

A diagram may contain multiple queries (connected graphs that start with orange rectangles – query "seed" nodes). 

Right-click on the query (orange rectangle) you are interested in and choose:
- **Generate query SPARQL** – to generate a SPARQL query
- **Execute query** – to generate and execute the SPARQL query

<img width="480" alt="ViziQuer visual query example" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/c92f26d9-6e20-4ec8-add8-cfd0871f6a5d">

The result will be shown at the bottom of the screen.

## 5. View the result

The result – a SPARQL query (if you chose "Generate query SPARQL") or a result of its execution (if you chose "Execute query") – will appear at the bottom of the screen.

Here you can fine-tune the generated query if necessary.

Generated query:

<img width="449" alt="Generated SPARQL query" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/00bb13ba-69c5-406b-8f03-a0652b08668b">

Query results:

<img width="986" alt="SPARQL query results" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/42eb4e55-deeb-40e2-916a-bb26d663530b">

---

## Additional Information

- [ViziQuer project page](https://viziquer.lumii.lv/)




