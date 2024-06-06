# Visualizing SPARQL Queries

ViziQuer can also be used for visualizing existing SPARQL queries.

By using this function you can convert a SPARQL query into its **visual representation** in the ViziQuer notation. This guide explains how to do it.

To start the visualization process:
1. Log in to https://viziquer.app/
1. Enter a ViziQuer diagram view in a new or an existing Project.

---

It is also possible to use the **SPARQL visualization functionality** without logging in and to integrate the ViziQuer visualizer with other tools.

> [ViziQuer + Sparklis integration](http://viziquer.lumii.lv/sparklis/) is an example of how the ViziQuer visualization functionality can be embedded in and integrated with other software using its API.
>
> For additional information on how to integrate ViziQuer with other tools see ["Integrating Sparklis and ViziQuer for Enhanced SPARQL Querying and Visualization"](https://ceur-ws.org/Vol-3508/paper4.pdf):
>
> Bojārs U., Ovčiņņikova J., Lāce L., Sproģis A., Grasmanis M., Čerāns K. Integrating Sparklis and ViziQuer for Enhanced SPARQL Querying and Visualization (2023). CEUR Workshop Proceedings, 3508, pp. 41-48.

---

## 1. Create a new project

On the "Projects" screen, click the "New project" button and the "Create project" form will appear. 

In the "Create project" form choose to start an empty project:

<img width="500" alt="Screenshot: ViziQuer create project screen" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/83b47830-b1c9-488a-a0db-715aaed8d3cf">

Fill in at least the project Name field and click "OK".

## 2. Configure the project

Click on the newly created Project and you will see the **Diagrams view**. On this view, you can configure Project settings and work with Diagrams.

Next, configure Project settings by clicking the "gear" icon (Settings) at the top of the screen:

<img width="450" alt="Settings icon" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/d4166d52-96d9-485a-982d-1881fee437b6">

Choose at least the DSS Schema setting from the drop-down list. Other settings will get populated based on the chosen DSS Schema.

<img width="500" alt="Screenshot: project settings" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/0c850347-6a02-4db3-b4dd-b1ab5eb3221d">

> Note: You may also leave the DSS Schema setting blank and just configure the SPARQL Endpoint but in this case ViziQuer will lack schema information that is necessary for suggesting class and property names.

> If you need to work with a custom SPARQL endpoint please refer to the ["Knowledge Graph Schemas" section](https://github.com/LUMII-Syslab/viziquer/wiki/Getting-Started#knowledge-graph-schemas) of the "Getting Started" page.

## 3. Create a new diagram

Click on the "New diagram" button and enter the name of the new diagram.

The tabs for lists of classes, properties and individuals (from the data schema) will appear in the right sidebar. Double-click an item in a list to seed a query from it. 

<img width="400" alt="image" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/712b6b04-1fcb-4706-b53a-98c70637e140">

The new item will appear as an orange (query focus) node. Next, you can:
- click the newly created node and, in the right sidebar, set query properties such as the attributes to return from the query
- right-click or Ctrl-click on the node and choose an action from the context menu (e.g. to add a link to another node)

When selecting information about the node attributes or relations between nodes, ViziQuer offers *term auto-completion* by clicking Ctrl+Space.

<img width="500" alt="Right sidebar" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/8a93e855-cd54-4b17-9565-920a71370749">

Example of the context menu:

<img width="400" alt="Context menu" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/04484e78-52ef-493d-8c62-a505566cb2a0">

For additional information on various visual queries you can create with ViziQuer please see [ViziQuer User Manual](https://viziquer.lumii.lv/VQ_UserManual.pdf).

> Note: A diagram may contain multiple queries (connected graphs that start with orange rectangles – query "seed" nodes).

## 4. Run the visual query

Congratulations! – You have created your first ViziQuer query.

<img width="200" alt="Example ViziQuer visual query" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/af4b637a-ac3a-46a3-9a25-d942e1bfba0f">

Right-click or Ctrl-click on the query (orange rectangle) and choose:
- **Generate query SPARQL** – to generate a SPARQL query
- **Execute query** – to generate and execute the SPARQL query

The result will be shown in tabs at the bottom of the screen.

## 5. View the result

The result – a SPARQL query (if you chose "Generate query SPARQL") or a result of its execution (if you chose "Execute query") – will appear at the bottom of the screen.

Here you can fine-tune the generated query if necessary.

Generated query:

<img width="484" alt="Generated SPARQL query" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/5a811084-ce2a-4da8-8a92-fd3c1842c8cc">

Query results:

<img width="900" alt="image" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/1cab9044-f8f0-4333-a4cd-731e368cf13e">

## 6. Continue exploring

You can build more complex queries for searching for objects of multiple classes (nodes) connected by relationships, ...

<img width="200" alt="image" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/81edc42d-6dce-46ad-bb2a-c578c6323ace">

---

## Additional Information

- [ViziQuer User Manual](https://viziquer.lumii.lv/VQ_UserManual.pdf)
- [ViziQuer Visual Notation Examples](https://viziquer.lumii.lv/DBPedia_ShortIntro.pdf)




