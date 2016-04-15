# Voxel space

## Definitions

The voxel space is the entire volume of occupied and unoccupied voxels inside a voxel grid. All tiles in the grid are mapped into the voxel space, thus fixing their geometry to any given point in time to a discrete voxel shape. The voxel space is generally sparsely or monotonously populated, and is therefore optimized as a voxel octree. This optimization allows for fast queries concerning voxel data in any given volume and reduces the chunks memory footprint.

```
1 Voxel = smallest volume unit
1 Block = 16x16x16 Voxels
1 Chunk = 16x16x16 Blocks
```

## Coordinates

The voxel space is divided into chunks of size 16x16x16 Blocks, with each chunk being it's own voxel octree. Therefore, the required address length to uniquely identify any voxel in a chunk is 8 bits (256 voxels in each axis). However, in the normal use case the address length decreases to only 4 bits, assuming that only blocks are being stored.

The coordinate representation accounts for the level, that is the size of the addressed volume, by adding another 4 bits to the coordinate triple. The levels are enumerated from largest (Chunk) to smallest (Voxel), with each new level halving each dimension of the addressed volume. This results in a total of 9 Levels, labelled from 0 trough 8.

As for the coordinate triple: only the indices on the current level are stored, meaning that any triple may have precision only up to the current level. Therefore, each dimension must be rounded or clamped. The clamping mask for a coordinate triple (l, x|y|z) is calculated as follows:

`clamp = 0xFF >> (8 - l)`

### Ordering

To speed up the lookup of coordinate volumes, coordinate volume addresses are totally ordered. The ordering is done by comparing the elements of the address 4-tuple in the order l-x-y-z, meaning that the bigger volumes precede the smaller volumes, and the individual cubes are ordered left-to-right, bottom-to-top, front-to-back in a standard Cartesian coordinate system.

### Serialization

Coordinate triples can be formatted as strings or byte sequences. Depending on the usage case, optimizations in address length should be made. The byte serialization formats account for that by shrinking the length in case of larger address volumes.

The canonic string format for chunk space coordinates is as follows:

`(l, x|y|z)`

When serializing a coordinate triple with Level <= 4 (Block), the following format is to be used:

`0lll zzzz yyyy xxxx` (2 Bytes)

When serializing a coordinate triple with Level <= 8 (VoxelGroup), the following format is to be used:

`lllz zzzz zzyy yyyy yxxx xxxx` (3 Bytes)

In the remaining worst-case, where the Level = 8 (Voxel), the following format is to be used:

`0000 llll zzzz zzzz yyyy yyyy xxxx xxxx` (4 Bytes)

This accounts for the normal use case, where singular voxels are more unlikely than groups, and the standard fill inside a chunk consists solely of blocks, most of which will even likely be grouped into larger volumes.

#### Examples

The following definitions are equal:

```
Level = 3 (Block Group, size 2x2x2), X = 4, Y = 2, Z = 3

(3, 4|2|3)
{0011 0011 0010 0100}
{0110 0000 1100 0001 0000 0100}
{0000 0011 0000 0011 0000 0010 0000 0100}
```

### Math

The following operations can be performed on coordinates:

* (whole) Addition
* Rounding (Step-Up)
* ("fractional") Addition (Step-Down)

The step-up operation returns the enclosing address volume (or any higher volume), while the step-down operation returns an enclosed address volume (or any lower volume), with respect to the octree.

#### Addition

Assume (l1, x1|y1|z1) and (l2, x2|y2|z2) are the coordinates of two address volumes. The addition is computed as follows:

```
assuming (l1 >= l2)

new_l = max(l1, l2)

new_x = x2 << (l1 - l2) + x1
new_y = y2 << (l1 - l2) + y1
new_z = z2 << (l1 - l2) + z1
```

Implemented as:

```csharp
ChunkSpaceCoords cscLeft, cscRight = ...;
ChunkSpaceCoords cscResult = ChunkSpaceCoords.Add(cscLeft, cscRight); // Static add method.
ChunkSpaceCoords cscResult = cscLeft.Add(cscRight); // Instance add shortcut.
```

#### Step-Up

Assume (l, x|y|z) are the coordinates of an address volume. The n-th step-up volume is computed as follows:

