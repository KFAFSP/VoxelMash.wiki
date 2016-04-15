# Octree

## Definitions

All voxels in the chunk are compressed into an octree. This structure subdivides every volume, starting from the chunk, into 8 child volumes of equal size. They correspond to the address volumes that were defined in the coordinates section.