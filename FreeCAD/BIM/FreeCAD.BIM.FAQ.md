# What is a IFC Schema?

An `IFC Schema (Industry Foundation Classes schema)` is an open, vendor-neutral data model 
and standardized language used in Building Information Modeling (BIM) to describe, store, 
and exchange building and infrastructure data across different software applications. 

[1] (https://www.youtube.com/watch?v=bwM8p98m2Bk), 
[2] (https://revizto.com/resources/blog/what-is-ifc-format), 
[3] (https://www.bimcollab.com/en/resources/blog/what-is-ifc/)

Managed by `buildingSMART` and published as an international standard (`ISO 16739-1`, 
currently at version `IFC 4.3`), it acts as a universal translator so that architectural, 
engineering, and construction tools can share information without data loss or proprietary lock-in. 

[1] (https://en.wikipedia.org/wiki/Industry_Foundation_Classes), 
[2] (https://www.youtube.com/watch?v=rXLOQ-mqebg), 
[3] (https://revizto.com/resources/blog/what-is-ifc-format)

## Core Structure of the IFC Schema

The IFC schema is built on an object-oriented data model defined using the `EXPRESS data specification language` `(ISO 10303-11)`. It organizes everything in the built environment through several key 
architectural components: 

[1] (https://www.linkedin.com/pulse/ifc-schema-explained-sidath-jayasingha-cstrf)

- Four-Layered Modular Architecture: 
	The schema flows downward in a strict one-way dependency ladder:
	
	1. Resource Layer: Basic data types, units, geometry, and materials.
	
	2. Core Layer: Fundamental concepts, relationships, and root classes (IfcRoot).
	
	3. Interoperability Layer: Generic product extensions shared across building disciplines (e.g., IfcWall, IfcDoor, IfcWindow).
	
	4. Domain Layer: Specialized extensions for specific engineering sectors (such as architecture, structural, HVAC, electrical, and civil/infrastructure like roads and railways). 
	
	[1] (https://www.youtube.com/watch?v=q_7i4l7KSeI), 
	[2] (https://www.linkedin.com/pulse/ifc-schema-explained-sidath-jayasingha-cstrf), 
	[3] (https://www.domosoft.ch/blog/the-ifc-schema-structure-and-entities-part-2/), 
	[4] (https://www.bimcollab.com/en/resources/blog/what-is-ifc/), [5] (https://revizto.com/resources/blog/what-is-ifc-format)

- Inheritance & Classes: 
Entities inherit properties from parent classes. For example, `IfcRoot` is the base abstract class that gives almost every identifiable object a globally unique identifier (GlobalId / GUID), name, and description. 

[1] (https://www.domosoft.ch/blog/the-ifc-schema-structure-and-entities-part-2/), 
[2] (https://www.linkedin.com/pulse/ifc-schema-explained-sidath-jayasingha-cstrf), 
[3] (https://www.youtube.com/watch?v=q_7i4l7KSeI)

- Spatial Breakdown Structure: 
Projects are organized hierarchically: `IfcProject → IfcSite → IfcBuilding → IfcBuildingStorey → IfcSpace`.
Every physical component is mapped into this spatial backbone. 

[1] (https://docs.speckle.systems/developers/data-schema/connectors/ifc-schema), 
[2] (https://quadrihelp.trimble.com/Quadri-for-Windows/IFC/Understanding-IFC), 
[3] (https://www.domosoft.ch/blog/the-ifc-schema-structure-and-entities-part-2/)

- Property Sets (Psets) and Relationships: 
Custom or standardized metadata—such as fire ratings, load-bearing status, or manufacturer details—
are attached via Property Sets (Pset_) and linked via explicit relationship classes (inheriting from
IfcRelationship). 

[1] (https://www.bimcollab.com/en/resources/blog/what-is-ifc/), 
[2] (https://www.linkedin.com/pulse/ifc-schema-explained-sidath-jayasingha-cstrf), 
[3] (https://docs.speckle.systems/developers/data-schema/connectors/ifc-schema)

## Common File Encodings

An IFC schema can be serialized into several physical file formats for storage or transfer:

- `.ifc (IFC-SPF)`: An ASCII text-based Step Physical Format file commonly used for detailed BIM exchanges.
- `.ifcXML`: An XML-encoded representation suited for web and database integrations.
- `.ifcZIP`: A compressed archive format used to reduce the size of large building models. 

[1] (https://www.youtube.com/watch?v=bwM8p98m2Bk), 
[2] (https://www.bimcollab.com/en/resources/blog/what-is-ifc/)

---

# How do I place a window on a wall in BIM FreeCAD 1.1.4?

To place a window on a wall in the FreeCAD BIM workbench (version 1.1.4), 
select the target wall, activate the Window tool, configure its preset 
dimensions and sill height, and click on the wall to insert it and cut the opening. 

[1] (https://wiki.freecad.org/Manual:BIM_modeling), 
[2] (https://wiki.freecad.org/Tutorial_custom_placing_of_windows_and_doors), 
[3] (https://wiki.freecad.org/Tutorial_for_open_windows)

## Steps to Place a Window

1. Select the wall (optional): 
Click the wall where you want the window, or activate the Window tool directly 
and hover over the target wall. 

[1] (https://www.youtube.com/watch?v=XFr-zCIfAGM), 
[2] (https://wiki.freecad.org/Manual:BIM_modeling)

2. Open the Window tool: 
Click the Window tool in the BIM workbench. 

[1] (https://wiki.freecad.org/Manual:BIM_modeling), 
[2] (https://wiki.freecad.org/Tutorial_custom_placing_of_windows_and_doors)

3. Set preset and sill height: 
In the task panel, pick a window preset (such as a standard or multi-pane window), 
set your dimensions, and enter the Sill height (distance from the floor/base to 
the bottom of the window—typically 0.5 m to 1.5 m for windows). 

> Note: 
Sill height is set during initial creation from a preset. 

[1] (https://wiki.freecad.org/Manual:BIM_modeling), 
[2] (https://wiki.freecad.org/Tutorial_custom_placing_of_windows_and_doors), 
[3] (https://wiki.freecad.org/Tutorial_for_open_windows)  

4. Snap and click to place: 
Turn on Draft snapping (such as Midpoint or Endpoint) to align along the wall's bottom edge or face, 
then click to place the window and automatically generate the wall opening. [1] (https://wiki.freecad.org/Tutorial_custom_placing_of_windows_and_doors), [2] (https://wiki.freecad.org/Tutorial_for_open_windows)

Fine-Tuning Position and Depth

• Adjusting placement: Select the window (or expand it in the Tree View to edit its underlying sketch/placement) and use the Move tool or edit its Placement / Position properties in the Data tab. [1] (https://www.youtube.com/watch?v=kS8eftDsvbU), [2] (https://www.youtube.com/watch?v=Yn_cVl1wlUc), [3] (https://wiki.freecad.org/Manual:BIM_modeling), [4] (https://wiki.freecad.org/Tutorial_custom_placing_of_windows_and_doors)
• Setting wall recess (depth): Select the window and adjust its Offset value in the Data tab to shift it inward or outward relative to the wall face. [1] (https://www.youtube.com/watch?v=Yn_cVl1wlUc)
For detailed walkthroughs, see the FreeCAD BIM Modeling Manual or the FreeCAD Custom Window & Door Placement Tutorial. [1] (https://wiki.freecad.org/Manual:BIM_modeling), [2] (https://wiki.freecad.org/Tutorial_custom_placing_of_windows_and_doors)
Here is a video showing a placement method for windows and doors in FreeCAD 1.1 and later:

---

# Can I change the size of the Grid in FreeCAD BIM?

Yes, you can change the size of the grid in FreeCAD BIM, though 
the method depends on whether you mean the Draft/BIM grid or an 
Arch/BIM Axis Grid. 

[1] (https://forum.freecad.org/viewtopic.php?t=8446), 
[2] (https://forum.freecad.org/viewtopic.php?t=40996), 
[3] (https://www.youtube.com/watch?v=T_EvMReliNw&vl=en)

1. Changing the Draft / BIM Workspace Grid

To change the spacing and size of the background grid used in the Draft and BIM workbenches: 

[1] (https://wiki.freecad.org/Manual:BIM_modeling/en), 
[2] (https://forum.freecad.org/viewtopic.php?t=8446)

1. Open FreeCAD and go to the top menu: `Edit > Preferences`. 
[1] (https://forum.freecad.org/viewtopic.php?t=8446)

2. Click on Draft in the left-hand panel, then select the Grid and snapping tab. 
[1] (https://forum.freecad.org/viewtopic.php?t=8446)

3. Under the Grid section, modify:
	• Grid spacing: The distance between grid lines (e.g., 1000mm for a 1-meter grid).
	• Grid size: The total number of grid lines.
	• Main lines every: How often a major grid line appears. 
    [1] (https://forum.freecad.org/viewtopic.php?t=8446), 
    [2] (https://wiki.freecad.org/Manual:BIM_modeling/en)

4. Click OK. [1] (https://forum.freecad.org/viewtopic.php?t=8446)

5. Toggle the grid off and on using the Toggle grid button on your toolbar to refresh the view. 
[1] (https://forum.freecad.org/viewtopic.php?t=8446), 
[2] (https://wiki.freecad.org/Manual:BIM_modeling/en)

(Note: In some versions, the "BIM Setup" dialog box also has a grid field, 
though users have noted it may not always sync properly with the Draft 
preferences—so changing it directly under `Edit > Preferences > Draft > Grid and snapping` 
is the most reliable path). 
[1] (https://forum.freecad.org/viewtopic.php?style=3&t=87680)

2. Changing an Architectural Axis Grid (Arch Grid)

If you are working with an actual architectural column/axis grid object in your BIM model: 
[1] (https://www.youtube.com/watch?v=T_EvMReliNw&vl=en), 
[2] (https://wiki.freecad.org/Arch_Grid)

- By properties: 
Select the Grid object in the tree view and edit its Width, Height, Rows, 
or Columns properties directly in the Data tab.

- By task panel: 
Double-click the architectural grid object in the model tree to open the editing task panel, 
where you can adjust line distances, spacing, and add or remove axes. 
[1] (https://wiki.freecad.org/Arch_Grid), 
[2] (https://www.youtube.com/watch?v=T_EvMReliNw&vl=en)
