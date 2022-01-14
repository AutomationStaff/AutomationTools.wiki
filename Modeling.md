# UVs
## Lights
Fixture Lights UVs are used for automatic UV mapping of fixture light parts. The following tools assign different material properties. Select faces and click a
button.
* **[Facets]** Faceted reflector.
* **[Flat]** Flat reflector.
* **[Stripes]** Vertical stripes on the reflector’s edge.
* **[Bulb]** Transparent bulb.

## UV Tools
A set of tools for fast Automation assets UV unwrapping. In most cases UV Editor is not required and work can be done solely in 3D viewport. Use in 2 or 3 steps:

1. Add and make sure UV seams look right
2. Unwrap
3. Add UV checker if it is needed

> **UV Seams**
* **[Hard Edges to UV Seams]** Add UV seams based on the mesh's marked hard edges. If there is no verts/edges/faces selection, it  marks UV seams on top of all hard edges. Any selection limits that to the hard edges the script finds in the selection.
* **[Cylinder]** An experimental tool for marking UV seams on the non-triangulated cylindrical shapes. It should add top/bottom cap seams and a seam between them for correct future unwrapping into maximum 3 UV islands. Use pop-up menu to find right values. The tool is useful as a template when you need to unwrap a number of similar cylinders.
> **Unwrap**
* **[Unwrap]** Unwrap selection using already marked UV seams and then scale the UVs according to Texel Density value.
* **[Texel Density]** UV size value for scaling UVs. Default Automation UV scale is 50, which is 1x1 scene unit = UV box size in Blender.
* **[Get]** Replace current UV size value by the measured UV size value of selection.
* **[Set]** Scale the UVs of selection according to current UV size value.
> **UV Checker**
* **[Add]** Add a checker texture for UVs debugging.
* **[Show]** Show the checker texture in Solid mode only.
* **[Hide]** Hide the checker texture in Solid mode only.
* **[Scale]** Scale the checker texture on the active material (Material Preview mode only)
> **Transform**
* **[Rotate]** 90 deg UVs rotation of selection in 3D viewport. It requires minimum 1 selected face to rotate the correspondent UV island. Face selection is expected by default. Used when the UVs direction should be consistent, for example for assets with anisotropic materials. 
* **[Mirror]** X or Y UV island mirror. It works similar to Rotate tool.

# Normals
> **Fix normals**
* **[Split]** Unlock normals.
* **[Reset]** Fix broken normals.

# Curves
Generate curves/lines/mesh from selected vertices/objects depending on dropdown selection(Bezier/Line).
 * **[Vertices/Objects > Curve]** Generate a curve/line/mesh from selected vertices/objects.
 * **[Edges > Curve]** Generate a curve/line/mesh from selected mesh edge(s).

# Modifiers
* **[Toggle All]** Toggle all visible modifiers in the stack. Those hidden, remain hidden.
* **[Toggle by Type]** This tool does not have a button on the AT panel. In order to toggle individual modifiers by type, you can use hotkeys. Find, activate
and assign keymaps in _Blender Preferences > Keymap > 3D View_ by inserting the
command name `view3d.toggle_modifies`_by_type in the search bar. Default hotkeys
(1-9) are active for the most frequently used _Mirror, Bevel, Subsurface, Solidify,_
_Shrinkwrap, Curve, Boolean, Triangulate, Lattice_ modifiers if they do not overlap
with existing keymaps. Others stay inactive and unassigned by default.
* **[Transfer]** Copy the active modifier to all selected objects. Active object is the source mesh.
* **[Copy and Apply]** Duplicate and apply active visible modifier(s). If ‘Active only’ option
is not selected in the left-bottom menu, it takes all modifiers of the same type as
active.
* **[Apply with Shape Keys]** Apply active (Mirror/Array/Shrinkwrap/Bevel/Triangulate) modifiers on the mesh with
shape keys. Note that applying Mirror modifier involves applying all Shrinkwrap modifiers automatically. Note that other modifiers of different types in the stack will likely cause loss of Shape Keys or errors.

# Triangulation
* **[Rotate Edges Beauty]** Beauty non-destructive Triangulate modifier edge rotation. Requires face selection.
Beauty method tries to rotate edges in the same direction as possible. Perfect
for flat areas such as bonnets or windshields. On complex geometry and messy
areas it is recommended to be used together with Fixed method.
* **[Rotate Edges Fixed]** Fixed non-destructive Triangulate modifier method edge rotation. Fixed
method simply flips edges direction. Good for individual face tweaks. Used for
fixing mirrored body triangulation when the Mirror modifier already applied.

# Vertex Color
Works in 3 modes depending on selection or how it is going to be used.
> **Vertex**

* Default mode if Polygon or Replace modes are not active. Press one of the buttons that represent colors to get selected vertices painted. Used for adding smooth color gradients.

> **Polygon**

* Similar to Default but in `Face Selection Masking Mode` and requires face selection. Painted area is limited by the selected face edges, which is used in most cases for vertex painting engine assets.

> **Replace**

* Used to replace existing vertex colors on the mesh. From the drop-down menu select the target color to be replaced and then press one of the (source) color buttons from the top. It might take some time to get it done on high-poly meshes.

# Materials
## Generate
* **[Body Mats]** Generate body materials on the mesh (_Paint, Bonnet , Bumper_Front ,Bumper_Rear , Chrome , Paint_Two_Tone , Plastic , Reflective_Mirror, Soft_Top, Trim, Window_Pillar, Window_Trim, Windows, Wing_Mirror_Trim, BonnetCam, CabinBounds , CargoBounds , DriverCam , FrontBounds , LipPlacement, LowerBounds_)
* **[Fixture Mats]** Generate fixture materials on the mesh (_Reflector , Glass , Panel , Bolt_).
## Cleanup
* **[Mesh Unused]** Remove unused materials from the mesh.
* **[Mesh All]** Remove all material slots from the mesh.
* **[Scene Unused]** Remove unused materials from the scene.
* **[Scene All]** Remove all materials from the scene.
## Edit
Used for quick Add and Replace materials
* **[Source]** Manually type the name of material that should replace the target material. Alternatively, use Get button to get it from the context object's active material. Use Add button to generate it in a new slot of the selected object(s).
* **[Target]** Specify the material that should be replaced on selected objects.
* **[Apply]** Do material replacement.

# Naming
* **[Fix Object Names]**  Fix names by removing .00# endings on selected objects.
* **[Fix Material Names]** Fix material names by removing .00# endings on selected objects.

# Hierarchy
* **[Body]** Add a body Collection. 
* **[Rim]** Add a Rim Collection.
* **[Fixture]** Add a Fixture Collection.
* **[Group]** Add an empty and parent the selected objects to it. The empty scales to a very small size.
* **[Collection]** Add a new collection and put selected objects inside.

# Shading
* **[Car Paint/Basic]** Toggle between Car Paint and Basic Viewport Shading. Used for checking reflections and finding
bugs. The tool requires specified Active Mesh.

# Sockets
Used for generating empties to export them as Unreal Engine sockets
* **[Add in Selection Center]** Add an empty in the mesh selection center.
* **[Add in Pivot]** Add an empty in the object's center position.

















