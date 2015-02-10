Since the last update, I have heavily refactored the code, especially the code for the world. Here are some of the changes.

## 3D Noise

Instead of just using 2D perlin noise as a heightmap, the generation now uses 2D and 3D noise to generate more interesting terrain. It took me a long time to figure out the exact numbers and tweaks for this, then some more time to figure out the block layers (grass on the top, then a layer of dirt and then stone).

This generation produces very cool results.

_TODO: Add image._