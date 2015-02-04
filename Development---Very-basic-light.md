As you recall, right now the block is of uniform blue-ish color, we can't tell, where the edges are.

![blue block](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/blueBlock.png)

There are several solutions to this, but for now, lets create a very basic lighting model by giving each face a slightly different brightness. For that, we need to start using normals. And for that, we can't just use 8 vertices, we need 4 for each face.

Let's first make new buffers:

```cs
float[] vertexData = {
                        // front
                        -1f, -1f,  1f,
                        1f, -1f,  1f,
                        1f,  1f,  1f,
                        -1f,  1f,  1f,

                        // back
                        1f, -1f, -1f,
                        -1f, -1f, -1f,
                        -1f,  1f, -1f,
                        1f,  1f, -1f,

                        // right
                        1f, -1f,  1f,
                        1f, -1f, -1f,
                        1f,  1f, -1f,
                        1f,  1f,  1f,

                        // left
                        -1f, -1f, -1f,
                        -1f, -1f,  1f,
                        -1f,  1f,  1f,
                        -1f,  1f, -1f,

                        // top
                        -1f,  1f,  1f,
                        1f,  1f,  1f,
                        1f,  1f, -1f,
                        -1f,  1f, -1f,

                        // bottom
                        1f, -1f,  1f,
                        -1f, -1f,  1f,
                        -1f, -1f, -1f,
                        1f, -1f, -1f
                      };
```

```cs
uint[] elementData = {
                        // front
                        0, 1, 2,
                        0, 2, 3,

                        // back
                        4, 5, 6,
                        4, 6, 7,

                        // right
                        8, 9, 10,
                        8, 10, 11,

                        // left
                        12, 13, 14,
                        12, 14, 15,

                        // top
                        16, 17, 18,
                        16, 18, 19,

                        // bottom
                        20, 21, 22,
                        20, 22, 23
                      };
```

Now we add the normals:

```cs
float[] vertexData = {
                        // front
                        -1f, -1f,  1f,  0f,  0f,  1f,
                        1f, -1f,  1f,  0f,  0f,  1f,
                        1f,  1f,  1f,  0f,  0f,  1f,
                        -1f,  1f,  1f,  0f,  0f,  1f,

                        // back
                        1f, -1f, -1f,  0f,  0f, -1f,
                        -1f, -1f, -1f,  0f,  0f, -1f,
                        -1f,  1f, -1f,  0f,  0f, -1f,
                        1f,  1f, -1f,  0f,  0f, -1f,

                        // right
                        1f, -1f,  1f,  1f,  0f,  0f,
                        1f, -1f, -1f,  1f,  0f,  0f,
                        1f,  1f, -1f,  1f,  0f,  0f,
                        1f,  1f,  1f,  1f,  0f,  0f,

                        // left
                        -1f, -1f, -1f, -1f,  0f,  0f,
                        -1f, -1f,  1f, -1f,  0f,  0f,
                        -1f,  1f,  1f, -1f,  0f,  0f,
                        -1f,  1f, -1f, -1f,  0f,  0f,

                        // top
                        -1f,  1f,  1f,  0f,  1f,  0f,
                        1f,  1f,  1f,  0f,  1f,  0f,
                        1f,  1f, -1f,  0f,  1f,  0f,
                        -1f,  1f, -1f,  0f,  1f,  0f,

                        // bottom
                        1f, -1f,  1f,  0f, -1f,  0f,
                        -1f, -1f,  1f,  0f, -1f,  0f,
                        -1f, -1f, -1f,  0f, -1f,  0f,
                        1f, -1f, -1f,  0f, -1f,  0f
                      }

vertex.CopyData(vertexData, true);
shader.Attribute("inPosition", 3, sizeof(float) * 6, 0);
shader.Attribute("inNormal", 3, sizeof(float) * 6, sizeof(float) * 3);
```

And update the shaders:

```glsl
in vec3 inPosition;
in vec3 inNormal;

uniform mat4 View;
uniform mat4 Projection;

out vec3 Normal;

void main() {
  gl_Position = Projection * View * vec4(inPosition, 1.0);

  Normal = inNormal;
}
```

```glsl
in vec3 Normal;

out vec4 outColor;

void main() {
  outColor = vec4((Normal + 1) / 2, 1.0);
}
```

For now, we use the normal as an input for color to see if it works. And it does!

![colorful normals](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/colorfulNormals.png)

Now, for the lighting. The light of a side will depend on the y component of the normal. That means that the top side will be the most lit and the bottom will be the darkest.

The fragment shader will look like this:

```glsl
void main() {
  vec3 color = vec3(0.2, 0.6, 1.0);

  float light = 0.75 + Normal.y / 4;

  outColor = vec4(color * light, 1.0);
}
```

_Note: The block color is still hardcoded into the shader._

That leaves us with this.

![basic light](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/basicLight1.png)

Let's take x and z into consideration as well.

```glsl
float light = 0.75 + Normal.x / 8 + Normal.y / 4 + Normal.z / 10;
```

That looks perfect!

![better basic light](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/basicLight2.png)

***

Finish: [341f191](https://github.com/chuckeles/Blockland/tree/341f19181595c86981bb8082718d717e2f8481d4).