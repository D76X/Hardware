# KiCAD FAQ


## KiCad 10 auotmatic conversion of assigned footprints to the newly required LIB_ID format

In KiCad 10 I get the following message, and I am not sure what to do: 

"Some of the assigned footprints are legacy entries with no library names. Would you like KiCad to attempt to convert them to the new required LIB_ID format? (If you answer no, then these assignments will be cleared and you will need to re-assign them manually.)"

If I choose yes, I then get the following message:

"The following errors occurred attempting to convert the footprint assignments: 
Component 'LS1' footprint 'MLT-8530_JHE' not found in any library.
You will need to reassign them manually if you want them to be updated correctly 
the next time you import the netlist in Pcbnew."

## ANSWER by Gemini Flash

Click Yes to let KiCad migrate everything it can, then manually re-assign 
the footprint for LS1 — and back up your project folder first so you don't lose 
the old `MLT-8530_JHE` name before you look it up.

## What's actually happening

Older KiCad projects (and some imported schematics) stored footprints as plain names 
without a library prefix (`MLT-8530_JHE` instead of `SomeLib:MLT-8530_JHE`). 

KiCad expects `LIBRARY:FOOTPRINT (LIB_ID)` format. 

When you say `Yes`, KiCad searches your configured libraries to attach the right prefix; 
for `LS1`, it couldn't find `MLT-8530_JHE` in any active library, so it left that one unresolved. 

