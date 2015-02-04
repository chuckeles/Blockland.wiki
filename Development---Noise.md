To smooth the current randomness of the chunk, we are going to use a [Simplex Noise](http://en.wikipedia.org/wiki/Simplex_noise).

Using the [simplexnoise library](https://code.google.com/p/simplexnoise/), it's as easy as changing the block placing to:

```cs
float noiseScale = 10f;

for (int x = 0; x < Size; ++x)
  for (int y = 0; y < Size; ++y)
    for (int z = 0; z < Size; ++z)
      if (Noise.Generate(x / noiseScale, y / noiseScale, z / noiseScale) > 0)
        mBlocks.Add(new Block.Position(x, y, z), new Block());
```

Which looks really cool.

![simplex noise](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/simplexNoise.png)

_Node: I temporarily bumped the size of a chunk to 32._

***

Final: [fa82eed](https://github.com/chuckeles/Blockland/tree/fa82eed0135935c0c9eb44eabad753ffe8c7fa66).