```
assuming (n >= 0)

new_l = max(0, l - n)
new_x = x >> n
new_y = y >> n
new_z = z >> n
```

Implemented as:

```csharp
ChunkSpaceCoords cscCoords = ...;
ChunkSpaceCoords cscResult = ChunkSpaceCoords.StepUp(cscCoords, 4); // Static step-up method.
ChunkSpaceCoords cscResult = cscCoords.StepUp(4); // Instance step-up shortcut.
```

#### Step-Down

In order to step down, the decisions that select the subvolume, called the path, must be provided. Each addressed volume is subdivided into 2 smaller subvolumes along each axis, therefore 8 possible decisions exist each step.

Assume (l, x|y|z) are the coordinates of an address volume. The n-th step-down volume with the path (p1, p2, ..., pn) is computed as follows:

```
assuming (n >= 0)
assuming (l + n <= 8)
assuming (0 <= pi <= 7)

new_l = l + n
new_x = OR (x << 1 | (pi & 0x01)) over each i from 1 to n
new_y = OR (y << 1 | (pi & 0x02) >> 1) over each i from 1 to n
new_z = OR (z << 1 | (pi & 0x04) >> 2) over each i from 1 to n
```

Alternatively, the step down can be expressed as a sum:

```
assuming (n >= 0)
assuming (l + n <= 8)
assuming (0 <= pi <= 7)

defining (ci = (8, pi & 0x01|pi & 0x02|pi & 0x04))

new = (l, x|y|z) + SUM (ci) over each i from 1 to n
```

Implemented as:

```csharp
ChunkSpaceCoords cscCoords = ...;
ChunkSpaceCoords cscResult = ChunkSpaceCoords.StepDown(cscCoords, 0x01); // Static step-down method.
ChunkSpaceCoords cscResult = cscCoords.StepDown(new {0x00, 0x04, 0x07, 0x02}); // Instance step-down shortcut (with enumerable path).
```

### Tree operations

Since each chunk space address volume represents a node of the chunk octree, tree traversal operations can be performed them. This includes the step-down and step-up operations, as well as parent-child relation operations.

#### Parent-Child-relation

An address volume is the parent of another address volume if the level of the child is higher, and the child has a direct path to the parent. This can also be expressed as the child address being prefixed by the parent. Assuming (lp, xp|yp|zp) is the parent and (lc, xc|yc|zc) the child, the relation is valid under the following condition:

```
lp < lc
AND
xc >> (lc - lp) = xp
AND
yc >> (lc - lp) = yp
AND
zc >> (lc - lp) = zp
```

This implies: (0, ...) is the parent of everything, and (8, ...) is never a parent.

Implemented as:

```csharp
ChunkSpaceCoords cscParent, cscChild = ...;
cscParent.IsParentOf(cscChild);
cscChild.Parent == cscParent;
```

#### Child enumeration

Assuming that (lr, xr|yr|zr) is the root of an octree, there is a set of children with a direct path to the root. That set {(lc, xc|yc|zc)} can be enumerated as follows:

```
children(lr = 0) = {} (empty set)
children(...) = UNION {root.stepDown(i)} over each i from 0 to 7
                UNION children(root.StepDown(i)) over each i from 0 to 7
```

Implemented as:

```csharp
ChunkSpaceCoords cscCoords = ...;
ChunkSpaceCoords[] aChildren= cscCoords.GetChildren(ChunkSpaceLevel.Level6).ToArray();
```

#### Root path

Any address volume (l, x|y|z) can be uniquely identified by it's path in the tree starting from the root node (0, 0|0|0). This path can be obtained by iterating over all the bits in the triple as follows:

```
path = CONCAT ((x >> i) & 0x01)
              | ((y >> i) & 0x01) << 1
              | ((z >> i) & 0x01) << 2 over each i from l to 0
```

Implemented as:

```csharp
ChunkSpaceCoords cscCoords = ...;
byte[] aPath = cscCoords.RootPath.ToArray();
```

## Octree

All voxels in the chunk are compressed into an octree. This structure subdivides every volume, starting from the chunk, into 8 child volumes of equal size. They correspond to the address volumes that were defined in the coordinates section.