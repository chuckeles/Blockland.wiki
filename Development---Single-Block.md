So to start off, I would like to see one block. The camera should be controllable by the player and basically move around.

## One side

For now there is just a square. Let's make it to one side of the block.

```cs
BufferObject element = new BufferObject(BufferObject.Type.Element);
uint[] elementData = {
                       0, 1, 2,
                       0, 2, 3
                     };
element.CopyData(elementData, true);
```

First we create an element buffer object and copy data into it. Then instead of `GL.DrawArrays` we'll use `GL.DrawElements`.

```cs
GL.DrawElements(BeginMode.Triangles, 6, DrawElementsType.UnsignedInt, 0);
```

And it works!

![one side](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/oneSide.png)

## Camera

Before we get into rendering the whole cube, I would like to make the camera. We'll use `GameObject` for that.

```cs
Transform cameraTransform = new Transform();
GameObject camera = new GameObject();
camera.AddComponent(cameraTransform);
camera.AddComponent(new Camera());
```

I have created a simple `Camera` component as well.

```cs
public class Camera
  : Component {

  public Camera()
    : base("Camera") {
  }

  public override void Attached(GameObject gameObject) {
    base.Attached(gameObject);

    gameObject.EnsureTransform();
  }

}
```

However, if we move the camera, nothing happens.

```cs
cameraTransform.Move(.5f, 0f, 0f);
```

![one side](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/oneSide.png)

This is because the vertex shader doesn't yet use the view matrix. Let's fix that.

```glsl
in vec3 inPosition;

uniform mat4 view;
uniform mat4 projection;

void main() {
  gl_Position = projection * view * vec4(inPosition, 1.0);
}
```

Then we have to pass he view matrix in the loop. The view matrix is computed as an inverse to the camera transform.

```cs
Matrix4 view = cameraTransform.Matrix.Inverted();
shader.Uniform("view", ref view);
```

And there we go:

![one side moved](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/oneSideMoved.png)

### Keyboard

Let's move the camera according to the input from the player. For now it will just move on the x and y axis.

```cs
int deltaX = (state[Key.D] ? 1 : 0) - (state[Key.A] ? 1 : 0);
int deltaY = (state[Key.W] ? 1 : 0) - (state[Key.S] ? 1 : 0);

cameraTransform.Move(deltaX * deltaTime * cameraSpeed, deltaY * deltaTime * cameraSpeed, 0f);
```

Notice that I have introduced `deltaTime`, which is easily calculate using built-in `Stopwatch`.

***

## The block

Now it's time to build the whole block, all 6 sides.

First off, we add the rest of the verticies to the buffer:

```cs
float[] vertexData = {
                       -1f, -1f, -10f,
                        1f, -1f, -10f,
                        1f,  1f, -10f,
                       -1f,  1f, -10f,
                        1f, -1f, -11f,
                       -1f, -1f, -11f,
                       -1f,  1f, -11f,
                        1f,  1f, -11f,
                     };
```

Now the elements:

```cs
uint[] elementData = {
                       // front
                       0, 1, 2,
                       0, 2, 3,

                       // back
                       4, 5, 6,
                       4, 6, 7,

                       // right
                       1, 4, 7,
                       1, 7, 2,

                       // left
                       5, 0, 3,
                       5, 3, 6,

                       // top
                       3, 2, 7,
                       3, 7, 6,

                       // bottom
                       1, 0, 5,
                       1, 5, 4
                     };
```