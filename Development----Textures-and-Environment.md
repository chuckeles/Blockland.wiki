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

Now we just have to load and upload a texture.