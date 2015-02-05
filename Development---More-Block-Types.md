So far, out world is all green.

![green world](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/greenWorld2.png)

## More blocks

Let's use 2 more block types. Green will be grass, which will be only on the top. Then where will be dirt, which will be 4-6 blocks in the ground. Below that will be stone.

First thing first, we need to add block type to block structure:

```cs
public struct Block {

  public enum Type {
    Grass,
    Dirt,
    Stone
  }

  public Block(Type type) {
    BlockType = type;
  }

  public Type BlockType;

  public static float Size = 2f;

}
```

Then we need to add 1 float to the buffer, which will be the type id:

```cs
float[] frontVertices = {
                        x, y, z+Block.Size,                       0f, 0f, 1f, (float)block.Value.BlockType,
                        x+Block.Size, y, z+Block.Size,            0f, 0f, 1f, (float)block.Value.BlockType,
                        x+Block.Size, y+Block.Size, z+Block.Size, 0f, 0f, 1f, (float)block.Value.BlockType,
                        x, y+Block.Size, z+Block.Size,            0f, 0f, 1f, (float)block.Value.BlockType
                      };
```

And correctly bind the buffers:

```cs
ShaderProgram.Current.Attribute("inPosition", 3, sizeof(float) * 7, 0);
ShaderProgram.Current.Attribute("inNormal", 3, sizeof(float) * 7, sizeof(float) * 3);
ShaderProgram.Current.Attribute("inType", 1, sizeof(float) * 7, sizeof(float) * 6);
```

Finally, the shaders:

```glsl
#version 440

in vec3 inPosition;
in vec3 inNormal;
in float inType;

uniform mat4 Model;
uniform mat4 View;
uniform mat4 Projection;

out vec3 Normal;
out float Type;

void main() {
  gl_Position = Projection * View * Model * vec4(inPosition, 1.0);

  Normal = inNormal;
  Type = inType;
}
```

```glsl
#version 440

in vec3 Normal;
in float Type;

out vec4 outColor;

void main() {
  vec3 grass = vec3(0.2, 0.7, 0.2);
  vec3 dirt = vec3(0.4, 0.2, 0.0);
  vec3 stone = vec3(0.4, 0.4, 0.4);

  vec3 color = stone;
  if (abs(Type - 1.0) < 0.01)
    color = grass;
  if (abs(Type - 2.0) < 0.01)
    color = dirt;

  float light = 0.5 + Normal.x * 0.1 + Normal.y * 0.4 + Normal.z * 0.05;

  outColor = vec4(color * light, 1.0);
}
```

This will generate the world of stone. Let's add the layers:

```cs
if (y < localHeight) {
  Block.Type type = Block.Type.Stone;

  if (y > localHeight - 1)
    type = Block.Type.Grass;

  else if (y > localHeight - Random.Range(4, 6))
    type = Block.Type.Dirt;

  chunk.Blocks.Add(new Vector3i(x, y, z), new Block(type));
}
```

![layers](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/layers.png)

## Caves

To better see different block types, let's add caves to our world.

My first try was to use one Simplex noise. There was a cave when the noise value was below 0.2. This, however, produces unrealistic, round caves, which rarely connected.

Then I found [this article](http://ephenationopengl.blogspot.sk/2012/05/making-caves-from-simplex-noise.html). It explains how to use 2 noises to create caves. Using this, we get some quite good looking caves:

```cs
float noiseCave1 = Random.Simplex((offset1 + x + chunk.Position.X * Chunk.Size) * caveNoiseFrequency,
  (offset1 + y + chunk.Position.Y * Chunk.Size) * caveNoiseFrequency,
  (offset1 + z + chunk.Position.Z * Chunk.Size) * caveNoiseFrequency, 4, 0f, 1f);

float noiseCave2 = Random.Simplex((offset2 + x + chunk.Position.X * Chunk.Size) * caveNoiseFrequency,
  (offset2 + y + chunk.Position.Y * Chunk.Size) * caveNoiseFrequency,
  (offset2 + z + chunk.Position.Z * Chunk.Size) * caveNoiseFrequency, 4, 0f, 1f);

bool cave = ((noiseCave1 > 0.55 && noiseCave1 < 0.6) && (noiseCave2 > 0.5 && noiseCave2 < 0.6));

if (y < localHeight && !cave) {
  // place a block
```

![caves](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/caves.png)

***

I've decided to switch to library `libnoise`. This library has many more noise types. The heightmap generation then looks like this:

```cs
float noiseHeight = (float)perlin.GetValue(
  (x + chunk.Position.X * Chunk.Size), 0f,
  (z + chunk.Position.Z * Chunk.Size)) * height * Chunk.Size / 3f + height * Chunk.Size / 2;
```

And the caves:

```cs
float cave = (float)ridged.GetValue(
  (x + chunk.Position.X * Chunk.Size),
  (y + chunk.Position.Y * Chunk.Size),
  (z + chunk.Position.Z * Chunk.Size));

if (cave > 0.8f)
  continue;
```

![better noise](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/betterNoise.png)

***

Final commit: [951fa36](https://github.com/chuckeles/Blockland/commit/951fa36cf77d7f08f0b74ee44daad1dc25265b3f).