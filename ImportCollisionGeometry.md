The importcollisiongeometry command is used to create a new .coll tag using a model in a [format accepted by the Open Asset Import Library (Assimp).](https://github.com/assimp/assimp/blob/master/doc/Fileformats.md) Arguments can be used to optionally generate BSP Physics and MOPP code blocks to allow this coll tag to also provide player collision. See the BSP Physics and MOPP codes section below for more information.

## Usage
`importcollisiongeometry [mopp] [force] [debug] <input file directory> <tagname>`
* input file directory - the directory of the model file that you would like to import
* tagname - the name which you would like to give to the new collision model tag that you are importing. this name must be unique and not currently used in the current cache.
### Arguments
* mopp - generate BSP Physics and MOPP code blocks to allow this coll tag to also provide player collision
* force - bypass certain checks on model import including the open edge check. WARNING: collision models with open edges may cause severe physics issues
* debug - increase verbosity of error output to help debug model issues
 
## Model Requirements
Models imported using this command must have:
* no open edges
* no more than two surfaces sharing a single edge
* no overlapping surfaces
* no more than 65535 edges, vertices, or surfaces

## BSP Physics and MOPP codes
A collision model (.coll) tag with BSP physics and MOPP code blocks can be used to create a scenery (.scen) object that has full collision capabilities without the need for a physics model (.phmo) tag. With this arrangement, the scenery object will be static and immovable, similar to map geometry. However, the object can still be manipulated using Forge. When setting up a scenery object in this way, there are a number of important considerations:
* the model (.hlmt) tag associated with the scenery (.scen) tag must NOT reference a physics model (.phmo) tag, or the collision on the scenery object will not be functional.
* the BSP physics block in the coll tag has a tag reference field that MUST reference the parent model (.hlmt) tag, or the game will crash upon model interaction.

## Troubleshooting & Common Errors
* `###ERROR Failed to split surface!`
This uncommon error usually occurs when the model is either too highly detailed or too small to allow the BSP generator to effectively split surfaces. Check that you have scaled your model correctly according to the model requirements section above.


