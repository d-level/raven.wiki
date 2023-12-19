# Raven API documentation

## Introduction

Raven is a JavaScript high-level graphics library for creating GUIs on the web with the [WebGL API](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API). This paper is the documentation reference of the library's API, and contains guides to help learn its main concepts.

## Accessibility

### Browser compatibility

Raven uses some features that may not be fully supported on certain browsers:

| API | Compatibility table |
| --- | --- |
| WebGL2 | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API#browser_compatibility) ∙ [caniuse](https://caniuse.com/webgl2) |
| OffscreenCanvas | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas#browser_compatibility) ∙ [caniuse](https://caniuse.com/offscreencanvas) |
| ResizeObserver | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver#browser_compatibility) ∙ [caniuse](https://caniuse.com/resizeobserver) |

### Usage in frameworks

Raven has been written with vanilla JavaScript and is designed to work as a standalone linrary, therefore its compatibility within web frameworks has not been tested. However, one web page can host multiple Raven application instances.

## Installation

You can try out Raven by adding it as a [submodule](https://git-scm.com/docs/git-submodule) in your Git repository. Example with the GitHub SSH link:
```sh
$ git submodule add git@github.com:matteokeole/raven -b stable raven
$ git submodule update --init --recursive
```

Because of the use of the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) and [ES6 modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules), a local web server is required.

## Structure

The Raven API is a combination of 3 smaller APIs: a math API with vector and matrix utilities, a GUI API dedicated to GUI rendering and the core API which brings it all together into a coherent library.

## Core API

### Instance

