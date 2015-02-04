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
                        1f, -1f, -12f,
                       -1f, -1f, -12f,
                       -1f,  1f, -12f,
                        1f,  1f, -12f,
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

***

Now that we're at it, let's implement full camera control, using mouse as well. Let's make it so pressing the left mouse button will toggle the mouse control. When it's on, mouse will be hidden, locked and controlling the camera.

Let's start with the mouse locking. We'll need a few variables:

```cs
float cameraSpeed = 10f;
float cameraRotateSpeed = 0.1f;

bool mouseLock = false;
bool mouseLeft = false;
```

Then we can lock the mouse like this:

```cs
MouseState mouseState = Mouse.GetCursorState();

if (mouseState[MouseButton.Left]) {
  if (!mouseLeft)
    mouseLock = !mouseLock;
}
mouseLeft = mouseState[MouseButton.Left];

if (mouseLock)
  Mouse.SetPosition(window.Width / 2, window.Height / 2);
```

Unfortunately, this doesn't work as expected. It's kind of ugly as well. The problem is that the `OpenTK.Input.Mouse` is based on state, not on events, so I had to use the `mouseLeft` for the toggling. Another issue is that `Mouse.SetPosition` expects screen coordinates, not window coordinates.

We're going to solved this by adding a method to the `Window` class:

```cs
public void CenterMouse() {
  Mouse.SetPosition(mWindow.X + mWidth / 2, mWindow.Y + mHeight / 2);
}
```

I also added `CursorVisible`:

```cs
public bool MouseVisible {
  get {
    return mWindow.CursorVisible;
  }
  set {
    mWindow.CursorVisible = value;
  }
}
```

The `NativeWindow` provides mouse events and we need to use to get the mouse movement. So I made it public in `Window`:

```cs
public NativeWindow NativeWindow {
  get {
    return mWindow;
  }
}
```

Finally, after some tweaking, the camera code looks something like this:

```cs
// camera control
float cameraSpeed = 10f;
float cameraRotateSpeed = 0.003f;

bool mouseLock = false;
window.NativeWindow.MouseDown += (object sender, MouseButtonEventArgs e) => {
  if (e.Button == MouseButton.Left) {
    mouseLock = !mouseLock;
    window.MouseVisible = !mouseLock;
  }
};

// previous mouse position
Vector2 mousePrevious = new Vector2(Mouse.GetState().X, Mouse.GetState().Y);

// in LOOP

// move camera
int deltaX = (keyState[Key.D] ? 1 : 0) - (keyState[Key.A] ? 1 : 0);
int deltaY = (keyState[Key.S] ? 1 : 0) - (keyState[Key.W] ? 1 : 0);

cameraTransform.Move(deltaX * deltaTime * cameraSpeed, 0f, deltaY * deltaTime * cameraSpeed);

// rotate camera
if (mouseLock) {
  float mouseDeltaX = mouseState.X - mousePrevious.X;
  float mouseDeltaY = mouseState.Y - mousePrevious.Y;

  cameraTransform.Rotate(Vector3.UnitY, -mouseDeltaX * cameraRotateSpeed, Transform.Space.Global);
  cameraTransform.Rotate(Vector3.UnitX, -mouseDeltaY * cameraRotateSpeed);
}

// center mouse
if (mouseLock)
  window.CenterMouse();

// reset mouse
mousePrevious.X = mouseState.X;
mousePrevious.Y = mouseState.Y;
```

This allows us to freely move and examine the block from any direction.

![blue block](https://raw.githubusercontent.com/chuckeles/Blockland/master/development/blueBlock.png)

There's no doubt that all this code will eventually be moved to it's own component, but for now, this will do.

***

Final version: [f9d1f1b](https://github.com/chuckeles/Blockland/tree/f9d1f1bf63313f14b6333ba36e8f7f51673cfdd6).