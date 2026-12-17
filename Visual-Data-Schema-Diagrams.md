A visual presentation of the current data schema, specified in the project, is available by following the 'Data Schema' button on the project's Diagrams view.

### Note

Schema diagram creation, including property-to-property link presentation, is presented in [Demonstration-Data-Schema-Diagrams](https://github.com/LUMII-Syslab/viziquer/wiki/Demonstration:-Data-Schema-Diagrams), as well

# Schema Diagram Setup

The schema diagram setup form contains two tabs: Classes and properties, and Class merging parameters.

![ClassesAndProperties](https://github.com/user-attachments/assets/cbde725c-78b2-4cf8-b6c5-76fc3b0fc5fb)

The Classes and properties tab allows filtering the class list to keep certain number of the largest or most important classes. There are options for sorting the classes by their weight (combining the instance and their incoming triple count), the instance count, the incoming triple count and the namespaces.

The slider for properties allow restricting inclusion in the diagram only to properties that have triples above a certain threshold.

The check-box for manual classes and properties selection overrides the automatic settings and allows manual moving of classes and properties between the selected and rest lists (this way also the initial limit of 300 classes can be overriden).

Please consider also the Class merging parameters tab before creating a schema diagram.

![ClassMergingParameters](https://github.com/user-attachments/assets/bf5e9ab2-eb89-4402-ba34-17d157317a8c)

The Class merging parameters tab retains the automated sliders for class and property selection (not effective, if manual class and/or property lists have been created in the Classes and properties tab).

Furthermore the dropdown boxes for class node merging strength and size factor are provided. For small schemas 'Without merging' option can be considered, however, 'Merge equivalent classes' would bring together classes with equal attribute, as well as incoming and outgoing link lists, so making the diagram smaller (and not losing any information). The options for 'Weak merging', 'Basic merging' and 'Strong merging' describe the level of attribute and link property differences that would still permit grouping of two classes into a single node.

The size factor is effective only if some non-equivalent class merging is considered, it introduces the option to bring smaller classes together faster that the larger ones.

For maximum compression of a data schema choose strong merging and size factor 0; relax the constraints to obtain finer grained schema variants.

Make abstract superclasses is a separate check-box that allows introducing new nodes that correspond to the unions of the classes, while leaving the original class nodes in the diagram, and ascribing the common properties (attributes and links) to the superclass. Although the abstract superclasses increase the node count in the diagram, they can simplify the link structure, so possibly gaining a simplification of the overall schema diagram, as well.

Additionally, the restrictions on property links show in the visual form can be set up, as well (the links not shown visually are shown in an inlined form at both link ends). By the default, the links for properties appearing in more than 7 places in the diagram, are inlined.

After choosing the schema merging parameters the 'Show merged classes' button allows examining the structure of the diagram to be created, before actually creating the diagram.

Visualizing of a diagram that contains more than 100 nodes may considerably slow down the browser, so either a stronger merging option, or an explicitly selected list of classes would be advised for the diagram creation.

The diagram creation is done by 'Create Schema diagram' button, after what you need to look for the generated diagram seed in your project's diagram list and open it manually.

# Visual Diagram Preparation

The placement of elements in the schema diagram after its initial positioning needs to be manually tuned (moving the elements around using click-and-drag mouse action). Resizing of elements is possible, as well. Most of the diagram contents can be freely edited.

Suggestions:
- It is recommended to try to minimize the line crossings in the diagram by re-routing certain lines along another trajectory (this can considerably improve the appearance)
- It is possible to manually adjust the line endings to be attached also to top and bottom edges of the nodes; it might be worthwhile to use this for a limited number of edges entering each node (the automated placement uses only left and right sides not to grow the node boxes along the horizontal dimension).
- If certain label on the diagram is too long (this can especially apply to line labels), it can be manually split into several lines using Shift-Enter in the label text in the diagram property pane.

Side note: if you can access the data schema database (e.g., using a local installation of ViziQuer and DSS, either standalone, or as a part of ViziQuer Tools), you can provide your versions of the namespace prefix forms, as well as the display names of the classes and properties by directly editing the respective database tables (ns, classes, properties).

The diagrams with up to 50 nodes can be generally expected to allow for reasonable positioning (sometimes these are 70 nodes, sometimes the positioning of a diagram with 40 or even 30 nodes would not be easy; this depends on the edge structure in the diagram).

If you find that the positioning of a diagram is going to be too hard, consider creating a smaller one (there can be multiple diagrams of the same data schema).

Export of the diagram as a picture is currently to be done by taking a screenshot (resize the diagram to 100%, then refresh the window, then take the screenshot for the best legibility).

Some diagram screenshot examples are at https://github.com/LUMII-Syslab/viziquer-tools-lod24/tree/main/diagrams.