# KiCAD FAQ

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