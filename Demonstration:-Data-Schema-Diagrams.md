## Background

ViziQuer is a tool for visual exploration and queries over RDF datasets. It allows users to visualize the data schema diagrams and visually construct and execute rich SPARQL queries.

- ViziQuer website: https://viziquer.lumii.lv/
- ViziQuer Playground: https://viziquer.app/
- ViziQuer wiki: https://github.com/LUMII-Syslab/viziquer/wiki/
- Local setup options: https://github.com/LUMII-Syslab/viziquer-tools

## Data Schema Diagrams

### Preparation

- Register the user at [[ViziQuer Playground]](https://viziquer.app/). 
- Create a project (`New ViziQuer Project`), for the Demo choose `DBLP Demo` as the example project (Note: a new empty project can be opened with any of the provided schemas, search for the name in the `DSS Schema` field)

### Explore (applies to the Demo project)

- Click on any of the schema diagrams to explore them live in the tool environment. You can make changes to the diagrams. There are options for the data exploration from a class/node context in the diagram (work in progress)

### Create a new schema diagram

ToDo

## DBLP Diagram Analysis

### Basic diagram with strong property target merging

The following diagram is obtained from the schema diagram configuration dashboard by keeping 'Simple top class selection' checked to consider all classes in the endpoint and checking 'Non-class nodes' to include nodes corresponding to the property sources and targets in the diagram. 

On the 'Diagram parameters' tab we keep 'Basic (5)' as the merging strength, but on the right-most column set 'Lines with property no more than' to 4 (to force the visualization of rdf:type in in-lined form) and set 'Brief property lists' to 'No' (to avoid ellipsis ... in node class list and property list presentation); there is no need to touch the 'Extra parameters' tab.

'Compute nodes' (optional) gives a pre-view of the diagram contents in the form, where the numbers of the nodes and lines can be seen, as well as the descriptions of contents of the nodes (press the button repeatedly to see the new contents after you have made the changes to the parameters). 'Create diagram' creates the visual presentation of the diagram.

<img width="70%" alt="image" src="https://github.com/user-attachments/assets/ec1dece9-10de-495b-bdad-abff19df76bb" />

Initially, the diagram is auto-layout (try this in the live project), after what its positioning can be adapted (larger changes, including the element deletion, as well as insertion and updating are possible, as well).

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/b6ffc561-cc9e-4683-85ab-55aab3ffb64f" />

### Diagram with weak property target merging 

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/27161de3-822a-41ed-b193-2b93c7ebefe8" />

### Class-only-based presentation

The following diagram shows the schema presentation. based on classes only. It can be observed that the block of citations is not visually connected with the rest of the schema. The properties cito:hasCitedEntity and cito:hasCitedEntity are recorded in the schema for the cito:Citation class, as well as there is :omid property in the Publication class, still there is no clue that the targets of these properties may overlap; so establishing the links between the publications and their citations.

The facts of targets common for owl:equivalentProperty and datacite:usesIdentifierScheme, as well as :listedOnTocPage and :indexPage are also missing from the following diagram.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a3f0297e-813a-4e33-8cdc-c28eabb3944d" />

We have used a more detailed class presentation mode (Equivalent classes), if compared to the previous diagrams, to outline, what class-based information the previous diagrams were loosing (in essence, the potentially wider scope of :publisherAddress was admitted, as well as the superclass in the subclass relation was not identified explicitly (although it had emerged clearly due to bringing forward the name of the largest class in the union).

Furthermore, rdf:type relation has been shown visually; since its targets, if any, are always owl:Class, its in-lined presentation in the previous diagrams do not lose essential information.

## Diagrams for Other Schemas

ToDo