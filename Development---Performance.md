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

_TODO: Add image - chunks with sides_

Chunks generate their sides event when there's another chunk that obscures them. This creates a lot of unnecessary geometry we can get rid of and increase performance.

Basically, when generating the side, we not only check for neighbor blocks but also neighbor chunks and their blocks.