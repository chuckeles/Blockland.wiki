Since the last update, I have heavily refactored the code, especially the code for the world. Here are some of the changes.

## 3D Noise

Instead of just using 2D perlin noise as a heightmap, the generation now uses 2D and 3D noise to generate more interesting terrain. It took me a long time to figure out the exact numbers and tweaks for this, then some more time to figure out the block layers (grass on the top, then a layer of dirt and then stone).

This generation produces very cool results.

![3d noise 1](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/3dNoise1.png)
![3d noise 2](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/3dNoise2.png)

## Enviroment

I have added sky color and a fog. This introduces a bit of depth to the world and makes it look nicer.

![fog](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/fog.png)

## Multithreading

Instead of a few worker threads that manage the chunks, current setup is like this: 1 thread that is in charge of allocating new chunks, 2 threads that generate the chunks and 4 threads that build the chunk geometry. The system uses a few priority lists to handle the chunks that are closer to the camera first. Chunks are allocated and deallocated as the camera moves around the world.

## Performance

Performance has been improved. The builder thread caches which blocks are full when building a chunk, which results in fewer hits to the `Dictionary.ContainsKey`.

## What next

The terrain generation is very cool now. There's one more thing to add to the system, and that is to load the block types from a configuration file. I would also like to allow different textures for sides of a block, that would need something like a block registry.

Lighting is something I wanted for a long time but have been putting on hold while I finish the systems. These are now kind of done and lighting would really add to the world. I am deciding how am I gonna handle the lighting. There are several options, including storing the light value in blocks, or using something like deferred shading. I thing I'm gonna try the latter, because I have never tried that and this project is mainly for learning and having fun.