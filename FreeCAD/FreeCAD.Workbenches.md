# Workbenches - Arbeitsbereichen

[Welchen Arbeitsbereich soll ich auswählen?](https://wiki.freecad.org/Which_workbench_should_I_choose/de)  
[Which Workbench should I choose?](https://wiki.freecad.org/Which_workbench_should_I_choose), 

---

# What is the difference between the Draft Workbench and the Sketcher Workbench in FreeCAD 1.1.4?

## Draft Workbench

In FreeCAD 1.1.4, the Draft Workbench is built for: 

- traditional 2D drafting, 
- annotations, and 
- 3D manipulation

like arrays, offsets, and working-plane geometry. 

## The Sketcher Workbench 

The Sketcher Workbench is a constraint-driven 2D profile editor meant for parametric mechanical parts
—`most often paired with PartDesign`. 

[1] (https://forum.freecad.org/t/sketcher-workbench-versus-draft-workbench/85671), 
[2] (https://forum.freecad.org/t/draft-vs-sketcher-workbenches/5361), 
[3] (https://forum.freecad.org/viewtopic.php?t=95106), 
[4] (https://forum.freecad.org/viewtopic.php?t=2777), 
[5] (https://wiki.freecad.org/Which_workbench_should_I_choose), 
[6] (https://wiki.freecad.org/Manual:All_workbenches_at_a_glance), 
[7] (https://wiki.freecad.org/Basic_Sketcher_Tutorial)

## Side-by-Side Comparison


| Feature | Draft Workbench | Sketcher Workbench |
| :--- | :--- | :--- |
| **Core workflow** | Direct drafting & 3D object manipulation (move, rotate, scale, offset, arrays, DXF/DWG & layers) | Parametric 2D sketching with geometric & dimensional constraints |
| **Dimensionality** | 2D on a working plane *and* 3D paths/wires (e.g., wires/B-splines with varying Z values) | Strictly planar (2D curves inside a sketch plane) |
| **Precision method** | Snapping (grid, endpoints, midpoints, perpendicular) and working planes | Constraint solver (coincident, tangent, parallel, distance/angle constraints) |
| **Best fit** | Floor plans, BIM/architectural prep, 2D/SVG cleanup, 3D sweep paths, general transforms | Extruded/padded profiles, pockets, machined brackets, tight parametric tolerances |
| **Scaling on huge drawings** | Generally handles large, dense 2D layouts without constraint-solver overhead | Can bog down or get unwieldy if you pack huge, complex layouts into one sketch |

## When to Use Which (and How They Mix)

Pick Sketcher when you're building a part where changing one dimension should automatically 
keep tangents, symmetry, and clearances intact—then Pad/Pocket or Extrude it. 
For details on that workflow, see the Basic Sketcher Tutorial on the FreeCAD Wiki. 

[1] (https://forum.freecad.org/viewtopic.php?t=95106), 
[2] (https://forum.freecad.org/t/sketcher-workbench-versus-draft-workbench/85671), 
[3] (https://wiki.freecad.org/Basic_Sketcher_Tutorial), [4] (https://forum.freecad.org/viewtopic.php?style=1&t=95106&start=10)

Pick Draft when you think in CAD drafting layers, need to prep imported 2D/SVG/DXF geometry, 
want quick 3D transforms/arrays across existing objects, or need a non-planar guide path. 

Check the FreeCAD Workbenches Overview and `Which Workbench Should I Choose Guide` 
to see how Draft fits alongside BIM and TechDraw. 

[1] (https://wiki.freecad.org/Workbenches), 
[2] (https://forum.freecad.org/t/draft-vs-sketcher-workbenches/5361), 
[3] (https://forum.freecad.org/viewtopic.php?t=2777), 
[4] (https://www.youtube.com/watch?v=6lEbIDc46Vg), 
[5] (https://wiki.freecad.org/Which_workbench_should_I_choose), 
[6] (https://wiki.freecad.org/Manual:All_workbenches_at_a_glance)

- Bridge them when needed: 

You can convert compatible Draft geometry into a Sketch (or vice versa).

For example, tracing a messy import with Draft utilities and turning a clean profile 
into a constrained Sketch before solid modeling. If you're weighing edge cases from 
real projects, the `Draft vs. Sketcher Workbenches Forum Thread` and 
`Sketcher vs. Draft Comparison Thread` cover common caveats. 

[1] (https://forum.freecad.org/t/draft-vs-sketcher-workbenches/5361), 
[2] (https://forum.freecad.org/t/sketcher-workbench-versus-draft-workbench/85671), 
[3] (https://forum.freecad.org/viewtopic.php?t=95106), 
[4] (https://www.youtube.com/watch?v=6lEbIDc46Vg), 
[5] (https://wiki.freecad.org/Basic_Sketcher_Tutorial)

---