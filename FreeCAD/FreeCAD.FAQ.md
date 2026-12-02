# FreeCAD FAQ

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

# What is the difference between an assembly project and a BIM/Architecture project in FreeCAD?

The core difference between an **Assembly project** and a **BIM/Architecture project** in FreeCAD comes down to **what you are building, how the objects interact, and the data standards used**. They target entirely different industries (Mechanical Engineering vs. Architecture, Engineering, & Construction).

---

### 1. Assembly Project (Mechanical / Product Design)

An assembly project focuses on **multi-part mechanical systems, mechanisms, and manufacturing tolerances**.

* **Primary Workbenches:** `Assembly` (built-in solver) or add-ons like `A2plus`, `Assembly3`, or `Assembly4`.
* **How it works:** You design individual parts independently (typically using `PartDesign` and `Sketcher` by drawing 2D profiles and extruding, revolving, or pocketing solid geometry). You then bring those separate part files or bodies into an assembly file and tie them together using geometric constraints (e.g., *Coincident, Concentric, Distance, Parallel*).
* **Key Focus:**
* **Kinematics:** Simulating physical movement, rotation, and mechanical joints (hinges, sliders, gears).
* **Interference & Clearance:** Checking if mechanical components collide or fit tightly together.
* **Bill of Materials (BOM):** Generating manufacturing parts lists, fastener counts, and step-by-step engineering drawings via `TechDraw`.

---

### 2. BIM / Architecture Project (AEC)

A BIM (Building Information Modeling) project focuses on **buildings, infrastructure, spatial relationships, and asset lifecycles**.

* **Primary Workbench:** `BIM` (which incorporates underlying architectural tools formerly split into the `Arch` and `Draft` workbenches).
* **How it works:** Instead of assembling loose mechanical parts, you model elements with semantic and spatial intelligence—such as `Walls`, `Slabs`, `Columns`, `Beams`, `Windows`, and `Doors`. Components are context-aware; for example, inserting a window into a wall automatically cuts an opening and binds the objects spatially.
* **Key Focus:**
* **Hierarchical Spatial Containers:** Structures are organized logically from top to down: `Site` $\$rightarrow `Building` $\$rightarrow `Floor / Building Storey` $\$rightarrow `Spaces/Rooms`.
* **Data & Standards (IFC):** Heavily reliant on Industry Foundation Classes (`.ifc`), ensuring that every object carries metadata regarding material properties, fire ratings, structural behavior, and costs.
* **Documentation & Quantities:** Extracting floor plans, automatic section cuts, elevations, and quantitative material take-offs/schedules.



---

### Quick Comparison Summary

| Feature | Assembly Project | BIM / Architecture Project |
| --- | --- | --- |
| **Target Domain** | Mechanical Engineering & Product Design | Architecture & Construction (AEC) |
| **Main Workbenches** | `Assembly`, `PartDesign`, `Sketcher` | `BIM`, `Draft` |
| **Core Components** | Gears, brackets, fasteners, machined parts | Walls, roofs, windows, stairs, structural grids |
| **Relationship Logic** | Geometric constraint solvers (axes, faces, distance bounds) | Spatial containment hierarchies and parametric object intelligence |
| **Primary Output / Export** | STEP, IGES, exploded mechanical drawings, BOMs | IFC (Industry Foundation Classes), floor plans, schedules |

---

# What is the difference between the "Part Design" and "Part" menu items in FreeCAD 1.1 ?

The primary difference between the **Part** and **Part Design** workbenches in FreeCAD 1.1 
lies in their **modeling philosophy**, **data structure**, and **intended workflow**.

---

### Core Differences

| Feature | **Part Design** Workbench | **Part** Workbench |
| --- | --- | --- |
| **Primary Workflow** | **Feature-Based Parametric Modeling** (similar to SolidWorks or Fusion 360) | **Constructive Solid Geometry (CSG)** & Surface Modeling |
| **Container Concept** | Built strictly around the **`Body` container**. All features inside a single `Body` must form a single contiguous solid. | **No required container concept**. Shapes and solids exist independently in the model tree. |
| **History & Timeline** | **Linear Timeline**: Operations act sequentially as features inside the `Body` (e.g., Pad $\rightarrow$ Pocket $\rightarrow$ Fillet). | **Dependency Tree**: Combining objects (e.g., Union, Cut) generates nested child nodes under new Boolean objects. |
| **Booleans** | **Implicit**: Operations like Pocket (cut) or Additive Primitive automatically integrate into the active Body. | **Explicit**: You create two separate solids and manually run Boolean Operations (Fuse, Cut, Intersect). |
| **Sketch Integration** | Uses 2D **Sketcher** sketches attached to planes or faces of the current body. | Uses standalone sketches, primitives (cubes, cylinders), or surfaces extruded into shapes. |
| **Assembly Flexibility** | Designed to create **single, individual mechanical components** to later assemble using Assembly workbenches. | Can combine multiple non-touching objects, boolean complex shapes, and perform surface/sheet operations directly. |

---

### Key Workflows Explained

#### 1. Part Design Workbench (The "Body" Workflow)

* **How it works:** You create a `Body` object, draw a 2D sketch using constraints, and apply a 3D operation like **Pad** (extrude) or **Revolve**. Subsequent sketches/features (Pockets, Fillets, Chamfers) incrementally modify that single piece of material.
* **Best used for:** Complex mechanical parts, 3D printing components, and models requiring sequential modification steps.

#### 2. Part Workbench (The "CSG & Surface" Workflow)

* **How it works:** You build geometry using primitive 3D shapes (cubes, cylinders, spheres) or extruded 2D wires. You then position these shapes independently and execute explicit **Boolean Operations** (Fuse, Cut, Common) to combine them into the desired geometry.
* **Best used for:** Simple geometries, combining multiple non-connected parts, surface modeling, 2D/3D offsets, and working with geometry imported from other software.

---

### Important Usage Tip

Avoid directly mixing tools from both workbenches on the same geometry without using dedicated bridging tools (such as *ShapeBinders* or *Base Features*), as mixing the linear history of Part Design with the tree structure of Part can break model references.

[Workbench Choice in FreeCAD, Part Design vs Part?](https://www.youtube.com/watch?v=ffNOA9XmaU8&utm_source=gemini)
This video provides a direct visual comparison of how workflows differ between the Part Design and Part workbenches when modeling objects in FreeCAD.

---

# What is the 3Dconnexion in FreeCAD?

[FreeCAD 1.x Kurs - Einstellungen Dr. Klipper](https://www.youtube.com/watch?v=bPfzHgd_Zkk)  

[FreeCAD and 3Dconnexion Boost your workflow](https://3dconnexion.com/uk/applications/freecad-freecad/)  

[FreeCAD + 3Dconnexion Optimiere deinen Workflow](https://3dconnexion.com/de/applications/freecad-freecad/)  

---