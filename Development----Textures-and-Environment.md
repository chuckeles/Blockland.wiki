It's time to add some textures to the blocks.

![grass](https://raw.githubusercontent.com/chuckeles/Blockland/master/textures/grass.png)
![dirt](https://raw.githubusercontent.com/chuckeles/Blockland/master/textures/dirt.png)
![stone](https://raw.githubusercontent.com/chuckeles/Blockland/master/textures/stone.png)

## A Texture

Let's start with a single texture. We'll need texture coordinates. We will put them in the buffer instead of the block type:

```cs
float[] frontVertices = {
                        x, y, z+Block.Size,                       0f, 0f, 1f, 0f, 0f,
                        x+Block.Size, y, z+Block.Size,            0f, 0f, 1f, 1f, 0f,
                        x+Block.Size, y+Block.Size, z+Block.Size, 0f, 0f, 1f, 1f, 1f,
                        x, y+Block.Size, z+Block.Size,            0f, 0f, 1f, 0f, 1f
                      };
```

```cs
ShaderProgram.Current.Attribute("inPosition", 3, 8, 0);
ShaderProgram.Current.Attribute("inNormal", 3, 8, 3);
ShaderProgram.Current.Attribute("inTexCoord", 2, 8, 6);
```

Now we just have to load and upload a texture. For that, we need to load the texture from the disk. For that, we'll use the `Bitmap` class from `System.Drawing`.

```cs
Bitmap bitmap = new Bitmap(fileName);
BitmapData data = bitmap.LockBits(new Rectangle(0, 0, bitmap.Width, bitmap.Height), ImageLockMode.ReadOnly, System.Drawing.Imaging.PixelFormat.Format32bppArgb);

mId = GL.GenTexture();
GL.BindTexture(TextureTarget.Texture2D, mId);
GL.TexImage2D(TextureTarget.Texture2D, 0, PixelInternalFormat.Rgba, data.Width, data.Height, 0, OpenTK.Graphics.OpenGL4.PixelFormat.Bgra, PixelType.UnsignedByte, data.Scan0);

bitmap.UnlockBits(data);
```

Almost there! The texture is automatically bound to a uniform of sampler2D. So we just need to modify the fragment shader:

```glsl
in vec3 Normal;
in vec2 TexCoord;

uniform sampler2D Texture;

out vec4 outColor;

void main() {
  float light = 0.5 + Normal.x * 0.1 + Normal.y * 0.4 + Normal.z * 0.05;

  outColor = texture(Texture, TexCoord) * vec4(light, light, light, 1.0);
}
```

![first texture](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/firstTexture.png)

## Array Texture

To handle array textures, I have added a new resource type, `ArrayTexture`. The most important bits of code are creation and loading:

```cs
public void Create(int width, int height, int layers) {
  mId = GL.GenTexture();

  GL.BindTexture(TextureTarget.Texture2DArray, mId);
  GL.TexStorage3D(TextureTarget3d.Texture2DArray, 1, SizedInternalFormat.Rgba8, width, height, layers);

  GL.TexParameter(TextureTarget.Texture2DArray, TextureParameterName.TextureWrapS, (int)TextureWrapMode.Repeat);
  GL.TexParameter(TextureTarget.Texture2DArray, TextureParameterName.TextureWrapT, (int)TextureWrapMode.Repeat);

  GL.TexParameter(TextureTarget.Texture2DArray, TextureParameterName.TextureMinFilter, (int)TextureMinFilter.Nearest);
  GL.TexParameter(TextureTarget.Texture2DArray, TextureParameterName.TextureMagFilter, (int)TextureMagFilter.Nearest);
}
```

```cs
public void Load(string fileName, int layer, bool bind = false) {
  if (bind)
    Bind();

  if (!File.Exists(fileName))
    throw new FileNotFoundException("Source file doesn't exist");

  Bitmap bitmap = new Bitmap(fileName);
  BitmapData data = bitmap.LockBits(new Rectangle(0, 0, bitmap.Width, bitmap.Height), ImageLockMode.ReadOnly, System.Drawing.Imaging.PixelFormat.Format32bppArgb);

  GL.TexSubImage3D(TextureTarget.Texture2DArray, 0, 0, 0, layer, data.Width, data.Height, 1, OpenTK.Graphics.OpenGL4.PixelFormat.Bgra, PixelType.UnsignedByte, data.Scan0);

  bitmap.UnlockBits(data);

  ++mLoadedLayers;
}
```

_Node: More information is on the [OpenGL Wiki](https://www.opengl.org/wiki/Array_Texture)._

Then we can load create the array texture like this:

```cs
ArrayTexture blockTexture = new ArrayTexture("BlockTextureArray", 64, 64, 3);
blockTexture.Load("textures/Stone.png");
blockTexture.Load("textures/Dirt.png");
blockTexture.Load("textures/Grass.png");
```

Finally, in the fragment shader we will, for now, just use the second layer (dirt) from the array texture:

```glsl
outColor = texture(Texture, vec3(TexCoord, 1)) * vec4(light, light, light, 1.0);
```

The result is great.

![first array texture](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/firstArrayTexture.png)

## Textures and Block Types

To have different texture for different blocks, we have to use 3D texture coordinates and save the block type in z coordinate.

```cs
float texture = 0f;
switch (block.Value.BlockType) {
  case Block.Type.Grass:
    texture = 2f;
    break;

  case Block.Type.Dirt:
    texture = 1f;
    break;
}
```

```cs
float[] frontVertices = {
                        x, y, z+Block.Size,                       0f, 0f, 1f, 0f, 0f, texture,
                        x+Block.Size, y, z+Block.Size,            0f, 0f, 1f, 1f, 0f, texture,
                        x+Block.Size, y+Block.Size, z+Block.Size, 0f, 0f, 1f, 1f, 1f, texture,
                        x, y+Block.Size, z+Block.Size,            0f, 0f, 1f, 0f, 1f, texture
                      };
```

And modify the shaders a bit:

```glsl
in vec3 inTexCoord;
out vec3 TexCoord;
```

```glsl
in vec3 TexCoord;

outColor = texture(Texture, TexCoord) * vec4(light, light, light, 1.0);
```

![textures 1](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/textures1.png)
![textures 2](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/textures2.png)

Aside from the bad textures (please forgive my artistic skills), the result is awesome! All it needs is just some better lighting.

***

Final commit: [a9a7689](https://github.com/chuckeles/Blockland/commit/a9a76896f6447e0de2196b0ef208443e2719f34c)