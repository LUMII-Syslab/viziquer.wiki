Editing of data schema fragments is available in the context of a ViziQuer project – [open ViziQuer Playground](https://viziquer.app/). To learn how to create a new project, visit [Creating a New Project](https://github.com/LUMII-Syslab/viziquer/wiki/Creating-a-New-Project). A sample project is available [here](https://github.com/LUMII-Syslab/viziquer/blob/development/doc/demo/schema_fragments/flexible-schema-fragments-sample.json), learn more about importing a project [here](https://github.com/LUMII-Syslab/viziquer/wiki/Import-and-Export).

## Creating the Initial Fragment

An initial fragment can be created within the Data Schema creation flow, learn more about creating and fine-tuning a data schema [here](https://github.com/LUMII-Syslab/viziquer/wiki/Visual-Data-Schema-Diagrams). 

To create the fragment, open the Data Schema dialog by pressing the button "Data Schema", which can be found in the "Diagrams" tab. 

<img width="353" alt="image" src="https://github.com/user-attachments/assets/750d1ab7-a389-435a-9dc7-c64cfe93a27f" />

In the dialog, choose one or more focus classes, whose surrounding context you are interested in. In this example, we will use the _DBpedia_Small_ DSS data schema, and for our focus class we wil use _:Athlete_. To be able to freely move classes between the boxes, make sure the "Manual classes and properties selection" box is checked. As well as choosing the classes for the diagram, you can choose which properties to include. We will exclude properties that mainly describe the Wikipedia page structure. In order to extract a fragment, click the "Fragment computation options" button, which also reveals configuration options. We will increase the maximum size to 12 classes. 

<img width="997" alt="image" src="https://github.com/user-attachments/assets/ae6e3b74-0087-47ad-8ce1-ac7f26b6c0ec" />

To create the fragment, click the "Get fragment" button – this will populate the "Selected classes" column with relevant classes. You can remove or add classes now or in later steps. To create the diagram, click the "Create Schema Diagram" button.

<img width="412" alt="image" src="https://github.com/user-attachments/assets/214434e2-dad9-48aa-bacf-0e58fcf2c978" />

After diagram creation, you can rearrange boxes and lines in any way. We will delete some classes that are more general to create a more focused fragment. 

<img width="1224" alt="image" src="https://github.com/user-attachments/assets/9b4c13fd-2b9d-44fa-b206-602131f06094" />

## Expanding the Fragment

Now, to dynamically expand the fragment, you can right-click on any node, which opens the context menu. Click on "Explore", this will open the "Add Link" dialog. We will explore more connections that are related to the _:Athlete_ class.

<img width="331" alt="image" src="https://github.com/user-attachments/assets/7f15df63-2194-4f83-a8c9-2ed43b1f96fb" />

### Adding Classes

The "Add Link" dialog offers to browse possible connections. You can scroll down, add more or search through them. Some classes are automatically offered upon opening the dialog, but you may press the ".." button next to the class to choose a different one or add more.

<img width="450" alt="image" src="https://github.com/user-attachments/assets/0597d425-a281-4934-8a0d-7945d2d0bccf" />

By searching for "league" we get these connections. Let us choose to explore, what classes can be found via the _:league_ connection. 

<img width="512" alt="image" src="https://github.com/user-attachments/assets/912d40cf-f0c3-4311-a68d-986db0660132" />

Similarly to the "Add Link" dialog, you can choose one or more classes here and search through them.

<img width="542" alt="image" src="https://github.com/user-attachments/assets/cfec2224-51be-4ab5-82be-990848ae5f3e" />

### Managing Properties

Under the "Properties" tab, you can filter out any properties that you do not wish to include with the new classes. By default, all properties are added when adding a new class, even if some were not added initially. We can search for the same Wikipedia properties that we did not add earlier, by moving them to the "Rest properties" column, they will not be added to the diagram.

<img width="450" alt="image" src="https://github.com/user-attachments/assets/2eb24813-b706-448e-8ee7-79fd76977554" />

Clear the search bar to see all properties.

<img width="512" alt="image" src="https://github.com/user-attachments/assets/87f26550-44f8-4d6c-a491-d08b8959e6a0" />

## Final Diagram

Check the connections you wish to include in the diagram with the corresponding classes and click "Ok". This will add the classes to the diagram. This may take a second, especially if adding multiple classes at once. The diagram nodes can be moved around to improve legibility. This is the final diagram, which is more focused on the user's scope of interest:

<img width="1132" alt="image" src="https://github.com/user-attachments/assets/c0759e54-e6dd-4487-a1d9-f25152030f3d" />