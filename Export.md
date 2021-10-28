* **[Body]** Non-destructive car body body export. Body mesh and boundboxes can be separate
meshes and hidden. No selection except for the active collection is required.
Export is non-destructive by default, which means if ‘Apply Modifiers’ option is unchecked,
the modifiers will be applied only in the final exported fbx scene. Otherwise, the body will
be exported without modifiers and this option is used for bodies without or with already
applied modifiers.
During non-destructive export all changes are made to a copy of the body, which is
exported to fbx and mirrored triangulation is fixed automatically. The source meshes in the
collection remain unchanged.
If Debug option is selected, in result, instead of export, a new mesh with applied modifiers will appear in the collection.

* **[Rim]** Single and Batch non-destructive Rim Export. For Single export, select a collection that contains rim mesh(es). For Batch export, select a parent collection that has rim collections inside. Rim can consist of multiple meshes, which can have _Mirror, Array, Bevel, Triangulation_ modifiers in the stack. To control bevel width on shape keys, add Lerp Bevel Width driver from `AT -> Modifiers`.
If Debug option is selected, in result, instead of export, a new mesh with applied modifiers will appear in the collection.

* **[Hierarchy]** Batch Export of objects with hierarchy such as LODs or meshes/unconverted
curves/empties(as Unreal socket objects) located inside empties. Select empties and press
Add button. It will store the selection for export. Once it is done, any selection is no longer
needed for this export. Select the path and click Export. Fbx files are named as the top
parent empties.
Each parent empty with its content will be a unique file. The script converts curves to
meshes and fixes inverted normals on mirrored geometry. In order to be imported
correctly in Unreal, Sockets should be named strictly: `SOCKET_AnySocketName` and be a
child of a mesh that will contain it in Unreal.
Each top parent empty gets a special fbx_type property for export if LODs option is
selected.
Check Unreal Engine Import Settings to make sure that the meshes are combined when
they are being imported in Unreal or each mesh will be imported as a separate asset.

* **[Fixtures]** Single and Batch non-destructive Fixture export. Selection for export works almost the same way as the Rim export collection selection, but the hierarchy include one more parent collection. Armature should be placed in a Skinned Mesh collection. Fbx files are named as collections.

* **[Batch Export]** Standard batch export with support of adding binded Armature to the skinned mesh file. Each fbx file inherits the name of its mesh. Select only meshes and press Export button. This export tool does not have any non-destructive features and is the best option for fast export if the modifiers (except for Armature) on your meshes have already been applied.