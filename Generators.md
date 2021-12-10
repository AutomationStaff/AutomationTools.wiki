# Rim Generator tool

_Please be aware this tool is still in development, and may break unexpectedly.  Please report any bugs you find on the issues section of this git repository_

## New Rim Project (button):
Creates and sets up a new rim model with the appropriate folder structure inside whatever folder you have selected.  It generates a mesh, an empty, a mirror, array, bevel and triangulate modifiers.  This isn't meant to be a model generator, so the options listed below are mainly for your convenience, as you will likely be deleting most of the mesh and adding your own.  It's meant to be a visual aid, plus a fast way to get set up making a rim project.  The core dimensions of the rim are where they need to be, as in the hub is the correct size, and x-axis offset.  The outside inner and outer lips of the rim are where they should be for the base mesh as well.  It's best not to remove these elements, since their locations are important to correctly setting up the rim's location in 3D space.
### Options:
* Wireframe: toggles wireframe visibility
* Array Visibility: toggles the visibility of the array modifier.
* Mirror Visibility: toggles the visibility of the mirror modifier.
* Pie Slices (Spokes): This is the number of mirrored rim sections, if you choose 5 slices for example, you will get a mesh, with a mirror, spun around an empty with the array modifier 5 times.
* Subdivisions: This is the number of times your mesh is split, think of it as pie slices inside your pie slices.  Choose a number that will give you enough detail to not be blocky, but not so high that you'll have trouble modeling with something with so many subdivisions.  This is not a modifier.
* Spoke Size: Size of the spoke holes in each rim.  It might be best to remove the spokes before modifying your rim, to make the mesh simpler, the spokes are primarily there as a visual aid.
* Rim Depth: Another visual aid that sets the depth of the spokes, note that the hub doesn't change.
* Thickness: Another visual aid that sets the thickness of the spokes.  It won't matter if you simply remove the spokes before you model.
* Center Cap Diameter: Another visual aid to help you with lug nut positioning, should you need it.
* Center Cap Thickness: You can keep the center cap as well and modify it as needed.
* Lug Nuts (checkbox): toggles the creation of a set of lug nut meshes, contained inside a single object.
* Lug Nuts: set the number of lug nuts
* Lug Nut Rotation: Rotates the lug nuts individually
* Lug Nut Spin Offset: Offsets by rotation the lug nuts to better align with your project as needed.
* Lug Nut Span: Offsets by distance from center the lug nuts.
* Update Viewport Colors: Will set the material colors in the viewport view, defaults to off in case you have your own custom colors, so don't click it on unless you want to over-write your custom colors.  If the rims are entirely one color, click it on to apply colors.  Once the materials are made and assigned, this button will cease to do anything.
* Add to new Collection: This allows you to add a rim to a new collection, or tick off to add it to the selected collection
* Add Custom Template?: Will generate a rim morph template with matching subdivisions to the rim.

## Lerp Bevel Width  (button):
In Development: Currently not really working: The purpose of this button is to add drivers to the rim to allow for bevel width adjustments based on the rim's shape key scale.  If you had only a fixed bevel size, as the rim scaled up, the bevel would remain the same size, appearing tighter and tighter as the rim scaled larger.  The Lerp Bevel Width button is intended to give you control over how much the bevel size scales up as the rim scales up.

## Help (button):
Opens up a web browser to this page.

(Button currently still labeled 'Add Mesh to Rim Project', will be updating that soon.

