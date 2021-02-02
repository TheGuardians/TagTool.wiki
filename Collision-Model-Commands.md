# ImportCollisionGeometry

The importcollisiongeometry command is used to create a new .coll tag using a model in a [format accepted by the Open Asset Import Library (Assimp).](https://github.com/assimp/assimp/blob/master/doc/Fileformats.md)

## Model Requirements
Models imported using this command must have:
* no open edges
* no more than two surfaces sharing a single edge
* no overlapping surfaces
* no more than 65535 edges, vertices, or surfaces

## Arguments


