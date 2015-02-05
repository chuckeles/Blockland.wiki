Currently it takes more than 15 seconds to generate all the chunks. This is all done in the main thread, so it blocks rendering, events and everything while it's generating the chunks. We need to solve that.

First we'll create a class to manage all the chunks:

```cs
public class World {
}
```

The `World` will have a list (dictionary) of all the chunks, it will handle the chunk generation and building and after that, it will create `GameObject`s and pass them to the state. On the other side, `Chunk` will only store blocks and geometry, it won't handle the generation and building. It will also have a state in which it currently is. This can be `Empty`, `Generated`, `Ready` and `Dirty`.


```cs
public class Chunk
  : Component {

  public enum State {
    Empty,
    Generated,
    Ready,
    Dirty
  }

  public Chunk(int x, int y, int z)
    : base("Chunk") {
    mPosition = new Vector3i(x, y, z);
  }

  public static int Size = 16;
  public Dictionary<Vector3i, Block> Blocks = new Dictionary<Vector3i, Block>();
  public State CurrentState = State.Empty;

  private Vector3i mPosition;
  private ArrayObject mArrayObject = new ArrayObject();
  private BufferObject mVertices = new BufferObject(BufferObject.Type.Vertex);
  private BufferObject mElements = new BufferObject(BufferObject.Type.Element);

}
```

```cs
public class World {

  public void Create(int size, int height) {
    mHeight = height;

    // create chunks
    for (int x = -(size - 1) / 2; x <= size / 2; ++x)
      for (int z = -(size - 1) / 2; z <= size / 2; ++z)
        for (int y = -(size - 1) / 2; y <= size / 2; ++y)
          mChunks.Add(new Vector3i(x, y, z), new Chunk(x, y, z));

    // generate chunks
    for (int x = -(size - 1) / 2; x <= size / 2; ++x)
      for (int z = -(size - 1) / 2; z <= size / 2; ++z)
        for (int y = -(size - 1) / 2; y <= size / 2; ++y) {
          Chunk chunk;
          mChunks.TryGetValue(new Vector3i(x, y, z), out chunk);
          GenerateChunk(chunk);
        }

    // build chunks
    for (int x = -(size - 1) / 2; x <= size / 2; ++x)
      for (int z = -(size - 1) / 2; z <= size / 2; ++z)
        for (int y = -(size - 1) / 2; y <= size / 2; ++y) {
          Chunk chunk;
          mChunks.TryGetValue(new Vector3i(x, y, z), out chunk);
          BuildChunk(chunk);
        }

    // create game objects
    for (int x = -(size - 1) / 2; x <= size / 2; ++x)
      for (int z = -(size - 1) / 2; z <= size / 2; ++z)
        for (int y = -(size - 1) / 2; y <= size / 2; ++y) {
          Chunk chunk;
          mChunks.TryGetValue(new Vector3i(x, y, z), out chunk);

          GameObject gameObject = new GameObject();
          gameObject.AddComponent(new Transform(x * Chunk.Size * Block.Size, y * Chunk.Size * Block.Size, z * Chunk.Size * Block.Size));
          gameObject.AddComponent(chunk);

          mReadyChunks.Enqueue(gameObject);
        }
  }

  public void Update() {
    while (mReadyChunks.Count > 0)
      State.Current.AddGameObject(mReadyChunks.Dequeue());
  }

  public void GenerateChunk(Chunk chunk) {
    // generates chunk
  }

  public void BuildChunk(Chunk chunk) {
    // builds chunk
  }

  private Dictionary<Vector3i, Chunk> mChunks = new Dictionary<Vector3i, Chunk>();
  private Queue<GameObject> mReadyChunks = new Queue<GameObject>();
  private int mHeight;

}
```

We have basically moved all the chunk handling to the `World` so it can later be multi-threaded. This code works well, but we have an opportunity here:

![chunks with sides](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/chunksWithSides.png)

Chunks generate their sides even when there's another chunk that obscures them. This creates a lot of unnecessary geometry we can get rid of and increase performance.

Basically, when generating the side, we not only check for neighbor blocks but also neighbor chunks and their blocks.

First, we move to conditions for the block sides to one place:

```cs
foreach (var block in chunk.Blocks) {
  // position
  float x = (block.Key.X - Chunk.Size / 2) * Block.Size;
  float y = (block.Key.Y - Chunk.Size / 2) * Block.Size;
  float z = (block.Key.Z - Chunk.Size / 2) * Block.Size;

  // sides
  bool front = !chunk.Blocks.ContainsKey(new Vector3i(block.Key.X, block.Key.Y, block.Key.Z + 1));
  bool back = !chunk.Blocks.ContainsKey(new Vector3i(block.Key.X, block.Key.Y, block.Key.Z - 1));
  bool right = !chunk.Blocks.ContainsKey(new Vector3i(block.Key.X + 1, block.Key.Y, block.Key.Z));
  bool left = !chunk.Blocks.ContainsKey(new Vector3i(block.Key.X - 1, block.Key.Y, block.Key.Z));
  bool top = !chunk.Blocks.ContainsKey(new Vector3i(block.Key.X, block.Key.Y + 1, block.Key.Z));
  bool bottom = !chunk.Blocks.ContainsKey(new Vector3i(block.Key.X, block.Key.Y - 1, block.Key.Z));

  if (front)
    // generate front side

  // ...
```

Now, let's also check for neighbor chunks:

```cs
Chunk chunkFront;
mChunks.TryGetValue(new Vector3i(chunk.Position.X, chunk.Position.Y, chunk.Position.Z + 1), out chunkFront);
Chunk chunkBack;
mChunks.TryGetValue(new Vector3i(chunk.Position.X, chunk.Position.Y, chunk.Position.Z - 1), out chunkBack);
Chunk chunkRight;
mChunks.TryGetValue(new Vector3i(chunk.Position.X + 1, chunk.Position.Y, chunk.Position.Z), out chunkRight);
Chunk chunkLeft;
mChunks.TryGetValue(new Vector3i(chunk.Position.X - 1, chunk.Position.Y, chunk.Position.Z), out chunkLeft);
Chunk chunkTop;
mChunks.TryGetValue(new Vector3i(chunk.Position.X, chunk.Position.Y + 1, chunk.Position.Z), out chunkTop);
Chunk chunkBottom;
mChunks.TryGetValue(new Vector3i(chunk.Position.X, chunk.Position.Y - 1, chunk.Position.Z), out chunkBottom);
```

For each block, if it is on the chunk boundary, we also check neighbor chunk and it's blocks:

```cs
if (block.Key.Z == Chunk.Size - 1) {
  if (chunkFront != null && chunkFront.Blocks.ContainsKey(new Vector3i(block.Key.X, block.Key.Y, 0)))
    front = false;
}
// same for other sides
```

Now if we move inside chunks, they don't generate any sides, which gives us better performance.

![chunks without sides](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/chunksWithoutSides.png)

Lastly, I changed the chunk checking to:

```cs
if (block.Key.Z == Chunk.Size - 1) {
  if (chunkFront != null) {
    if (chunkFront.Blocks.ContainsKey(new Vector3i(block.Key.X, block.Key.Y, 0)))
      front = false;
  }
  else
    front = false;
}
```

So now it doesn't create even the world boundaries.

Then we change the block color and world size:

![green world](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/greenWorld.png)

## Threading

Now to the actual performance. We will spawn a worker thread which will generate, build and create chunks, while the main thread can continue rendering.

Let's create a new static method `Worker` and also make `Generate` and `Build` static as well.

```cs
public static void Worker() {
}

public static void GenerateChunk(Chunk chunk, int height) {
  // ...

public static void BuildChunk(Chunk chunk, Dictionary<Vector3i, Chunk> chunks) {
  // ...
```

_Note: We have to pass height and chunks dictionary._

Then in `Create`, instead of generating and building, we'll just spawn a thread:

```cs
Thread worker = new Thread(Worker);
worker.Start();
```

The plan is like this: We'll create a queue of chunks that need to be processed. This are all the chunks that are not `Ready`. The worker will than take chunks from this queue and process them, one by one.

Before I forget, we have to change the `Update` method to synchronize the queue it's using:

```cs
public void Update() {
  lock (mReadyChunks) {
    while (mReadyChunks.Count > 0)
      State.Current.AddGameObject(mReadyChunks.Dequeue());
  }
}
```

***

The worker function will cycle while there's a state:

```cs
public static void Worker() {
  while (!Interlocked.Equals(State.Current, null)) {

  }
}
```

Now, because this is a static method, we need to pass the world object somehow.

```cs
Thread worker = new Thread(Worker);
worker.Start(this);
```

```cs
public static void Worker(object parameter) {
  World world = parameter as World;

  while (!Interlocked.Equals(State.Current, null)) {

  }
}
```

Inside, we'll pick a chunk to be processed and decide what to do with it:

```cs
Chunk chunk;

lock (world.mChunksToProcess) {
  if (world.mChunksToProcess.Count > 0)
    chunk = world.mChunksToProcess.Dequeue();
  else
    continue;
}

// what to do
switch (chunk.CurrentState) {
  case Chunk.State.Empty:
    // generate
    GenerateChunk(chunk, world.mHeight);

    // put to queue for processing
    lock (world.mChunksToProcess) {
      world.mChunksToProcess.Enqueue(chunk);
    }

    break;

  case Chunk.State.Generated:
    // build
    BuildChunk(chunk, world.mChunks);

    // create game object
    GameObject chunkObject = new GameObject();

    chunkObject.AddComponent(new Transform(chunk.Position.X * Chunk.Size * Block.Size, chunk.Position.Y * Chunk.Size * Block.Size, chunk.Position.Z * Chunk.Size * Block.Size));
    chunkObject.AddComponent(chunk);

    lock (world.mReadyChunks) {
      world.mReadyChunks.Enqueue(chunkObject);
    }

    break;
}
```

If we run this code, it crashes soon after. That is because `BuildChunk` tries to build the buffer object without a context.

I tried to fix this by creating a context in the thread (see [50c9782](https://github.com/chuckeles/Blockland/commit/50c9782415e0c5d0486c6ca3789f1e86e9d8f932)), but I couldn't solve the problem.

![fail](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/threadFail.png)

Looks like we'll have to do it the simple way. We will only create float array in the thread and copy it to the buffer object in the `Update` method in the main thread. This will hopefully work.

Let's create a new structure that will hold information about chunk to build:

```cs
public struct ChunkToBuild {
  public Chunk Chunk;
  public float[] Vertices;
  public uint[] Elements;

  public ChunkToBuild(Chunk chunk, float[] vertices, uint[] elements) {
    Chunk = chunk;
    Vertices = vertices;
    Elements = elements;
  }
}
```

Then we add a queue of chunks to build:

```cs
private Queue<ChunkToBuild> mChunksToBuild = new Queue<ChunkToBuild>();
```

The `Build` method will not copy the data to the buffer, but instead add the chunk to this list:

```cs
lock (buildQueue) {
  buildQueue.Enqueue(new ChunkToBuild(chunk, vertices, elements));
}
```

Then, in the `Update` method (which is in the main thread), we'll copy the data and make a game object:

```cs
lock (mChunksToBuild) {
  if (mChunksToBuild.Count > 0) {
    ChunkToBuild buildInfo = mChunksToBuild.Dequeue();
    Chunk chunk = buildInfo.Chunk;

    // copy data to buffer
    chunk.ArrayObject.Bind();
    chunk.Vertices.CopyData(buildInfo.Vertices, true);
    chunk.Elements.CopyData(buildInfo.Elements, true);

    ShaderProgram.Current.Attribute("inPosition", 3, sizeof(float) * 6, 0);
    ShaderProgram.Current.Attribute("inNormal", 3, sizeof(float) * 6, sizeof(float) * 3);

    // create game object
    GameObject chunkObject = new GameObject();

    chunkObject.AddComponent(new Transform(chunk.Position.X * Chunk.Size * Block.Size, chunk.Position.Y * Chunk.Size * Block.Size, chunk.Position.Z * Chunk.Size * Block.Size));
    chunkObject.AddComponent(chunk);

    State.Current.AddGameObject(chunkObject);
  }
}
```

_Note: see [c08f229](https://github.com/chuckeles/Blockland/commit/c08f229e19192af7ebe6e263d766122f44da1ed9)._

This... surprisingly works!

![spawning chunks](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/spawningChunks.png)

***

Final commit: [09d31ad](https://github.com/chuckeles/Blockland/commit/09d31ade556887aa41009644d80ce7dd4552f776)