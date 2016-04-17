# Coordinates

## Definitions

The voxel space is divided into chunks of size 16x16x16 Blocks, with each chunk being it's own voxel octree. Therefore, the required address length to uniquely identify any voxel in a chunk is 8 bits (256 voxels in each axis). However, in the normal use case the address length decreases to only 4 bits, assuming that only blocks are being stored.

The coordinate representation accounts for the level, that is the size of the addressed volume, by adding another 4 bits to the coordinate triple. The levels are enumerated from largest (Chunk) to smallest (Voxel), with each new level halving each dimension of the addressed volume. This results in a total of 9 Levels, labelled from 0 trough 8. In practice, the reverse of the level is stored, also called the shift, where the Voxel would be 0 and the Chunk 8.

As for the coordinate triple: only the indices on the current level are stored, meaning that any triple may have precision only up to the addressed level. Therefore, each dimension must be rounded or clamped. The clamping mask for a coordinate triple (s, x|y|z) is calculated and applied as follows:

```
clamp = 0xFF >> s

new_x = x & clamp
new_y = y & clamp
new_z = z & clamp
```

## Ordering

To speed up the lookup of coordinate volumes, coordinate volume addresses are totally ordered. The individual volumes are sorted hierarchically, meaning that a parent always comes before its children, and the children are sorted from left to right, bottom to top, front to back in the Cartesian coordinate system.

## Serialization

Coordinate triples can be formatted as strings or byte sequences. Depending on the usage case, optimizations in address length should be made. The byte serialization formats account for that by shrinking the length in case of larger address volumes. The convention hereby defines:

```
s := Shift index [0, 8]
l  = 8 - s

x := X offset in Level l [0, 2^l)
y := Y offset in Level l [0, 2^l)
z := Z offset in Level l [0, 2^l)
```

The canonic string format for chunk space coordinates is as follows:

`(s, x|y|z)`

The following serialization methods are allowed:

```
level => pfx | data

1 Byte (Chunk):
l = 0 => 000 0 0000

1 Byte (large Block group):
l = 1 => 000 1 0zyx

2 Byte (up to Block):
l = 2 => 001 0 00zz 00yy 00xx
l = 3 => 001 1 0zzz 0yyy 0xxx
l = 4 => 010 0 zzzz yyyy xxxx

3 Byte (excluding Voxel):
l = 5 => 101 0 0zzz zz00 yyyy y00x xxxx
l = 6 => 110 0 zzzz zz0y yyyy y0xx xxxx
l = 7 => 111 z zzzz zzyy yyyy yxxx xxxx

4 Byte (Voxel):
l = 8 => 100 0 0000 zzzz zzzz yyyy yyyy xxxx xxxx

1 Byte (Out of range):
s = 9 => 011 0 0000
```

This accounts for the normal use case, where singular Voxels are more unlikely than groups, and the standard fill inside a chunk consists solely of blocks, most of which will even likely be grouped into larger volumes.

## Operations

### Step-Down

A step-down operation returns a child address volume of the specified address volume, which requires the child's path. The path can be any number between 0 and 7 (since there are 8 children to each node in an octree). The path directly corresponds to the sort order and is therefore a bit-mask of the 3 decisions for each axis.

## Step-Up

A step-up operation returns the parent address volume of the specified address volume.

## Set-Path

A set-path operation returns a sibling of the specified address volume.