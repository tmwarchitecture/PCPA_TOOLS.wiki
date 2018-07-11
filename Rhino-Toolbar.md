Rhino Toolbar is a custom collection of buttons and dropdowns, connected to scripts. 

# Installation
1. **Close** all Rhino sessions.
1. **Open** Rhino.
2. In windows explorer, navigate to the folder **X:\05_RHINO STANDARDS\01 PCPA TOOLS\TOOLBAR\CURRENT**
3. **Drag and drop** the file **PCPA_WIP** from the folder above onto the open Rhino session.
4. **Close** Rhino (this saves the toolbar to your Rhino settings). 

*PCPA* Should appear at the top menu bar of Rhino.

# Features

## Layers

## Project Info

## Project Levels

## SoftBIM
### Stair
Creates a 3D stair from a 2D line or polyline paths. Stair keeps risers <7" but then uses the input path length to get tread lengths.
Does not currently support curved paths.

## Blocks

### Iterate Design Option
Copies an existing block and creates a new one. It then places this new block onto a layer of the same name under '3_Design Options'. If the existing block has a number suffix, separated by a '_' the default name will count up one number for the new block. Default name will also default to have a prefix of today's date.
### Make Block Unique
Renames a block instance to a new name. Default name has a date stamp prefix, and tries to add 1 to the suffix, if it is separated by an underscore.
### Super Explode
Recursively explodes a block and all blocks within.
### Populate
Used to randomly place blocks on a surface.
1) Select Surface (no polysurfaces or curves)
2) Input the number of blocks to place on the surface
3) Select the type of object to place. 3D People, 2D People, and 2D Trees will load blocks from the network and populate them on the surface. Custom Block will let you select a block already in your model (note: It will use the existing blocks origin point for locating on the surface, recommended to relocate the base point of that block to the center of the block).
### Reset Block Scale
Will reset a block that has been scaled to its default size.
### Export and Link
Exports a block to an external Rhino file, and then changes it to a linked block in the original Rhino file. Can be quick way to extract a block you have already created for someone else to work on.

## Legacy
Functions from the first version of the PCPA Toolbar.