It's time to add some textures to the blocks.

![grass](https://raw.githubusercontent.com/chuckeles/Blockland/master/textures/grass.png)
![dirt](https://raw.githubusercontent.com/chuckeles/Blockland/master/textures/dirt.png)
![stone](https://raw.githubusercontent.com/chuckeles/Blockland/master/textures/stone.png)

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