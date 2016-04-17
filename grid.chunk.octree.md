# Octree

## Definitions

All voxels in the chunk are compressed into an octree. This structure subdivides every volume, starting from the chunk, into 8 child volumes of equal size. They correspond to the address volumes that were defined in the coordinates section.

Material indices are stored as 16bit unsigned integers, limiting the possible amount of materials in one chunk. Theoretically, this imposes the following limits:

```
Voxel maximum:
1 Chunk = 256^3 Voxels = 2^24 Voxels

Material maximum:
                       = 2^16 Materials

Usable limit: ~3%
```

This limits the maximum amount of different materials per chunk, even using differential mapping, to 2^16, and therefore only allowing a diversity of about 3% in all available voxels.

## Structure

The tree supports two major operations: Get and Set. The get operation gets the material index for a specified address volume, searching upward. The set operation sets the material index for a specified address volume.

In order to allow further optimization, the following assumptions are made:

* The tree is an ordered list, consisting only of _terminals_
* When getting, a recursive query for the given terminal address, stepping upward to the parent terminal address, should be executed.
* When setting, the specified terminal is to be assigned, and all upper level terminals should be collapsed.
* The "0" value _always_ denotes an empty voxel.

The memory footprint of the tree is directly proportional to the terminal count. The speed of set operations (namely the collapse step) and other enumerating operations (such as Serialization) also increases with decreasing terminal count.

### Strict

A strict octree does not contain any terminals that represent internal nodes. Therefore, each voxel is only defined by exactly one terminal, or none. Such a strict octree can easily be expanded and collapsed. A terminal can only be collapsed, if all it's children have the same value, in which case it assumes their value, deleting them. A terminal can and must always be when setting expanded.

### Overrides

An octree with overrides allows for even smaller memory footprints through the use of multiple leafs in any path to a voxel. Therefore, the collapse and expand operations become more difficult. An expansion is not necessary, if the compression authority decides that this address volume should override instead of expand. A collapse operation requires the compression authority to make a decision about the value of the collapsed node. In the simplest case all child nodes have the same value, and the collapse operation is trivial, as with strict octrees. In the normal case, the authority must decide what the best parent value is, where as the different subvolume values will become overrides. That parent value must (optimally) be the one that produces the smallest terminal count.

## Terminals

A terminal is a pair of address volume and material index. It represents a leaf of the tree, but assuming that the defined standard for getting values from the tree is used, can also represent an internal node. This allows for further optimization. However, this kind of tree collapse method gets more involved than simply using the standard sparse-octree approach, as it requires the tree to automatically determine the format with the smallest (lowest terminal count) footprint.