[1] (https://forum.kicad.info/t/footprint-connections-are-lost/31633)

## Step-by-step fix

1. Back up the project first: 
Copy the project folder somewhere safe (or open the `.kicad_sch` in a text editor / search your files for `MLT-8530_JHE`) 
so you keep the exact part string for reference.

2. Check if the library is just missing from your tables:
	
    - If you have a local/project `.pretty` footprint folder or third-party library for that buzzer/speaker, 
    add it in `Preferences → Manage Footprint Libraries (Global or Project-Specific)`.

	- If you already have the footprint on the PCB (`.kicad_pcb`), open it in the PCB Editor and 
    check what library/name `LS1` is actually using. 
    
    [1] (https://forum.kicad.info/t/footprint-connections-are-lost/31633), 
    [2] (https://www.youtube.com/watch?v=iC3a5C4R820)

3. Re-assign LS1's footprint:
	
    - In the Schematic Editor, double-click `LS1`, open the Footprint selector, and 
    pick the matching footprint from a configured library (or a close equivalent buzzer/transducer 
    footprint—double-check pin polarity and hole spacing against the datasheet).
	
    - Alternatively, run `Tools → Assign Footprints` and map LS1 there. 
    
    [1] (https://forum.kicad.info/t/manually-reassign-footprints-what-is-this/67723), 
    [2] (https://www.youtube.com/watch?v=4IF88X0O5NI)

4. Sync to the PCB & verify:
	
    - Update the PCB from the schematic (F8 / Update PCB from Schematic) and run Electrical Rules Check (ERC) 
    and Design Rules Check (DRC)—especially if the footprint came from a third-party/external source, since 
    pad/pin mismatches can sneak in. 
    
    [1] (https://forum.kicad.info/t/manually-reassign-footprints-what-is-this/67723)

### If you can't find MLT-8530_JHE anywhere

Look up the MLT-8530 transducer datasheet to confirm dimensions and pad layout, grab a KiCad footprint 
from a trusted source (or draw one in the Footprint Editor), assign it to LS1, and verify the courtyard/drill
holes against your board. 

[1] (https://www.snapeda.com/kicad/),  
[2] (https://forum.kicad.info/t/manually-reassign-footprints-what-is-this/67723),  
[3] (https://www.youtube.com/watch?v=4IF88X0O5NI)  

---

## What does this error mean in KiCad 10? 

```
Error loading schematic '/home/d76x/KiCad/Projects/Zeen-AI-Plug/ZAP-010A/ZAP-010A-inputs-outputs-sheet-02.kicad_sch'. Expecting ''('' in '/home/d76x/KiCad/Projects/Zeen-AI-Plug/ZAP-010A/ZAP-010A-inputs-outputs-sheet-02.kicad_sch', line 3309, offset 1.
```

This error means the schematic file has a syntax error or corrupted S-expression structure at line 3309.

KiCad `.kicad_sch` files are plain-text files written using S-expressions 
(nested data structures enclosed in parentheses, like (wire ...) or (symbol ...)). 
When KiCad reads the file, it expects every new block or element to start with an opening parenthesis 
(. At line 3309, column 1, it encountered something unexpected—such as a stray character, a premature 
closing parenthesis ), a git merge conflict marker (<<<<<<<), or a truncated line from a failed save.

## How to fix it

1. Back up the file first: Make a copy of ZAP-010A-inputs-outputs-sheet-02.kicad_sch before editing it.

2. Open it in a text editor: Open the .kicad_sch file in a code editor that displays line numbers (like VS Code, Kate, Nano, or Vim).

3. Inspect around line 3309: Jump to line 3309 and look at lines 3300 through the end of the file. 

Common culprits include:

	- Git merge conflicts: Look for <<<<<<<, =======, or >>>>>>> if you use version control.
	- Extra or missing parentheses: A stray ) on line 3308 might have closed the entire (kicad_sch ...) root block early, causing KiCad to choke on whatever follows on line 3309.
	- File truncation / corruption: If KiCad crashed or your drive ran out of space while saving, the file might cut off mid-line or contain garbage/null characters at the bottom.

4. Restore from backup if needed: 

If the file is heavily truncated at the bottom, check the project's -backups folder 
(e.g., `/home/d76x/KiCad/Projects/Zeen-AI-Plug/ZAP-010A/ZAP-010A-backups/`) for an automatic zip archive saved 
just before the corruption occurred.

---

# Can I convert a non hierarchical schematic into a hierarchical schematic in KiCad 10.0.8?

Yes, you can convert a non-hierarchical (flat) schematic into a hierarchical schematic 
in KiCad 10.0.8. There isn't a single automatic "convert" button—you restructure it by 
moving circuit sections into sub-sheets and wiring up sheet pins/hierarchical labels. 

[1] (https://forum.kicad.info/t/converting-existing-schematic-to-hierarchic-sheets/57288), 
[2] (https://electronics.stackexchange.com/questions/432444/moving-to-hierarchical-design), 
[3] (https://docs.kicad.org/10.0/en/eeschema/eeschema.pdf), 
[4] (https://www.aivon.com/blog/kicad-hub/kicad-10-adds-support-for-flat-schematic-structures/), 
[5] (http://audiodiwhy.blogspot.com/2026/05/kicad-10-blocks-and-hierarchical-sheets.html)

## How to restructure it into a hierarchy

1. Back up your project first: 
Copy your project folder so you have a clean fallback while reorganizing sheets and net connections.

2. Add a hierarchical sheet symbol: 
In your main (root) schematic, place a hierarchical sheet (`Place > Add Sheet`) and give it a filename (`.kicad_sch`) and sheet name. 

[1] (https://www.aivon.com/blog/kicad-hub/kicad-10-adds-support-for-flat-schematic-structures/), 
[2] (https://docs.kicad.org/10.0/en/eeschema/eeschema.pdf)

3. Move components into the sub-sheet: 
Cut or move the symbols, wires, and local labels for a functional block from 
the main schematic and paste them inside the new sheet. 

[1] (https://forum.kicad.info/t/converting-existing-schematic-to-hierarchic-sheets/57288), 
[2] (http://audiodiwhy.blogspot.com/2026/05/kicad-10-blocks-and-hierarchical-sheets.html)

4. Expose signals at the sheet boundary: Add hierarchical labels inside the sub-sheet for signals that need to leave or enter that block, then import them as sheet pins on the sheet symbol in the parent schematic. (Global labels still connect project-wide, while power symbols connect across sheets unless marked as local power symbols in KiCad 10.) 

[1] (https://docs.kicad.org/10.0/en/introduction/introduction.html), 
[2] (https://docs.kicad.org/10.0/en/eeschema/eeschema.pdf), 
[3] (http://audiodiwhy.blogspot.com/2026/05/kicad-10-blocks-and-hierarchical-sheets.html), 
[4] (https://www.facebook.com/fb-answers/kicad-net-label-vs-global-labels/)

5. Run ERC and update the PCB: Run Electrical Rules Check (ERC) to catch any broken or unintended net connections, then update your PCB from the schematic (F8 / Update PCB from Schematic) to keep footprint links intact. 

[1] (https://forum.kicad.info/t/converting-existing-schematic-to-hierarchic-sheets/57288), 
[2] (https://docs.kicad.org/10.0/en/eeschema/eeschema.pdf)

## A few KiCad 10 details to keep in mind

- Flat vs. hierarchical: 
KiCad 10 supports multiple top-level (flat) sheets as well as parent-child hierarchical sheets. 
Moving blocks into sub-sheets linked via sheet frames gives you true hierarchy (and lets you reuse a sub-sheet multiple times). 

[1] (https://docs.kicad.org/10.0/en/introduction/introduction.html), 
[2] (https://docs.kicad.org/10.0/en/eeschema/eeschema.pdf), 
[3] (https://www.aivon.com/blog/kicad-hub/kicad-10-adds-support-for-flat-schematic-structures/)

- PCB continuity: 
In a KiCad Forum thread, multiple users noted that keeping your schematic synced with the board and cutting/pasting parts cleanly helps avoid breaking existing PCB layout links. 

[1] (https://forum.kicad.info/t/converting-existing-schematic-to-hierarchic-sheets/57288)

- Local power symbols: 
If you reuse a sub-sheet or want power nets like GND or VCC to stay local rather than bridging across sheets automatically, KiCad 10 lets you mark power symbols as local. 

[1] (https://docs.kicad.org/10.0/en/introduction/introduction.html)

Check the KiCad 10 Schematic Editor documentation if you need exact menu paths or rules for hierarchical labels and sheet pins. 

[1] (https://docs.kicad.org/10.0/en/eeschema/eeschema.pdf)

---

# Reference designator conflics in top-level (flat) schematic sheets?

I have a KiCAD 10.0.8 project with three schematics. 
However, I see that the annotations given to some of the resistors overlap. 
For example, I have an R2 in schematic-1 and another R2 in schematic-2. 
Have I done anything wrong?

You have not done anything wrong by organizing your design across multiple schematics—KiCad 10 supports multiple top-level (flat) sheets alongside hierarchical subsheets. However, **having two components with the same reference designator (`R2` on two sheets) is a real conflict** that you need to resolve.

### Why Duplicate References Are a Problem

* **PCB and netlist collisions:** Reference designators identify components across the schematic and PCB layout. Two `R2` symbols cause ambiguous netlists, footprint collisions, or mislinked parts when updating the PCB.
* **BOM and assembly errors:** Bills of materials and pick-and-place files rely on unique designators to count parts accurately and map silkscreen locations.
* **Common causes:** Copying and pasting blocks or subsheets that already carry annotations, manually editing reference fields, or annotating sheets independently without resetting/re-numbering across the project.

### How to Fix Duplicate Annotations in KiCad 10.0.8

1. **Open the Annotation Tool:** Schematic Editor.
In the Schematic Editor, select **Tools → Annotate Schematic…**.
*Verification:* The **Annotate Schematic** dialog opens showing scope, numbering, and reset options.


2. **Choose Reset and Numbering Options:** Before annotating.
Select the option to **reset existing annotations** within your target scope so conflicting references are cleared and reassigned cleanly (you can also set numbering rules such as sheet-based numbering if you want ranges like `100s` and `200s` per sheet).
*Verification:* Your chosen scope and reset option are active in the dialog before you run annotation.


3. **Run Annotation and Save Schematics:**
Click **Annotate** (or **Apply**), then save all schematic sheets.
*Verification:* Each resistor across your sheets now has a unique reference designator (for example, `R2` and `R15`, or `R102` and `R202`).


4. **Run Electrical Rules Checker (ERC):** Final check.
Select **Inspect → Electrical Rules Checker**, then click **Run ERC**.
*Verification:* No duplicate reference designator errors appear in the ERC violation list.


If your PCB layout is already started, run **Tools → Update PCB from Schematic** in the PCB Editor afterward and verify that footprints match their intended schematic symbols.

---

# What are the advantages of hierarchical schematics in KiCad?

Hierarchical schematics in KiCad let you split a large circuit into smaller, linked sub-sheets 
(`SCH_SHEET` objects pointing to `.kicad_sch` files) connected through explicit hierarchical 
labels and sheet pins, keeping complex designs clean, modular, and easier to reuse or maintain. 

[1] (https://docs.kicad.org/7.0/en/eeschema/eeschema.html?googsrc=ai-uk), 
[2] (https://docs.kicad.org/doxygen/understand_hierarchical_schematics.html?googsrc=ai-uk), 
[3] (https://goforfab.com/blog/kicad-hierarchical-schematic?googsrc=ai-uk)

## Key Advantages

- Cleaner organization and readability: 
Break a complex circuit into logical subsystems (like power supply, USB, or GPIO) instead 
of cramming everything onto one giant sheet. 

[1] (https://techexplorations.com/guides/kicad/high-speed-pcb-design/create-the-hierarchical-sheets/?googsrc=ai-uk), 
[2] (https://goforfab.com/blog/kicad-hierarchical-schematic?googsrc=ai-uk)

- Explicit signal boundaries: 
Connections crossing between sheets use hierarchical labels and sheet pins rather than hidden global labels, 
making it clear which nets enter or leave a block. 

[1] (https://www.facebook.com/fb-answers/kicad-hierarchical-schematic-tutorial/?googsrc=ai-uk), 
[2] (https://goforfab.com/blog/kicad-hierarchical-schematic?googsrc=ai-uk)

- Circuit reuse within a project: 
Point multiple sheet symbols to the same child schematic file for repeated blocks 
(such as multiple identical channels or output stages), editing the shared block in one place. 

[1] (https://docs.kicad.org/doxygen/understand_hierarchical_schematics.html?googsrc=ai-uk), 
[2] (https://electronics.stackexchange.com/questions/432444/moving-to-hierarchical-design?googsrc=ai-uk), 
[3] (https://embeddedcomputing.com/technology/analog-and-power/kicad-hierarchical-sheets-for-enhanced-schematics?googsrc=ai-uk), [4] (https://www.facebook.com/fb-answers/kicad-hierarchical-schematic-tutorial/?googsrc=ai-uk)

- Reuse and version control across projects: 
Because each sheet is its own `.kicad_sch` file, you can copy blocks into future boards 
and track changes cleanly in version control. 

[1] (https://docs.kicad.org/7.0/en/eeschema/eeschema.html?googsrc=ai-uk), 
[2] (https://embeddedcomputing.com/technology/analog-and-power/kicad-hierarchical-sheets-for-enhanced-schematics?googsrc=ai-uk), [3] (https://medium.com/@flaviohenriquepereiraoliveira/best-practices-in-kicad-6-sheet-configuration-and-hierarchy-528bd2eb58d5?googsrc=ai-uk)

- Easier debugging, teamwork, and layout: 
Engineers can work on separate sub-circuits, test or troubleshoot blocks in isolation, 
and map functional sheets to physical zones during PCB layout. 

[1] (https://techexplorations.com/guides/kicad/high-speed-pcb-design/create-the-hierarchical-sheets/?googsrc=ai-uk)

- Better printing: 
Smaller, focused sheets are easier to read on paper without hunting across a massive single sheet. 

[1] (https://medium.com/@flaviohenriquepereiraoliveira/best-practices-in-kicad-6-sheet-configuration-and-hierarchy-528bd2eb58d5?googsrc=ai-uk)

## Common Usage Examples & Trade-offs

• Typical setups: A top-level or main sheet wiring together subsystem sheets (power regulation, MCU/module interface, communication ports) or repeating identical channel blocks multiple times. [1] (https://techexplorations.com/guides/kicad/high-speed-pcb-design/create-the-hierarchical-sheets/?googsrc=ai-uk), [2] (https://medium.com/@flaviohenriquepereiraoliveira/best-practices-in-kicad-6-sheet-configuration-and-hierarchy-528bd2eb58d5?googsrc=ai-uk), [3] (https://www.facebook.com/fb-answers/kicad-hierarchical-schematic-tutorial/?googsrc=ai-uk)
• When to keep it flat: Small, simple circuits often work better on a single flat sheet where everything is visible at once without clicking between pages. [1] (https://forum.kicad.info/t/hierarchical-or-flat-schematic-design-what-is-best-for-me-how-to-deal-with-multi-page-schematics/16477?googsrc=ai-uk), [2] (https://goforfab.com/blog/kicad-hierarchical-schematic?googsrc=ai-uk)
• Watch-outs: According to several commenters on Electronics Stack Exchange, navigation can get confusing if the hierarchy grows haphazardly without a clear structure. Also, when multiple sheet symbols share the same underlying .kicad_sch file, changes to that file apply across all instances referencing it. [1] (https://electronics.stackexchange.com/questions/432444/moving-to-hierarchical-design?googsrc=ai-uk), [2] (https://docs.kicad.org/doxygen/understand_hierarchical_schematics.html?googsrc=ai-uk), [3] (https://embeddedcomputing.com/technology/analog-and-power/kicad-hierarchical-sheets-for-enhanced-schematics?googsrc=ai-uk)
For details on how KiCad structures sheet and screen objects under the hood, see the KiCad Understanding Hierarchical Schematics documentation. [1] (https://docs.kicad.org/doxygen/understand_hierarchical_schematics.html?googsrc=ai-uk)

---

# I have a untitled.kicad_sch in my project, how can I change the name of this file in KiCad 10?

To rename `untitled.kicad_sch` in KiCad 10, close or save the file, rename it in your operating system's file manager, 
and update any sheet reference in your project if it is a hierarchical sub-sheet. 

[1] (https://forum.kicad.info/t/rename-a-project/38963), 
[2] (https://docs.kicad.org/10.0/en/eeschema/eeschema.html)

1. If `untitled.kicad_sch` is a sub-sheet (hierarchical sheet)

- Close the schematic editor (or close the tab for untitled.kicad_sch and save your project).
- Rename the file in your project folder using your file manager (e.g., from untitled.kicad_sch to power_supply.kicad_sch).
- Open the root schematic in the KiCad Schematic Editor.
- Select the sheet symbol that links to the old file, open its properties, and point its File name field to the newly renamed .kicad_sch file.
- Save the schematic and project.

2. If untitled.kicad_sch is meant to be your main project schematic

KiCad projects typically name the main schematic after the `.kicad_pro` project file 
(for example, `my_project.kicad_pro` pairs with `my_project.kicad_sch`). 

[1] (https://docs.kicad.org/10.0/en/getting_started_in_kicad/getting_started_in_kicad.html)

- Close KiCad completely so no files are locked or overwritten.
- In your file manager, delete or move `untitled.kicad_sch` if you do not need it, 
or rename it to match your .kicad_pro file name if it contains your main design.

- Reopen the .kicad_pro project in KiCad and verify that the schematic opens as expected. 

[1] (https://forum.kicad.info/t/rename-a-project/38963), 
[2] (https://docs.kicad.org/10.0/en/getting_started_in_kicad/getting_started_in_kicad.html)

For more details on project file naming and sheet structure, 
see the KiCad 10 Getting Started Guide and KiCad 10 Schematic Editor Documentation. 

[1] (https://docs.kicad.org/10.0/en/getting_started_in_kicad/getting_started_in_kicad.html), 
[2] (https://docs.kicad.org/10.0/en/eeschema/eeschema.html)

---

# How do I know whether a label in KiCad is global or local?

You can tell whether a label in KiCad is local or global by looking at its shape/symbol 
on the schematic, checking its properties or selection, or seeing how far its connection reaches. 

[1] (https://docs.kicad.org/master/en/eeschema/eeschema.html), 
[2] (https://pcbeditor.com/kicad-global-label-vs-net-label)

1. Look at the Visual Shape

- Local label (net label): 
Appears as plain text placed directly on or next to a wire without a directional box or border (hotkey L).

- Global label: 
Appears enclosed inside a distinct geometric/directional frame or box (hotkey Ctrl+L).

- (Note: KiCad also has hierarchical labels for parent-to-subsheet pins and directive labels for net/component classes.) 

[1] (https://docs.kicad.org/master/en/eeschema/eeschema.html), 
[2] (https://pcbeditor.com/kicad-global-label-vs-net-label)

2. Check Scope and Behavior

- Local label: 
Connects matching net names only within the current schematic sheet. 
Reusing the same name on another sheet keeps those nets separate. 

[1] (https://www.reddit.com/r/KiCad/comments/117t6zz/global_nets_vs_global_labels/), 
[2] (https://pcbeditor.com/kicad-global-label-vs-net-label), 
[3] (https://docs.kicad.org/master/en/eeschema/eeschema.html)

- Global label: 
Connects matching net names across all sheets in the entire schematic project. 
A single global label with no matching counterpart can also trigger an Electrical Rules Check (ERC) warning 
(single_global_label / "Global label only appears once in the schematic") if enabled. 

[1] (https://haitch.diy/engineering/errors/kicad/kicad-global-label-only-appears-once-in-the-schematic-affa558e3f), 
[2] (https://docs.kicad.org/master/en/eeschema/eeschema.html), 
[3] (https://pcbeditor.com/kicad-global-label-vs-net-label)

3. Inspect or Edit the Label

- Click or double-click the label in the schematic editor to open its properties or see 
which label object type is selected, or place a new one from the label tool palette to 
compare its symbol style. 

[1] (https://docs.kicad.org/master/en/eeschema/eeschema.html)

---

# If I create a label in a sheet does KiCad recognise the same label and net in another sheet?

No, a standard local label in KiCad only connects nets with the same name on the same sheet. 
To connect matching nets across different sheets, use a global label or a hierarchical label. 

[1] (https://forum.kicad.info/t/can-net-labels-be-used-to-make-connections-between-sheets/20472), 
[2] (https://docs.kicad.org/7.0/en/eeschema/eeschema.html), [3] (https://docs.kicad.org/master/it/eeschema/eeschema.html)

- Local labels: 
Connect identically named nets strictly within a single sheet. The same name on another sheet creates a separate net.

- Global labels: 
Connect identically named nets across all sheets in the schematic. 
Most users on r/KiCad agree that global labels are used for connections between sheets.

- Hierarchical labels: 
Connect a subsheet to its parent sheet via imported hierarchical pins. 

[1] (https://www.reddit.com/r/KiCad/comments/1ouxwzp/global_labels_when_to_use_them_instead_of_wires/), 
[2] (https://docs.kicad.org/7.0/en/eeschema/eeschema.html), 
[3] (https://docs.kicad.org/master/it/eeschema/eeschema.html)

See the KiCad Documentation for full details on label types and hierarchical schematics. 
[1] (https://docs.kicad.org/7.0/en/eeschema/eeschema.html)

---

# Where is the "missing 3d models" button in KiCAD 10?

In KiCad 10, the button to add or configure 3D models is found by opening a footprint's properties (E key), 
going to the 3D Models tab, and clicking the folder/add icon or the configuration path settings.

## Finding and Fixing Missing 3D Models in KiCad 10

- Path Variable Issues: 

KiCad 10 changes how environment variables handle paths (such as transitions from older versions referencing KICAD8_3RD_PARTY). 
If your models are missing globally or from third-party libraries, go to `Preferences > Configure Paths` 
and ensure your environment variables are correctly mapped or manually add a matching path variable.

- Adding a Model to a Footprint:

Open your PCB or Footprint Editor and select the component.
Press E to open Footprint Properties.
Navigate to the 3D Models tab.Click the Add 3D Model (folder icon) button at the bottom/side 
of the model list to browse for your `.step` or `.wrl` file.

- Default Formats: 

KiCad 10 defaults primarily to `.step` files for official library 3D shapes, so ensure your 
paths point to valid directories containing the updated model formats.

---

# How do I place the KiCad icon on the silkscreen?

To place the KiCad icon or any custom logo on your PCB silkscreen, use the built-in 
Bitmap to Component Converter tool.

[Add graphics and logos to PCBs in KiCAD Penguin Tutor](https://www.youtube.com/watch?v=JVZk_96jJsI#:~:text=Use%20the%20bitmap%20to,printed%20and%20white%20areas)   

- Step 1: 
Prepare the ImageFind a clean, high-contrast black-and-white image or the official KiCad logo file (.bmp or .png).
Ensure the background is black and the logo/icon is white if you want it printed, or use the negative option inside 
the converter.

- Step 2: 
Convert the Image to a FootprintOpen the main KiCad project launcher.
Click on the Bitmap to Component Converter (Image Converter) tool.
Load your image file into the converter.
Set the output format to Footprint and choose the target layer as Front Silk Screen (F.SilkS).
Adjust the resolution (dots per inch) or scale to resize the icon.
Click Export to file to save it as a footprint into a custom or personal footprint library (ending with .pretty), 
or use the Clipboard / Export to Clipboard feature.Step 3: Place the Icon on the PCBOpen your PCB Editor in KiCad.
If you exported to a library, add that library via `Preferences > Manage Footprint Libraries` (if not already added).

Click the Add Footprints tool (shortcut F) and search for your newly created logo/icon footprint.Alternatively, 
if you exported it via the clipboard, right-click and select Paste directly into your PCB layout.

Click to drop the icon onto the board, then use the move (M) or rotate (R) tools to position it correctly on the silkscreen.

---

# Can I edit a single instance of a footprint in KICad?

Yes, you can edit a single instance of a footprint directly 
on the PCB without affecting other identical components, because 
once placed on a board, each footprint instance functions as an 
independent copy.

## How to Edit One Footprint Instance

- Open Properties: 

Hover your mouse over the specific footprint on your PCB and press E 
(or right-click the footprint and select Properties).

- Modify Local Settings: 

Change fields like text, reference designators, values, or graphical elements. 
These changes apply only to that specific instance on the board.

- Edit Pads/Graphics Locally: 

If you need deeper geometric changes (like moving a pad or changing a silkscreen line) 
just for that single part, select the footprint, press `Ctrl + E` to open it in the 
Footprint Editor, make your tweaks, and do not save it back to the global library. 
Instead, your edits remain isolated to that unique copy on the PCB canvas unless 
explicitly pushed or saved elsewhere.

> Note: 

Be careful if you run an "Update Footprint from Library" command later, as syncing 
with the master library can overwrite your local, one-off modifications if the 
reference matches a standard library item.