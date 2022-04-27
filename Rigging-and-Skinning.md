**_Note! Before proceeding with this section, ensure you've reviewed the Active Mesh section of the wiki for requirements to make the following steps work_**

# Bones
Bones contain tools for generating bones and easy bone navigation in Edit, Pose and Weight Paint
modes.
* **[Add]** Generate Body bones from the list. For fixtures select ‘New Bone’
and rename.
* **[Scale]** Scale the existing bones. New bones will be generated with the
specified scale. Set the value and press Apply. The scale
is relative to a car body size.
* **[Symmetrize]** Mirror selected bones along -X axis (Standard Blender Symmetrize).
* **[Select]** Existing bones pop-up list for quick selection.
Edit/Pose/Weight - mode pins. The bone is selected in one of these
modes. Weight Mode is the most commonly used.

# Brush
## Add/Sub
Automatic Draw Brush selection in two brush blend types in Weight Paint mode. The brush uses
scene Weight value.
* **[Add]** ADD brush blend type.
* **[Sub]** SUB brush blend type.
* **[Add/Sub]** Toggle between Add and Sub.
## Presets
* **[Weight Paint 2D ]** This preset can be used when you start new rigging and the scene has default
brush settings. It sets Draw Brush settings to: [_Auto
Normalize = 'True', Falloff = 'Constant', Falloff Shape = 'PROJECTED',
Lock Relative = 'True', Restrict = 'True'_]

# Vertex Groups
* **[Unlock]** Unlock the active vertex group and lock others except for Root. It protects 
inactive vertex groups' weights from modification during weight painting.
* **[Sync with Bones]**  Forced generation of vertex groups for existing bones. By default the
bones are created with vertex group pairs.
* **[Select Bone]** Select the bone connected to the active vertex group. It takes mode
selection pinned in the Bone menu.
* **[Weight]** Standard Blender Weight value slider.

# Shape Keys
* **[Body]** Add an empty car body shape key. A new shape key takes its name from the active vertex group.
* **[Rim]** Generate three empty Rim shape keys: _Basis, Scale, Offset_.
* **[Value]** Standard Blender shape key 0 to 1 value, which can be toggled by clicking the slider's right end button. 

# Weights
* **[Value]** Weight value. Does not change scene Blender Weight value. It is used only in this tool.
* **[Increase/Decrease]** Increase or decrease weight of each vertex in the active vertex group.
Replaces the manual procedure of switching the current mode to Weight
Paint mode, selecting and scaling brush then painting in x-ray mode. It can
also be used for tweaking weights to avoid body morphs overlapping.
* **[Sel]** Fills only selected vertices.
* **[Act]** Fills all vertices in the active vertex group.
* **[All]** Fills all vertex groups of the skinned mesh.
* **[Clamp]** Sets to 0.0 all weight values that less than 0.004 in all vertex groups. 

# Options
* **[Select]** Always select all vertex group vertices in Weight Paint Mode. On
by default.
* **[Lock]** Always lock vertex groups that are not Root or active. On by default.
* **[Auto Sync VG ]** Always generate a vertex group when a new bone is added. On by
default.