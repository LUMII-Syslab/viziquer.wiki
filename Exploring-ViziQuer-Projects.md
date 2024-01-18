# Exploring ViziQuer Projects

This guide explains users how to start using ViziQuer and how to explore sample projects provided with ViziQuer.

For the rest of this guide we will use the **Europeana sample project**.

## 1. Log in to ViziQuer

To start using ViziQuer log in to https://viziquer.app/

Sign up if you do not have an account yet.

For signing up any e-mail-like string will work as an account name, e-mail verification is not performed.

Next, you will see the "Projects" screen (this screen can also be accessed by choosing "Projects" in the left sidebar).

## 2. Create a new project

On the "Projects" screen, click the "New project" button and the "Create project" form will appear. 

In the "Create project" form you can choose: 
- to start an empty project or
- to initialize your project by using a predefined configuration (e.g., 'Initialise by DBPedia sample project' or 'Initialise by Europeana sample project).

<img alt="Screenshot: ViziQuer create project screen" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/832d4929-915d-4f93-b113-821c34550926" height=600>

For the rest of this document we will use the **Europeana sample project**. Create a new project, choosing the "Initialise by Europeana sample project" option (radio button), and proceed to the next step.

If you wish to create an empty project instead, fill in at least the project Name field and click "OK".

> Starting a new ViziQuer project is described here (ToDo: create a document + add a link)

> When you create an empty project, its contents can be uploaded (using the 'Upload Project' button) later from a sample project file or URL.

> To create a new diagram in an empty project, click on the diagram pane. The tabs for classes, properties and individuals shall be to the right. Double-click an item in a list to seed a query from it.

## 3. Select a diagram to work with

Click on the newly created Project and you will see the **Diagrams view**. Choose a diagram to work with.

Here you can: 
- explore the example queries included in the sample project
- create new queries

<img width="800" alt="ViziQuer diagrams view" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/9a5e2c44-0e64-4e77-b3aa-6ebac112f76e">


If you want to create new queries (to the Europeana SPARQL endpoint in this case) you can choose to work in a new diagram (choose the "New Working Area" diagram or click the "New diagram" button).

> Working with creating new queries is described here (ToDo: add a link)

> In essence: The tabs for classes, properties and individuals shall be to the right. Double-click an item in a list to seed a query from it.

Another option is exploring the queries predefined in the sample project. The Europeana project offers two diagrams: "Example (Europeana PRO)" and "Initial_Example_Analyzed".

Let's select the diagram **"Initial_Example_Analyzed"**.

## 4. Explore the Visual Queries

A diagram may contain multiple queries (connected graphs that start with orange rectangles – query "seed" nodes). 

Right-click on the query (orange rectangle) you are interested in and choose:
- **Generate query SPARQL** – to generate a SPARQL query
- **Execute query** – to generate and execute the SPARQL query

<img width="480" alt="ViziQuer visual query example" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/c92f26d9-6e20-4ec8-add8-cfd0871f6a5d">

The result will be shown at the bottom of the screen.

## 5. View the Result

The result – a SPARQL query (if you chose "Generate query SPARQL") or a result of its execution (if you chose "Execute query") – will appear at the bottom of the screen.

Here you can fine-tune the generated query if necessary.

Generated query:

<img width="449" alt="Generated SPARQL query" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/00bb13ba-69c5-406b-8f03-a0652b08668b">

Query results:

<img width="986" alt="SPARQL query results" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/42eb4e55-deeb-40e2-916a-bb26d663530b">

---

## Additional Information

- [Main ViziQuer page](https://viziquer.lumii.lv/)








