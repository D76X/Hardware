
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
