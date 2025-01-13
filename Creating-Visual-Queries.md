Visual query creation is available in the context of ViziQuer Projects. See [[Creating a New Project]] for a new project creation and [[Exploring Sample Projects]], if you want to start with some predefined project contents.

To start visual query creation, create a new query diagram first. For that, in the project diagrams view (the main window for the project), click on the "New diagram" button, choose 'Query' as the diagram type and enter the name of the new diagram.

# Create Visual Queries

In a query diagram the tabs for lists of classes, properties and individuals (from the data schema) will appear in the right sidebar. Double-click an item in a list to seed a query from it. 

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

## Run the visual query

Congratulations! – You have created your first ViziQuer query.

<img width="200" alt="Example ViziQuer visual query" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/af4b637a-ac3a-46a3-9a25-d942e1bfba0f">

Right-click or Ctrl-click on the query (orange rectangle) and choose:
- **Generate query SPARQL** – to generate a SPARQL query
- **Execute query** – to generate and execute the SPARQL query

The result will be shown in tabs at the bottom of the screen.

## View the result

The result – a SPARQL query (if you chose "Generate query SPARQL") or a result of its execution (if you chose "Execute query") – will appear at the bottom of the screen.

Here you can fine-tune the generated query if necessary.

Generated query:

<img width="484" alt="Generated SPARQL query" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/5a811084-ce2a-4da8-8a92-fd3c1842c8cc">

Query results:

<img width="900" alt="image" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/1cab9044-f8f0-4333-a4cd-731e368cf13e">

## Continue exploring

You can build more complex queries for searching for objects of multiple classes (nodes) connected by relationships, ...

<img width="200" alt="image" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/81edc42d-6dce-46ad-bb2a-c578c6323ace">

---
## Additional Information

- [ViziQuer User Manual](https://viziquer.lumii.lv/VQ_UserManual.pdf)
- [ViziQuer Visual Notation Examples](https://viziquer.lumii.lv/DBPedia_ShortIntro.pdf)
- [Visual Diagrammatic Queries in ViziQuer: Overview and Implementation](https://www.bjmc.lu.lv/fileadmin/user_upload/lu_portal/projekti/bjmc/Contents/11_2_07_Ovcinnikova.pdf)