_Before we start, I want to point out that I have created `State` class, which handles the logic. From now on, the main code will be in `StateGame` class._

Is's finally time to start using model matrix. So far everything has been centered on the world origin. But if we want more chunks, they need to be moved.

Let us start by moving the chunk generation to it's own method:

```cs
public void Generate() {
  float noiseScale = 10f;

  for (int x = 0; x < Size; ++x)
    for (int y = 0; y < Size; ++y)
      for (int z = 0; z < Size; ++z)
        if (Noise.Generate(x / noiseScale, y / noiseScale, z / noiseScale) > 0)
          mBlocks.Add(new Block.Position(x, y, z), new Block());
}
```

And then create a chunk in `StateGame.Start`:

```cs
// create chunk
Chunk chunk = new Chunk();
chunk.Generate();
chunk.Build();

// create game object
GameObject chunkObject = new GameObject();
chunkObject.AddComponent(chunk);

AddGameObject(chunkObject);
```

## Second chunk

Now let's create a second chunk.

```cs
// create second chunk
Chunk chunk2 = new Chunk();
chunk2.Generate();
chunk2.Build();

// create game object
GameObject chunkObject2 = new GameObject();
chunkObject2.AddComponent(chunk2);

AddGameObject(chunkObject2);
```

This actually doesn't make a visual difference, because the chunks are identical and on the same place. Let's move the second chunk to the right.

```cs
Transform transform = chunkObject2["Transform"] as Transform;
transform.Move(Block.Size * Chunk.Size, 0f, 0f);
```

We need to create model matrix and upload it to the shader:

```glsl
in vec3 inPosition;
in vec3 inNormal;

uniform mat4 Model;
uniform mat4 View;
uniform mat4 Projection;

out vec3 Normal;

void main() {
  gl_Position = Projection * View * Model * vec4(inPosition, 1.0);

  Normal = inNormal;
}
```

And add the uploading to the `Transform`:

```cs
public override void Attached(GameObject gameObject) {
  base.Attached(gameObject);

  gameObject.OnDraw += UploadModel;
}

private void UploadModel() {
  Matrix4 matrix = Matrix;

  ShaderProgram.Current.Uniform("Model", ref matrix);
}
```

![two same chunks](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/sameChunks.png)

But they look the same! That's because when putting the coordinates to noise function, we only take into consideration the local coordinates. Let's fix that.

```cs
public void Generate(int chunkX, int chunkY, int chunkZ, float noiseScale = 10f) {
  for (int x = 0; x < Size; ++x)
    for (int y = 0; y < Size; ++y)
      for (int z = 0; z < Size; ++z)
        if (Noise.Generate((x + chunkX * Chunk.Size) / noiseScale, (y + chunkY * Chunk.Size) / noiseScale, (z + chunkZ * Chunk.Size) / noiseScale) > 0)
          mBlocks.Add(new Block.Position(x, y, z), new Block());
}
```

Then we just supply the chunk coordinates and we're good to go.

![two chunks](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/twoChunks.png)

## More chunks

Let's create even more chunks!

![threechunks](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/threeChunks.png)

That's 3x3x3 chunks. Decrease the noise scale and we get something like this:

![finer detail](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/finerNoise.png)

The way this could be made even better is by using a gradient along the y axis, multiplied by the noise:

```cs
public void Generate(int chunkX, int chunkY, int chunkZ, float noiseScale = 10f, float noiseScaleHeight = 20f) {
  for (int x = 0; x < Size; ++x)
    for (int y = 0; y < Size; ++y)
      for (int z = 0; z < Size; ++z)
        if (Noise.Generate((x + chunkX * Chunk.Size) / noiseScale, (y + chunkY * Chunk.Size) / noiseScaleHeight, (z + chunkZ * Chunk.Size) / noiseScale) - ((y + chunkY * Chunk.Size - 32) / 16f) > 0)
          mBlocks.Add(new Block.Position(x, y, z), new Block());
}
```

![first terrain](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/firstTerrain.png)

That looks quite promising!

## Performance

Next-up we need to look into the performance, because the terrain above (8x8x4 chunks) takes about 15 seconds to generate event on my quite high-end machine.

***

Final commit: [2acaa93](https://github.com/chuckeles/Blockland/tree/2acaa937c45c7322210237bb8e4896a9ee4a365c).