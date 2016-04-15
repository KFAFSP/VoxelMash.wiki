# Chunk

## Definitions

The voxel space is the entire volume of occupied and unoccupied voxels inside a voxel grid. All tiles in the grid are mapped into the voxel space, thus fixing their geometry to any given point in time to a discrete voxel shape. The voxel space is generally sparsely or monotonously populated, and is therefore optimized as a voxel octree. This optimization allows for fast queries concerning voxel data in any given volume and reduces the chunks memory footprint.

```
1 Voxel = smallest volume unit
1 Block = 16x16x16 Voxels
1 Chunk = 16x16x16 Blocks = 256x256x256 Voxels
```

## [[Voxels|grid.chunk.voxel]]

The voxels are the smallest volume unit that discretize the continous material volume. 

## [[Coordinates|grid.chunk.coordinates]]

The chunk space coordinates allow addressing of individual voxels as well as power-two groups of voxels that snap to power-two offsets.

## [[Octree|grid.chunk.octree]]

The octree is used to store the voxel-material mapping and provide fast access for reading voxel data, whilst allowing for medium-speed write access depending on the complexity of the task.