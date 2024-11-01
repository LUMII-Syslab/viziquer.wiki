# Visualizing SPARQL Queries

ViziQuer can also be used for visualizing existing SPARQL queries.

By using this function you can convert a SPARQL query into its **visual representation** in the ViziQuer notation. This guide explains how to do it.

To start the visualization process:
1. Log in to [ViziQuer Playground](https://viziquer.app/), or your local ViziQuer environment
1. Enter a ViziQuer diagram view in a new or an existing Project.

## 1. Select a Project and a Diagram

Choose an existing Project or create a new Project to work with. 

For information on how to create a Project see [[Creating a New Project]].

<img width="458" alt="Screenshot: ViziQuer projects screen" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/6d6962b3-9894-4743-9768-622f9a78cb06">

In Project's Diagrams view, select an existing Diagram or create a new Diagram. 

In this guide we will use a new, empty Diagram.

*In Project's Diagrams view, you may also edit Project properties (click the "gear" icon to do that). Here you may specify the SPARQL endpoint on which to run the SPARQL query. It is optional for visualizing SPARQL queries but is necessary if you also want to run the query.*

## 2. Enter the SPARQL Query

Enter the SPARQL query that you want to visualize in the **SPARQL** pane at the bottom of the screen:

<img width="905" alt="Screenshot: ViziQuer SPARQL pane" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/0c612041-b11e-426d-b01b-0602528ca54b">

## 3. Visualize the Query

Right-click or Ctrl-click in an empty space on the Diagram view canvas and choose the menu option "Visualize SPARQL":

<img width="555" alt="Screenshot: Visualize SPARQL menu" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/df20a013-d1c8-4d96-b74d-0c926ca3886c">

&nbsp;

ViziQuer will display a visualization of this SPARQL query (in ViziQuer notation):

<img width="555" alt="image" src="https://github.com/LUMII-Syslab/viziquer/assets/39945/ba5605cc-b052-467b-8ea5-f320aafb04fd">

&nbsp;

The resulting visual SPARQL query can be executed by right-clicking or Ctrl-clicking on the main query node (displayed in orange) and choosing the "Execute SPARQL" menu option. *This will only work if the Project settings contain the URL of the SPARQL server.*

---

> The **SPARQL query visualization functionality** is described in ["Visual presentation of SPARQL Queries in ViziQuer"](http://ceur-ws.org/Vol-3023/paper12.pdf):
>
> [Čerāns K., Ovčiņņikova J., Grasmanis M, Lāce L. and Romāne A. Visual Presentation of SPARQL Queries in ViziQuer ](http://ceur-ws.org/Vol-3023/paper12.pdf) In Voila!2021, [CEUR Workshop Proceedings, Vol.3023](http://ceur-ws.org/Vol-3023/)

---

It is also possible to use the SPARQL visualization functionality **without logging** in and to **integrate the ViziQuer visualizer** with other tools.

> [ViziQuer + Sparklis integration](http://viziquer.lumii.lv/sparklis/) is an example of how the ViziQuer visualization functionality can be embedded in and integrated with other software using its API.
>
> For additional information on how to integrate ViziQuer with other tools see ["Integrating Sparklis and ViziQuer for Enhanced SPARQL Querying and Visualization"](https://ceur-ws.org/Vol-3508/paper4.pdf):
>
> Bojārs U., Ovčiņņikova J., Lāce L., Sproģis A., Grasmanis M., Čerāns K. Integrating Sparklis and ViziQuer for Enhanced SPARQL Querying and Visualization (2023). CEUR Workshop Proceedings, 3508, pp. 41-48.

---

## Additional Information

- [ViziQuer User Manual](https://viziquer.lumii.lv/VQ_UserManual.pdf)
- [ViziQuer Visual Notation Examples](https://viziquer.lumii.lv/DBPedia_ShortIntro.pdf)