The instance is the entry point of every Raven application. It stores a list of [Composite](#composite)s and renders them in order to produce the final image.

#### `#instanceRenderer`

An [InstanceRenderer](#instancerenderer) which presents the output to the user. This is the only renderer which must have a DOM canvas.

#### `#composites`

An array of [Composite](#composite)s on which the instance will loop at render time. The draw order is the same as the array order. For example, a scene [Composite](#composite) should be located before a GUI [Composite](#composite).

#### `#compositeCount`

An integer that keeps track of the number of [Composite](#composite)s in the instance, mainly to serve as cache.

#### `#resizeObserver`

A [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) that listens to resize events and propagates them on the instance and its [Composite](#composite)s.

#### `#pointer`

A [Vector2](#vector2) that keeps track of the current pointer position. This is used by mouse events such as [MouseDownEvent](#mousedownevent) and [MouseMoveEvent](#mousemoveevent).

#### `#parameters`

A map of customizable parameter values. The following parameters are required by the instance when setting it up:
- `current_scale`: the GUI scale multiplier
- `font_path`: the font directory path, ending with a `/`
- `shader_path`: the shader directory path, ending with a `/`
- `texture_path`: the texture directory path, ending with a `/`
- `resize_delay`: the debounce delay in milliseconds to trigger a resize event

#### `#framesPerSecond`

The number of frames per second, defaulting to 60. This indicates to the instance how many times to trigger a render. Note that this doesn't affect [Composite](#composites)s, in which renders are manually triggered.

#### `#frameIndex`

The index of the current frame since the start of the loop. [Component](#component)s can use it for frame-timed animations.

#### `#frameInterval`

The theoretical interval between frames, in milliseconds. The frame interval $i$ for a FPS of 60 is calculated as follows:

$i = {1000 \over 60} \approx 16.67$

#### `#timeSinceLastFrame`

A number that keeps track of the elapsed time, in milliseconds, since the last frame.

#### `#animationFrameRequestId`

The ID of the current [animation frame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame).

#### `#resizeTimeoutId`

The ID of the current resize [timeout](https://developer.mozilla.org/en-US/docs/Web/API/setTimeout).

#### `#isRunning`

A boolean used to prevent calling `loop` when the loop is already active. Defaults to `false`.

#### `#currentPressedKeys`

A map storing the currently pressed keys in order to differentiate [KeyPressEvent](#keypressevent)s and [KeyRepeatEvent](#keyrepeatevent)s.

#### `constructor(instanceRenderer)`

The first parameter is the [InstanceRenderer](#instancerenderer) which will output the final image. Note that its canvas doesn't get added to the page automatically.

#### `getRenderer()`

Returns the instance's [InstanceRenderer](#instancerenderer).

#### `getComposites()`

Returns the instance's [Composite](#composite) array.

#### `setComposites(composites)`

Binds the provided [Composite](#composite) array to the instance. **This method should only be called once**, because it effectively cancels the previous calls to `setComposites`.

#### `getResizeObserver()`

Returns the instance's [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver).

#### `setResizeObserver(resizeObserver)`

Binds the provided [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) to the instance.

#### `getParameter(key)`

Returns the parameter associated with the provided key. If no corresponding parameters are found, a [ReferenceError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError) is thrown.

#### `setParameter(key, value)`

Changes the value of the parameter associated with the provided key. If no corresponding parameters are found, a [ReferenceError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError) is thrown. That means that parameters can't be **added** to the map, but this behavior will likely change in favor of either more modular parameters or sub-class members.

#### `getFramesPerSecond()`

Returns the instance's frame per second value.

#### `build()`

Builds the instance:
- creates a [Vector4](#vector4) matching the WebGL [viewport](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/viewport) method parameters. The viewport dimension is taken with [innerWidth](https://developer.mozilla.org/en-US/docs/Web/API/Window/innerWidth) and [innerHeight](https://developer.mozilla.org/en-US/docs/Web/API/Window/innerHeight).
- builds the [InstanceRenderer](#instancerenderer) and the [Composite](#composite)s
- sets the viewport vector to these
- add key and mouse event listeners to the [InstanceRenderer](#instancerenderer)'s canvas
- creates a basic [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) and binds it to the instance.

This method is asynchronous because of the shader fetching in the [Composite](#composite) `build` methods.

#### `loop()`

Starts the frame loop with the defined FPS value. If the loop is already running, an [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) is thrown.

The [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)'s listening is started by this method.

#### `resize(viewport, dpr)`

A method called from the [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver)'s callback, to be extended in sub-classes. It includes a [Vector4](#vector4) containing the new viewport dimensions, and the [devicePixelRatio](https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio) value.

#### `dispose()`

Frees up the memory taken by the instance, its [InstanceRenderer](#instancerenderer) and its [Composite](#composite)s. This results in a call to the [WEBGL_lose_context](https://developer.mozilla.org/en-US/docs/Web/API/WEBGL_lose_context) extension of every context.

#### `#initResizeObserver()`

Initiates the observing of the [InstanceRenderer](#instancerenderer)'s canvas through the [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver).

#### `#loop()`

The [requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame) callback function. Every frame, the instance's `#update` method is called, followed by the [InstanceRenderer](#instancerenderer)'s `render` method. In case of an error within these two calls, the error is dump and the loop is stopped.

#### `#update(frameIndex)`

Calls the `update` method of every animatable [Composite](#composite) with the current frame index value.

#### `#onKeyPressAndRepeat(event)`

Calls either the `onKeyPress` or the `onKeyRepeat` methods of every [Composite](#composite). This is used as the [InstanceRenderer](#instancerenderer)'s canvas *keydown* event listener.

#### `#onKeyRelease(event)`

Calls the `onKeyRelease` method of every [Composite](#composite). This is used as the [InstanceRenderer](#instancerenderer)'s canvas *keyup* event listener.

#### `#onMouseDown(event)`

Calls the `onMouseDown` method of every [Composite](#composite). This is used as the [InstanceRenderer](#instancerenderer)'s canvas *mousedown* event listener.

#### `#onMouseMove(event)`

Updates the pointer position, then calls the `onMouseMove` method of every [Composite](#composite). This is used as the [InstanceRenderer](#instancerenderer)'s canvas *mousemove* event listener.

### WebGLRenderer

#### InstanceRenderer

### Composite

### Camera

#### OrthographicCamera

### Scene

### Queue

#### BucketQueue

### Layer

### Wrapper

#### TextureWrapper

### Loader

#### ShaderLoader

#### TextureLoader

### Error

#### NotImplementedError

#### NoWebGL2Error

#### ShaderCompilationError

## Math API

### Constants

### Vector

#### Vector2

#### Vector3

#### Vector4

### Matrix

#### Matrix3

#### Matrix4

### Utilities

#### clamp

#### intersects

## GUI API

### GUIComposite

### GUIRenderer

### GUIScene

### Component

#### StructuralComponent

#### VisualComponent

### Alignment

### Subcomponent

### Font

#### BitmapFont

#### MonospacedBitmapFont

### Event

#### KeyPressEvent

#### KeyRepeatEvent

#### KeyReleaseEvent

#### MouseDownEvent

#### MouseMoveEvent

## Guides

### Creating an instance

### Handling errors

### Loading colors and textures

### Creating bitmap fonts

### Animating a component

### Using events

## Contributions

## Future plans

### Graphics API

The underlying graphics API will likely be replaced by WebGPU. Here are the main reasons as to why.

#### Cross-platform compatibility

I want the library to run on other platforms than the web and [WebGPU](https://www.w3.org/TR/webgpu) seems like a good solution to me. At the time of writing, there are 2 main implementations of the WebGPU spec ([Dawn](https://dawn.googlesource.com/dawn) and [wgpu](https://wgpu.rs)). Using one of these could enable support for multiple environments, including web thanks to WASM compilation with a tool like [Emscripten](https://emscripten.org). Here is a list of the targeted platforms:

- Windows
- Linux
- Web

#### Performance

By migrating to WebGPU, we'll get new features that WebGL doesn't support such as compute shaders or indirect draw/dispatch calls, as well as a performance boost in at least some cases. The main downside is the code complexity which comes with WebGPU.

### Low-level language

The library's language is being reconsidered. Since the WebGPU implementations can be used in C++ and Rust, these two are very probable choices, with a personal preference for C++.

The code structure will also be refactored with OOP in mind.

### Revisions

- **More complex 2D components.**
	The GUI should not be limited by quads. The reason why components can only be quads is that it makes instanced drawing possible. Using meshes with different geometry will likely need a full rewrite of the GUI renderer.
- **Component clearing and overdraw reduction.**
	To clear a component with the current Composite API, you need to:
	- set the component texture to one that matches the background
	- push the component to the render queue
	- render

	This will effectively create a draw call for only one component, thus not using the advantages of instancing. The clear request should be added in the next render queue like and be executed like a draw request, because that's what it is: a component with a texture that matches the texture below it.

	But there are a few problems with this method. Firstly, if a component gets cleared, the component above it will be at least partially erased as well. Secondly, how to write a new Composite API which will handle this "clear-draw" technique while also being easy to develop with?
- **No more layers and offscreen renderers.**
	Layers could entirely disappear, due to the limit of active WebGL contexts (16). A single web page may not be able to run multiple instances of the library at the same time.

	If layers do get removed, their concept must remain because of its use with event propagation, GUI separation from the scene and post-processing overlays. One solution is to sort the components within a compute shader, where we could also do culling, but this is under consideration.

	Since layers will certainly be removed, their offscreen renderers also will. Not only the limit of active contexts is low, but the OffscreenCanvas API is also not supported everywhere. Like layers, their concept could remain, maybe in the form of framebuffers bound to the instance renderer.
- **Perspective-projected GUIs.**
	I'd like to add support for perspective GUIs, like the Subnautica interface.
- **3D rendering integration.**
	A `Mesh` abstract class could be written to allow extensions for 2D shapes (the existing `Component` class) and 3D shapes.