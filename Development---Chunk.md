That one block is cool, but let's get some more on screen.

The way to do this is by using chunks. I will use 16x16x16 chunks (well, just one for now). Apparently that's the way Minecraft handles things. I will use one-dimensional hash-maps for block storage [[1](http://gamedev.stackexchange.com/questions/17050/which-data-structure-should-be-used-to-represent-voxel-terrain)][[2](http://0fps.net/2012/01/14/an-analysis-of-minecraft-like-engines/)].

## The class

Let's first create the class for chunks.

```cs
public class Chunk {

  public Chunk() {

  }

}
```

```cs
Chunk chunk = new Chunk();
```

## Storage

For now, we only need to store if the block is solid. That means that a block is solid if it is in the map, otherwise not.

Let's define block struct, which is currently unnecessary, but will be useful in the future:

```cs
public struct Block {

  public struct Position {
    public int X;
    public int Y;
    public int Z;

    public Position()
      : this(0, 0, 0) { }

    public Position(int x, int y, int z) {
      X = x;
      Y = y;
      Z = z;
    }
  }

}
```

After that, I can use `Dictionary` for storage:

```cs
private Dictionary<Block.Position, Block> mBlocks;
```

For now, lets fill just 3 blocks to test things out later.

```cs
public Chunk() {
  mBlocks = new Dictionary<Block.Position, Block>();

  mBlocks.Add(new Block.Position(0, 0, 0), new Block());
  mBlocks.Add(new Block.Position(7, 7, 7), new Block());
  mBlocks.Add(new Block.Position(15, 15, 15), new Block());
}
```

Let's actually make `Chunk` a component. That way we can attach it to a game object and use `Transform`.

```cs
public class Chunk
  : Component
```

```cs
public Chunk()
  : base("Chunk") {
```

As before, we'll need `ArrayObject` and 2 `BufferObject`s.

```cs
private ArrayObject mArrayObject;
private BufferObject mVertices;
private BufferObject mElements;
```

The `Build` method will build the mesh. For now, let's just use the same technique as building a single cube.

```cs
public void Build(ShaderProgram shader) {
  mArrayObject.Bind();

  ArrayList vertexData = new ArrayList();
  ArrayList elementData = new ArrayList();

  uint count = 0;
  foreach (var block in mBlocks) {
    float x = (block.Key.X - Size / 2) * Block.Size;
    float y = (block.Key.Y - Size / 2) * Block.Size;
    float z = (block.Key.Z - Size / 2) * Block.Size;

    // front

    float[] frontVertices = {
                              x, y, z+Block.Size,                       0f, 0f, 1f,
                              x+Block.Size, y, z+Block.Size,            0f, 0f, 1f,
                              x+Block.Size, y+Block.Size, z+Block.Size, 0f, 0f, 1f,
                              x, y+Block.Size, z+Block.Size,            0f, 0f, 1f
                            };
    vertexData.AddRange(frontVertices);

    uint[] frontElements = {
                              count, count+1, count+2,
                              count, count+2, count+3
                            };

    elementData.AddRange(frontElements);
    count += 4;

    // same for other sides...
  }

  float[] vertices = vertexData.ToArray(typeof(float)) as float[];
  uint[] elements = elementData.ToArray(typeof(uint)) as uint[];

  mVertices.CopyData(vertices, true);
  mElements.CopyData(elements, true);

  shader.Attribute("inPosition", 3, sizeof(float) * 6, 0);
  shader.Attribute("inNormal", 3, sizeof(float) * 6, sizeof(float) * 3);
}
```

The result is pretty good:

![three blocks](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/threeBlocks.png)

_Note: check out commit [a097212](https://github.com/chuckeles/Blockland/tree/a097212b19e9878b07e6d2e4c6a9a5a71dddd1b0)_

This technique obviously isn't very efficient. When the chunk is filled with more blocks, we draw a lot of triangles that are hidden behind other blocks and can never be seen.

![randomness](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/inefficientRandomness.png)

Fortunately, the fix is very easy:

```cs
// front
if (!mBlocks.ContainsKey(new Block.Position(block.Key.X, block.Key.Y, block.Key.Z + 1))) {
  // ...
}
```

We only create a side if there is no block next to it, which is as simple as checking whether the block is in the list.

I haven't done any measurements, but I know that this helps a lot.

Now, when we increase the randomness chance to 0.995, which basically fills the chunk, we get this:

![fat chunk](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/fatChunk.png)

When we go inside, we can see, that no sides are created inside the chunk.

![fat chunk inside](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/fatChunkInside.png)

***

Final commit: [e77e16f](https://github.com/chuckeles/Blockland/tree/e77e16fa0b06262580161f773baaad6fd8c81a58).