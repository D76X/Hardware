# FreeCAD FAQ

---

# What does the "Set focus on Length instead of X coordinate" setting do in FReeCAD 1.1.4?

In FreeCAD's `Draft workbench`, `Set focus on Length instead of X coordinate` puts #
the initial cursor/input focus in the Length box instead of the X coordinate box when 
placing points, so you can point your cursor in a direction and type a distance right away. 

[1] (https://wiki.freecad.org/Draft_Preferences), 
[2] (https://www.youtube.com/watch?v=BwgQK1-i59c)

## Where it lives & how it works

- Location: 
`Edit → Preferences → Draft (once the Draft workbench has been loaded in the session)` — see the FreeCAD Draft Preferences Documentation for the full list of options and in-command shortcuts.

- Default vs. enabled: 
By default, coordinate entry leans toward Cartesian coordinates (starting at X), whereas 
enabling this favors polar-style "aim and type a distance" workflows.

- Switching on the fly: 
Even with it set one way, you can use the Draft Length in-command shortcut to toggle 
focus between the X coordinate box and the Length box.

- Gotchas: 
Depending on the command (for example, some modify/move panels or axis-constrained snapping), 
focus behavior can still vary slightly. 

[1] (https://wiki.freecad.org/Draft_Preferences), 
[2] (https://www.youtube.com/watch?v=BwgQK1-i59c), 
[3] (https://forum.freecad.org/viewtopic.php?style=5&t=36136), 
[4] (https://forum.freecad.org/viewtopic.php?t=60662)

---

# I have drawn a polyline in the Sketcher in FreeCAD 1.1.4 but the lines are not black, instead they are transparent, not visible. Why? How do I set the sketches to be drawn with black lines?

> My answer:

None of the suggestions made by Gemini Flash answer below worked in my case.

I played around with FreeCAD and found the following worked for me in this case. 
The default color of any `Unconstrained Geometry` in the Sketcher is `white`.

1. `Edit -> Preferences -> Sketcher` 
2. `Geometry -> Unconstrained Geometry: set color to black` 

## Examplanation:

The default background color was set to `Linear Gradient`.

- `Edit -> Preferences -> Display -> Background Color` 

The deafult Linear Gradient theme is a grayish-bluish shade.
However, I like the background color to be white, therefore I set the background color
to the value `Simple color` that uses `white` as its default.

This causes the default `white` color of any `Unconstrained Geometry` in the Sketcher 
ro blend in the newly selected `white` `Simple color` background.

---

> Gemini Flash answer:

Your sketch lines are 

- likely blending into the background because the default theme color matches your 3D view background, or 
- the parent Body or Sketch is hidden in the model tree. 

[1] (https://forum.freecad.org/t/sketch-lines-are-gone/32390)

You can fix the visibility and change your sketch lines to black using the steps below.

## How to Set Sketch Lines to Black

To make your lines black both while editing and when viewing closed sketches, update your preferences:

1. Open Preferences. Go to Edit → Preferences in the top menu bar (or FreeCAD → Settings on macOS).
2. Navigate to Sketcher Colors. Select Sketcher in the left sidebar, then open the Colors (or Display) tab.
3. Change Edit-Mode Geometry to Black. Under the geometry color settings, change the unconstrained Geometry color from white/light gray to black. (Optional: If you want fully constrained lines to remain black instead of turning green, change Fully constrained sketch to black as well.)
4. Change Closed-Sketch Edges to Black. Scroll down to the Colors Outside Sketcher section and set Edge (and Vertex, if desired) to black.
5. Apply and Restart. Click Apply and OK. Close and reopen your active sketch—or restart FreeCAD—for the new colors to take effect. 

[1] (https://wiki.freecad.org/Sketcher_Preferences), 
[2] (https://forum.freecad.org/t/sketch-lines-are-gone/32390), 
[3] (https://forum.freecad.org/t/sketch-line-colour-help/35335), 
[4] (https://www.youtube.com/watch?v=_iu6JkS19YE), 
[5] (https://www.xsim.info/articles/FreeCAD/en-US/HowTo/Set-background-color.html)

> Note: 

If you have existing sketches that still show up in the old color, 
select the sketch in the Model tree, go to the View tab in the Property editor below it, 
set Auto Color to false, and change Line Color to black. 

[1] (https://forum.freecad.org/viewtopic.php?style=3&t=99733), 
[2] (https://wiki.freecad.org/Sketcher_Preferences), 
[3] (https://forum.freecad.org/t/sketch-line-colour-help/35335)

## Other Reasons Lines Look "Transparent" or Invisible

If changing the color to black doesn't make the lines appear, check these three common causes in FreeCAD:

- Hidden Parent Body: 

If you are working in the Part Design workbench and the Body containing your sketch is toggled off, 
everything inside it becomes invisible even while you are drawing. Select the Body in the Model tree 
and press the Spacebar to make it visible. 

[1] (https://forum.freecad.org/viewtopic.php?t=36562), 
[2] (https://forum.freecad.org/t/sketch-lines-are-gone/32390)

- Obstructed by 3D Geometry: 

If your sketch is attached to the face of an existing 3D solid, the solid face can 
sometimes mask your lines when looking straight on. Click the View Section icon in 
the Sketcher toolbar to slice away geometry in front of the sketch plane, or slightly 
rotate the 3D view to check if the lines are behind the face. 

[1] (https://github.com/FreeCAD/FreeCAD/issues/29078), 
[2] (https://forum.freecad.org/viewtopic.php?t=32135)

- OpenGL / Graphics Driver Glitch: 

On some systems, dashed or thin lines fail to render properly due to hardware acceleration. 
If lines still vanish, try increasing the line width in `Edit → Preferences → Sketcher` or 
enabling Use software OpenGL under `Edit → Preferences → Display → 3D View`. 

[1] (https://forum.freecad.org/viewtopic.php?style=10&t=95213), 
[2] (https://wiki.freecad.org/Sketcher_Preferences), 
[3] (https://forum.freecad.org/t/construction-lines-disappear-in-sketcher-interface/96217)

---

# How do I disable the bluish background when I am in sketch mode in FreeCAD 1.1.4?

To disable or change the bluish background in FreeCAD 1.1.4, adjust the global 3D viewport background or 
disable the automatic grid/plane tinting inside the Sketcher preferences.

## Option 1: Change the 3D Viewport Background (Most Common)

FreeCAD uses a default blue-to-grey gradient across the 3D viewport, 
including while editing a sketch. To replace it with a solid color or custom gradient: 

[1] (https://forum.freecad.org/t/how-to-erase-de-back-color/535), 
[2] (https://www.xsim.info/articles/FreeCAD/en-US/HowTo/Set-background-color.html)

1. Open Edit → Preferences (or press Ctrl + ,).
2. Select Display in the left sidebar, then open the Colors tab.
3. Under Background color, switch from Linear gradient to Simple color (or customize the top/bottom gradient swatches).
4. Click the color box next to it to pick your preferred solid shade (such as dark grey, black, or white).
5. Click Apply and OK. 

[1] (https://wiki.freecad.org/Preferences_Editor), 
[2] (https://forum.freecad.org/t/how-to-erase-de-back-color/535), 
[3] (https://www.xsim.info/articles/FreeCAD/en-US/HowTo/Set-background-color.html), 
[4] (https://www.youtube.com/watch?v=qL2so3Sceb8)

## Option 2: Disable the Sketcher Grid or Working Plane Visuals

If you are referring to the bluish grid lines or plane overlay that appears specifically when entering sketch edit mode:

1. Switch to the Sketcher or Part Design workbench first (Sketcher settings only appear in Preferences after the workbench has been loaded in your current session).
2. Open Edit → Preferences → Sketcher.
3. Go to the Grid tab and uncheck Show grid if you want the grid lines hidden by default.
4. Go to the Appearance tab to customize or tone down specific Sketcher element colors if they clash with your new background. 

[1] (https://wiki.freecad.org/Sketcher_Preferences), 
[2] (https://wiki.freecad.org/Sketcher_Preferences/en)

- Tip on contrast: 

If you switch to a white or very light background, remember to update your default Sketcher line colors 
under `Preferences → Sketcher → Appearance`, because default unconstrained geometry is white and will 
blend into a light background. 

[1] (https://forum.freecad.org/t/sketches-colors-conflict-with-background/71311), 
[2] (https://wiki.freecad.org/Sketcher_Preferences)

---

# In FreeCAD 1.1.4 I am in the sketcher workbench but I cannot see the grid

In FreeCAD 1.1, the grid toggle moved out of the old toolbar button and into the Sketch Edit section 
of the Sketcher task panel—and turning it on in Preferences only affects new sketches, not ones you 
already opened. 

[1] (https://forum.freecad.org/t/solved-sketcher-workbench-snap-to-grid-not-working-version-1-1-1/95131), 
[2] (https://forum.freecad.org/viewtopic.php?t=104372), 
[3] (https://wiki.freecad.org/Sketcher_Grid), 
[4] (https://www.youtube.com/watch?v=6onhQYGA0nk)

## Turn it on for the sketch you're in

Look at the Sketcher Dialog panel (Tasks tab) 

- while editing your sketch, 

open the Sketch Edit menu/section, and enable the grid checkbox there 
(see the FreeCAD Sketcher Dialog documentation for the exact layout).

- If you're not actively in edit mode: 
select the sketch in the Model tree and `set Show Grid to true in the Property View`. 

[1] (https://forum.freecad.org/viewtopic.php?t=104372), 
[2] (https://forum.freecad.org/t/solved-sketcher-workbench-snap-to-grid-not-working-version-1-1-1/95131), 
[3] (https://forum.freecad.org/viewtopic.php?t=5889), 
[4] (https://wiki.freecad.org/Sketcher_Grid)

## Make it stick for future sketches

Go to `Edit → Preferences → Sketcher`, open the grid settings, turn on the grid option 
(and check auto spacing if zooming makes the grid disappear or look tiny), then click Apply and OK.

Create a new sketch to verify—existing sketches won't retroactively pick up the preference. 

[1] (https://forum.freecad.org/viewtopic.php?t=104372), 
[2] (https://www.youtube.com/watch?v=6onhQYGA0nk), 
[3] (https://www.youtube.com/watch?v=BmkFOQh2jY8)

## Still blank?

- Stale config from an older version: 
If you upgraded from 1.0 or earlier and grid/snap controls still act odd, 
conflicting preferences can get in the way; a clean profile/reinstall has 
cleared it up for some users in FreeCAD Forum thread 95131.

- Draft grid mix-up: 
If you're thinking of the G, R working-plane grid, that belongs to the Draft/Arch 
side rather than Sketcher's own grid. 

[1] (https://forum.freecad.org/viewtopic.php?t=5889), 
[2] (https://forum.freecad.org/t/solved-sketcher-workbench-snap-to-grid-not-working-version-1-1-1/95131), 
[3] (https://forum.freecad.org/t/solved-drawing-grid-doesnt-appear/62820), 
[4] (https://github.com/FreeCAD/FreeCAD/issues/29927), [5] (https://wiki.freecad.org/Sketcher_Grid)

---

# How do I change the theme in FreeCAD 1.1.4?

In FreeCAD 1.1.4, you can switch between built-in themes (Light, Dark, and Classic) or install community Preference Packs through the Addon Manager.

### 1. Apply a Built-in Theme

1. **Open Preferences:**
In the top menu bar, select **Edit** → **Preferences** (on macOS, select **FreeCAD** → **Preferences**).
*Verification:* The Preferences dialog window opens with a list of categories on the left sidebar.


2. **Navigate to the Theme Dropdown:**
Click **General** in the left sidebar, then ensure you are on the **General** tab at the top of the panel.
*Verification:* You see the **Application** section containing the **Theme** dropdown menu.


3. **Select and Apply Your Theme:**
Open the **Theme** dropdown, choose your preferred option (**FreeCAD Light**, **FreeCAD Dark**, or **Classic**), and click **Apply** followed by **OK**.
*Verification:* The interface colors, panels, and viewport background update to match your selected theme (restart FreeCAD if any toolbar icons or overlay panels still show the previous styling).


---

### 2. Install Additional Themes (Preference Packs)

If you want more options—such as **Behave-dark**, **Dark-contrast**, or **OpenDark**—install them as Preference Packs:

1. Go to **Tools** → **Addon Manager** in the top menu.
2. Filter by **Preference Packs** (or search for a theme name in the search bar).
3. Select a theme pack, click **Install**, and close the Addon Manager.
4. Return to **Edit** → **Preferences** → **General** → **General**, where your newly installed theme will appear in the **Theme** dropdown (or under the **Preference Packs** list on the same page).

### 3. Fine-Tune Individual UI Colors

If a theme updates the toolbars but leaves your 3D viewport background or highlight colors unchanged:

* **Viewport Background & Selection:** Go to **Edit** → **Preferences** → **Display** → **Colors** to adjust the 3D view background gradient and preselection/selection highlight colors.
* **Advanced Stylesheets:** Go to **Edit** → **Preferences** → **Display** → **UI** to independently override the main **Style sheet** and **Overlay style sheet**.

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