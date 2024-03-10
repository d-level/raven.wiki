# Introduction

Raven is a high-level JavaScript graphics library for creating GUIs on the web with the [WebGL API](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API). This paper is the documentation reference of the library's API, and contains guides to help learn its main concepts.

# Accessibility

## Browser compatibility

Raven uses some features that may not be fully supported on certain browsers:

| API | Compatibility table |
| --- | --- |
| WebGL2 | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API#browser_compatibility) ∙ [caniuse](https://caniuse.com/webgl2) |
| OffscreenCanvas | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas#browser_compatibility) ∙ [caniuse](https://caniuse.com/offscreencanvas) |
| ResizeObserver | [MDN](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver#browser_compatibility) ∙ [caniuse](https://caniuse.com/resizeobserver) |
| Promise.allSettled | [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled#browser_compatibility) ∙ [caniuse](https://caniuse.com/mdn-javascript_builtins_promise_allsettled) |

## Usage in frameworks

Raven has been written with vanilla JavaScript and is designed to work as a standalone linrary, therefore its compatibility within web frameworks has not been tested.

However, one web page can host multiple Raven instances.

# Installation

You can try out Raven by adding it as a [submodule](https://git-scm.com/docs/git-submodule) in your Git repository:
```sh
$ git submodule add git@github.com:matteokeole/raven
$ git submodule update --init --recursive
```

Because of the use of the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) and [ES6 modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules), a local web server is required.

# Structure

The Raven API is a combination of 3 smaller APIs:
- a math API with vector and matrix utilities;
- a GUI API dedicated to GUI rendering;
- the core API which brings it all together into a coherent library.

# Core API

## Instance

The instance is the entry point of every Raven application. It stores a list of [composites](#composite) and renders them in order to produce the final image.

### `#renderer`

An [instance renderer](#instancerenderer) which presents the output to the user.

This is the only renderer which must have a DOM canvas.

### `#composites`

An array of [composites](#composite) on which the instance will loop at render time.

The draw order is the same as the array order. For example, a scene composite should be located before a [GUI composite](#composite).

### `#compositeCount`

An integer that keeps track of the number of [composites](#composite) in the instance, mainly to serve as cache.

### `#resizeObserver`

A [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) that listens to resize events and propagates them on the instance and its [composites](#composites).

### `#pointer`

A [Vector2](#vector2) that keeps track of the current pointer position. This is used by mouse events such as [MouseDownEvent](#mousedownevent) and [MouseMoveEvent](#mousemoveevent).

### `#parameters`

A map of customizable parameter values. The following parameters are required by the instance when setting it up:
- `current_scale`: The GUI scale multiplier. Defaults to 1.
- `root_path`: The Raven submodule path, ending with "/". Defaults to "/".
- `font_path`: The font directory path, ending with "/". Defaults to "/".
- `texture_path`: The texture directory path, ending with "/". Defaults to "/".
- `resize_delay`: The debounce delay in milliseconds to trigger a resize event. Defaults to 0.

### `#framesPerSecond`

The number of frames per second, defaulting to 60. This indicates to the instance how many times to trigger a render. Note that this doesn't affect [composites](#composites), in which renders are manually triggered.

### `#frameIndex`

The index of the current frame since the start of the loop. [Components](#component) can use it for frame-timed animations.

### `#frameInterval`

The theoretical interval between frames, in milliseconds. The frame interval $i$ for a FPS of 60 is calculated as follows:

$i = {1000 \over 60} \approx 16.67$

### `#timeSinceLastFrame`

A number that keeps track of the elapsed time, in milliseconds, since the last frame.

### `#animationFrameRequestId`

The ID of the current [animation frame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame#return_value).

### `#resizeTimeoutId`

The ID of the current resize [timeout](https://developer.mozilla.org/en-US/docs/Web/API/setTimeout#return_value).

### `#isRunning`

A boolean used to prevent calling [loop](#loop) when the loop is already active. Defaults to `false`.

### `#currentPressedKeys`

A map storing the currently pressed keys in order to differentiate key [press](#keypressevent) and [repeat](#keyrepeatevent) events.

### `constructor(instanceRenderer)`

Creates an [Instance](#instance) instance. The first parameter is the [instance renderer](#instancerenderer) which will output the final image. Note that its canvas doesn't get added to the page automatically.

### `getRenderer()`

Returns the instance's [renderer](#renderer).

### `getComposites()`

Returns the instance's [composite array](#composites).

### `setComposites(composites)`

Binds the provided [composite](#composite) array to the instance.

### `getResizeObserver()`

Returns the instance's [ResizeObserver](#resizeobserver).

### `setResizeObserver(resizeObserver)`

Binds the provided [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) to the instance.

### `getParameter(key)`

Returns the parameter associated with the provided key.

If no corresponding parameters are found, `undefined` is returned.

### `setParameter(key, value)`

Changes the value of the parameter associated with the provided key.

If no corresponding parameters are found, `undefined` if returned.

> Parameters can only be added to the map through a sub-class constructor, but this behavior will likely change in favor of either more modular parameters or sub-class members.

### `getFramesPerSecond()`

Returns the instance's [frames per second](#framespersecond) value.

### `build()`

This method asynchronously performs the following steps:
1. Builds the instance's [renderer](#renderer).
2. Creates a [Vector4](#vector4) matching the WebGL [viewport](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/viewport) method parameters. The viewport dimension is taken with [innerWidth](https://developer.mozilla.org/en-US/docs/Web/API/Window/innerWidth) and [innerHeight](https://developer.mozilla.org/en-US/docs/Web/API/Window/innerHeight).
3. Sets the viewport vector to the instance's renderer.
4. Builds each [composite](#composite).
5. Sets the viewport vector to each composite.
6. Adds key and mouse event listeners to the instance renderer's canvas.
7. Creates a generic [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) and binds it to the instance.

### `loop()`

Starts the frame loop with the defined FPS value. The [ResizeObserver](#resizeobserver)'s listening is started by this method.

If the loop is already running, an [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) is thrown.

### `resize(viewport, dpr)`

An abstract method called from the [ResizeObserver](#resizeobserver)'s callback. Its arguments include a [Vector4](#vector4) containing the new viewport dimensions, and the [devicePixelRatio](https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio) value.

### `dispose()`

Pauses the loop if it's running, then disposes the instance's [renderer](#renderer) and [composite](#composites) renderers.

### `#initResizeObserver()`

Initiates the observing of the instance's [renderer](#renderer)'s canvas through the bound [ResizeObserver](#resizeobserver).

### `#loop()`

The [requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame) callback function. Every frame, [Instance.update](#updateframeindex) is called, followed by [InstanceRenderer.render](#render).

The loop is stopped if an error happens within these two calls.

### `#update(frameIndex)`

Calls the [update](#updateframeindex-1) method of every animatable [composite](#composite) with the current frame index.

### `#onKeyPressAndRepeat(event)`

Calls either the [onKeyPress](#onkeypressevent) or [onKeyRepeat](#onkeyrepeatevent) method of every [composite](#composite).

This is used as the instance renderer's canvas `keydown` event listener.

### `#onKeyRelease(event)`

Calls the [onKeyRelease](#onkeyreleaseevent-1) method of every [composite](#composite).

This is used as the instance renderer's canvas `keyup` event listener.

### `#onMouseDown(event)`

Calls the [onMouseDown](#onmousedownevent-1) method of every [composite](#composite).

This is used as the instance renderer's canvas `mousedown` event listener.

### `#onMouseMove(event)`

Updates the pointer position, then calls the [onMouseMove](#onmousemoveevent-1) method of every [composite](#composite).

This is used as the instance renderer's canvas `mousemove` event listener.

## WebGLRenderer

A class regrouping GLSL shaders, WebGL textures and a canvas to make general-purpose rendering.

### `MAX_TEXTURE_SIZE`

A static [Vector2](#vector2) representing the maximum size of a texture array sub-rectangle. It is the size given to every texture array created with a [WebGL renderer](#webglrenderer).

By default, `MAX_TEXTURE_SIZE` is set to a $(256, 256)$. It can be overridden in the client-side to allow larger textures:

```js
WebGLRenderer.MAX_TEXTURE_SIZE = new Vector2(512, 512);
```

### `_canvas`

Stores the output canvas in the form of an [HTMLCanvasElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement) or an [OffscreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas) if the renderer is offscreen.

### `_context`

Stores a [WebGL2RenderingContext](https://developer.mozilla.org/en-US/docs/Web/API/WebGL2RenderingContext) obtained via the [canvas](#_canvas).

### `#viewport`

Stores a [Vector4](#vector4) representing the WebGL canvas viewport. The first two elements are the top left coordinates and the last two are the width and height.

### `_programs`

Stores a [WebGLProgram](https://developer.mozilla.org/en-US/docs/Web/API/WebGLProgram) array for allowing multiple shader programs.

### `_attributes`

Stores WebGL vertex attributes in a map, the keys being the attribute names and the values being integers specifying the location of each attribute.

### `_uniforms`

Stores WebGL uniform locations in a map, the keys being the uniform names and the values being [WebGLUniformLocation](https://developer.mozilla.org/en-US/docs/Web/API/WebGLUniformLocation) instances.

### `_buffers`

Stores WebGL buffers in a map, the keys being the buffer names and the values being [WebGLBuffer](https://developer.mozilla.org/en-US/docs/Web/API/WebGLBuffer) instances.

### `_textures`

A map of [texture wrappers](#texturewrapper) uploaded by the client code, the keys being the texture paths. It is automatically filled after calling [createTextureArray](#createtexturearraytextures-generatemipmaps).

Note: **This does NOT store WebGL textures**. Only one [WebGLTexture](https://developer.mozilla.org/en-US/docs/Web/API/WebGLTexture) will be created in the form of a 2D texture array and will hold sub-rectangles corresponding to the loaded images.

### `constructor()`

Creates a [WebGL renderer](#webglrenderer) instance.

### `getCanvas()`

Returns the renderer's [canvas](#_canvas).

### `getViewport()`

Returns the renderer's [viewport](#viewport).

### `setViewport(viewport)`

Replaces the viewport with the [Vector4](#vector4) parameter, and updates the canvas dimensions and the context viewport.

### `getTextures()`

Returns the renderer's [texture map](#_textures).

### `getTexture(name)`

Returns a texture from the renderer's [texture map](#_textures), identified by its name string.

If no corresponding texture is found, a [ReferenceError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError) is thrown.

### `build(shaderPath)`

Initializes the renderer. The `shaderPath` parameter is a string equal to the instance's `root_path` [parameter](#parameters).

This method is abstract and asynchronous.

### `_createProgram(vertexShaderSource, fragmentShaderSource)`

Utility method to synchronously create a [WebGLProgram](https://developer.mozilla.org/en-US/docs/Web/API/WebGLProgram) from shader source strings. The resulting program is only returned and not added to the renderer's [program array](#_programs).

If the compilation fails, a [ShaderCompilationError](#shadercompilationerror) is thrown.

### `createTextureArray(textures, generateMipmaps)`

Creates a WebGL texture array and fills it with the texture list (loaded by a [texture loader](#textureloader)) provided through the `textures` parameter.

If the `generateMipmaps` flag is true, mipmaps will be generated for the texture array. Otherwise, a linear filtering is used.

If a texture's size exceed [MAX_TEXTURE_SIZE](#max_texture_size), a [RangeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RangeError) is thrown.

### `render(scene)`

Renders a frame using the scene data provided through the untyped `scene` parameter. This method is abstract and must be implemented in sub-classes.

### `resize(viewport, projection)`

Replaces the [viewport](#viewport) by the `viewport` [Vector4](#vector4) parameter. The additionnal `projection` [Matrix3](#matrix3) parameter can be used when overridding this method.

### `clear()`

Clears the context's color and depth buffers.

Since this method clears the whole canvas, it is preferred not to use it when possible and target specific parts of the canvas instead.

### `dispose()`

Frees the resources used by the renderer such as [programs](#_programs), [attributes](#_attributes), [uniforms](#_uniforms), [buffers](#_buffers) and [user textures](#_textures) and triggers a context loss through the [WEBGL_lose_context](https://developer.mozilla.org/en-US/docs/Web/API/WEBGL_lose_context) extension.

Non-offscreen canvases won't be removed from the DOM by calling this method.

### `#createShader(type, source)`

Utility method that creates, compiles and returns a [WebGLShader](https://developer.mozilla.org/en-US/docs/Web/API/WebGLShader).

The `type` parameter is a GLint representing the shader type (`VERTEX_SHADER` or `FRAGMENT_SHADER`) and the `source` parameter is the shader's source code.

### InstanceRenderer

This renderer is meant to be only used as the instance's [DOM renderer](#renderer).

#### `_canvas`

Stores the output canvas in the form of an [HTMLCanvasElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement).

#### `_textures`

A [WebGLTexture](https://developer.mozilla.org/en-US/docs/Web/API/WebGLTexture) array. Each texture is written to by a [composite](#composite).

#### `#compositeCount`

An integer that keeps track of the number of [composites](#composite), mainly to serve as cache.

#### `constructor()`

Creates an [InstanceRenderer](#renderer) instance.

#### `getCanvas()`

Returns the renderer's [canvas](#_canvas-1).

#### `setCompositeCount(compositeCount)`

Replaces the [composite count](#compositecount-1) with the `compositeCount` number parameter.

#### `setShaderPath(shaderPath)`

Replaces the [shader path](#shaderpath) with the `shaderPath` string parameter.

#### `build(shaderPath)`

Initializes the renderer. The `shaderPath` parameter is a string equal to the instance's `root_path` [parameter](#parameters).

This method is asynchronous.

If WebGL2 is not supported, a [NoWebGL2Error](#nowebgl2error) is thrown.

#### `render()`

Renders each [composite](#composite) texture in order, using the `TRIANGLE_FAN` [rendering primitive](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Constants#rendering_primitives).

#### `updateCompositeTexture(index, texture)`

Updates the texture of a [composite](#composite) with the `texture` parameter, generally in the form of a canvas. The `index` parameter is the index of the composite to update.

This method is meant to be called from within the [render](#render-1) method of a [composite](#composite), after the image has been produced.

## Composite

A "layer" of the final image which has its own [WebGLRenderer](#webglrenderer). Not to be mixed up with [layers](#layer), which are more like GUI pages.

### `_renderer`

A [WebGL renderer](#webglrenderer) instance. This renderer should be offscreen and send its canvas's contents to the instance's renderer through [updateCompositeTexture](#updatecompositetextureindex-texture).

### `_scene`

A mutable [scene](#scene) containing various objects to render.

### `#instance`

A reference to the [instance](#instance) in which this composite is bound.

### `#index`

The index of this composite in the instance's [composite array](#composites).

### `#isAnimatable`

A flag determining if this composite contains components that need to be updated on a per-frame basis. For example, the [GUI renderer](#guirenderer) is animatable.

### `constructor({renderer, instance})`

Creates a [Composite](#composite) instance with a fresh [WebGL renderer](#webglrenderer) and a reference to the app's [instance](#instance).

### `getRenderer()`

Returns the composite's [renderer](#_renderer).

### `getInstance()`

Returns the composite's [instance](#instance-1).

### `getIndex()`

Returns the composite's [index](#index).

### `setIndex(index)`

Replaces the [index](#index) with the `index` number parameter.

### `isAnimatable()`

Returns the composite's [isAnimatable](#isanimatable) value.

### `setAnimatable(isAnimatable)`

Replaces the [isAnimatable](#isanimatable) value with the `isAnimatable` boolean parameter.

### `build()`

Initializes the composite.

This method is abstract and asynchronous.

### `update(frameIndex)`

Updates the composite.

The `frameIndex` parameter is a integer representing the current frame index.

This method is abstract.

### `render()`

Renders the composite.

This method is abstract.

### `resize(viewport)`

Resizes the composite with the provided viewport.

This method is abstract.

Note: The [devicePixelRatio](https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio) value is not passed to this method and should already be present in the viewport [Vector4](#vector4).

### `onKeyPress(event)`

An entry point for dispatching [key press events](#keypressevent) through a composite.

The `event` parameter is a [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent).

This method is abstract.

### `onKeyRelease(event)`

An entry point for dispatching [key release events](#keyreleaseevent) through the composite.

The `event` parameter is a [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent).

This method is abstract.

### `onKeyRepeat(event)`

An entry point for dispatching [key repeat events](#keyrepeatevent) through the composite.

The `event` parameter is a [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent).

This method is abstract.

### `onMouseDown(event)`

An entry point for dispatching [mouse down events](#mousedownevent) through the composite.

The `event` parameter is a [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent).

This method is abstract.

### `onMouseMove(event)`

An entry point for dispatching [mouse move events](#mousemoveevent) through the composite.

The `event` parameter is a [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent).

This method is abstract.

## Camera

An abstract camera class for 2D and 3D usage. For now it can only be used with an orthographic projection (see [OrthographicCamera](#orthographiccamera)).

### `#projection`

A [Matrix4](#matrix4) containing the projection data.

### `#position`

A [Vector3](#vector3) containing the current camera's position in 3D space.

### `#rotation`

A [Vector3](#vector3) containing the current camera's rotation.

### `constructor()`

Creates a [Camera](#camera) instance.

### `getProjection()`

Returns the camera's [projection matrix](#projection).

### `setProjection(projection)`

Replaces the camera's [projection matrix](#projection) with the provided `projection` parameter.

### `getPosition()`

Returns the camera's [position vector](#position).

### `setPosition(position)`

Replaces the camera's [position vector](#position) with the provided `position` parameter.

### `getRotation()`

Returns the camera's [rotation vector](#rotation).

### `setRotation(rotation)`

Replaces the camera's [rotation vector](#rotation) with the provided `rotation` parameter.

### `updateProjection()`

Updates the camera's [projection matrix](#projection). The exact steps will differ from each implementation. This method is abstract and must be implemented in a sub-class.

### OrthographicCamera

A [Camera](#camera) with support for orthographic projection.

#### `#viewport`

A [Vector2](#vector2) representing the camera's viewport. The first parameter is the width and the second is the height.

#### `constructor(viewport)`

Creates an [OrthographicCamera](#orthographiccamera) instance. The first parameter is the initial viewport [Vector2](#vector2).

#### `getViewport()`

Returns the camera's [viewport](#viewport-1).

#### `setViewport(viewport)`

Replaces the camera's [viewport](#viewport-1) with the provided `viewport` parameter.

#### `updateProjection`

Updates the camera's [projection matrix](#projection) by creating a new orthographic projection matrix with the current [viewport](#viewport-1).

## Scene

A list of abstract objects to be drawn by a [WebGLRenderer](#webglrenderer).

### `_queue`

An array containing the objects of the scene.

### `constructor()`

Creates a [Scene](#scene) instance.

### `getQueue()`

Returns the scene's [queue](#_queue).

### `isEmpty()`

Returns a `true` if the scene's [queue](#_queue) is empty, `false` otherwise.

### `clear()`

Removes all objects from the scene's [queue](#_queue).

## Stack

A collection of [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) sub-classes working as stacks.

### BucketStack

A stack that keeps track of the insertions of "buckets" to allow popping large batches of elements fastly.

#### `#bucketIndices`

An array containing the insertion indices for each bucket.

#### `#lastBucketLength`

An integer tracking the length of the last bucket, only for internal usage.

#### `constructor()`

Creates a [BucketStack](#bucketstack) instance.

#### `sealBucket()`

Pushes the current stack length in the insertion index array. This marks the closing of the current bucket and the opening of a new one on top of it.

#### `popBucket()`

Removes the elements of the last sealed bucket by setting the stack length to the last bucket insertion index.

If no buckets have been sealed, the method returns silently.

> This can happen when a [BucketStack](#bucketstack) instance is more recent than others, thus having less sealed bucket indices than the other instances.

## Wrapper

A collection of classes for holding additional data on top of an opaque structure such as a WebGL object.

### TextureWrapper

A wrapper around images, mainly for use within a WebGL renderer's [texture map](#_textures).

### `#image`

An [HTMLImageElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement) or [Uint8Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) representing the image data.

### `#viewport`

A [Vector2](#vector2) containing the image's dimensions.

### `#index`

An integer associated with the image for indexing in a texture array.

### `constructor({image, viewport, index})`

Creates a `TextureWrapper` instance with parameters for the [image](#image), [viewport](#viewport-2) and [index](#index-1) read-only members.

### `getImage()`

Returns the wrapper's [image](#image).

### `getViewport()`

Returns the wrapper's [viewport](#viewport-2).

### `getIndex()`

Returns the wrapper's [index](#index-1).

## Loader

A collection of classes for loading and parsing resources asynchronously.

### `_basePath`

A read-only string representing the directory containing the resources to load.

### `constructor(basePath)`

Creates a [Loader](#loader) instance.

The [base path](#_basepath) will be set to the `basePath` string parameter.

### `load(data)`

Asynchronously loads resources.

The `data` parameter can hold additional data for the parsing algorithms, such as a path.

This method is abstract. Implementations can use custom types for the `data` parameter and the return value.

### ShaderLoader

A loader class for fetching WebGL shader code from a text file.

#### `load(path)`

Asynchronously loads and returns the content of the file (decoded as text) as a string.

If the response is not successful, a standard error is thrown.

### TextureLoader

A loader class for fetching colors and textures from a JSON file.

#### `load(path)`

Asynchronously loads a list of textures from a source file. The file must have the JSON format and list the paths to load in an array. Each path is an endpoint starting in the texture directory (see the instance's `texturePath` [parameter](#parameters)).

The textures are loaded in parallel using the [Promise.allSettled](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled) method (which may require a polyfill). Textures which are not found will be skipped.

For each texture, a custom `Image` object is created with the following data:
- `name`: the texture path as specified in the JSON file
- `image`: an [HTMLImageElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement) representing the loaded image
- `viewport`: a [Vector2](#vector2) containing the texture's width and height

The return value is an array of `Image` objects.

If the reponse is not successful, a standard error is thrown.
If a texture cannot be decoded (e.g. is missing), the script continues to the next one.

#### `loadColors(json, viewport)`

Synchronously loads a list of custom `Color` objects into `Image` objects (see [load](#loadpath-1)).

Each `Color` object must have these specified properties:
- `name`: the name used by the future texture
- `value`: an [Uint8Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) describing the color RGBA value with 4 elements (not normalized).

The texture dimensions will be equal to the `viewport` [Vector2](#vector2) parameter. It is advised to provide this parameter with the [WebGLRenderer](#webglrenderer)'s [MAX_TEXTURE_SIZE](#max_texture_size) static value.

The return value is an array of `Image` objects.

## Error

A collection of custom errors.

### NotImplementedError

Indicates that a function or method is not implemented yet.

#### `constructor()`

Creates a [NotImplementedError](#notimplementederror) instance.

### NoWebGL2Error

Indicates that the browser doesn't support WebGL2.

This class stores a DOM node containing the error message in its `node` member.

#### `constructor()`

Creates a [NoWebGL2Error](#nowebgl2error) instance.

### ShaderCompilationError

Indicates that the compilation of a [WebGLShader](https://developer.mozilla.org/en-US/docs/Web/API/WebGLShader) failed.

This class stores a DOM node containing the error message in its `node` member.

#### `constructor()`

Creates a [ShaderCompilationError](#shadercompilationerror) instance.

The shader info log should be passed in the `message` string parameter, and the shader type in the `type` string parameter.

# Math API

## Constants

Exports of cached mathematical constants.

### `PI`

Caches `Math.PI`.

### `SQRT1_2`

Caches `Math.SQRT1_2`.

### `SQRT2`

Caches `Math.SQRT2`.

## Vector

Objects represented in a 2D, 3D or 4D space with a direction and a magnitude.

Vectors extend the [Float32Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Float32Array) interface.

Most of the methods below return the current instance to allow chaining operations.

> The [Vector](#vector) class is abstract and should only be used in the client side for typedefs. For creating and using vectors, please refer to the [Vector2](#vector2), [Vector3](#vector3) and [Vector4](#vector4) classes.

### `constructor(...elements)`

Creates a [Vector](#vector) instance.

The `elements` parameter is an spread number array. Only the first N elements will be used for a N-dimension vector (e.g. the first 3 elements for a [Vector3](#vector3)).

### `constructor(vector)`

Creates a copy of the `vector` [Vector](#vector) parameter. The new instance and the parameter must be of the same type.

### `add(vector)`

Adds the components of the `vector` [Vector](#vector) to this vector.  
The two vectors must have the same type. **This operation alters the current vector.**

### `addScalar(scalar)`

Adds the `scalar` number parameter to each of this vector's components.  
**This operation alters the current vector.**

### `divide(vector)`

Divides the components of the `vector` [Vector](#vector) by that of this vector.  
The two vectors must have the same type. **This operation alters the current vector.**

If at least one component of the `vector` parameter is 0, a [RangeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RangeError) is thrown.

### `divideScalar(scalar)`

Divides each component of this vector by the `scalar` number parameter.  
**This operation alters the current vector.**

If `scalar` is 0, a [RangeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RangeError) is thrown.

### `dot(vector)`

Returns the dot product between this vector and the `vector` [Vector](#vector) parameter.  
The two vectors must have the same type.

### `floor()`

Floors each component of this vector.  
**This operation alters the current vector.**

### `lerp(vector, multiplier)`

Linearly interpolates between this vector and the `vector` [Vector](#vector) parameter, using the `multiplier` number parameter as factor.  
**This operation alters the current vector.**

### `magnitude()`

Returns the length of this vector.

> This method cannot be called `length` because this name is used by the [Float32Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Float32Array) class, which is extended by all vectors.

### `multiply(vector)`

Multiplies the components of the `vector` [Vector](#vector) by that of this vector.  
The two vectors must have the same type. **This operation alters the current vector.**

### `multiplyScalar(scalar)`

Multiplies each component of this vector by the `scalar` number parameter.  
**This operation alters the current vector.**

### `normalize()`

Transforms this vector into an unit vector if its length is not 0.  
**This operation alters the current vector.**

### `subtract(vector)`

Subtracts the components of the `vector` [Vector](#vector) from that of this vector.  
The two vectors must have the same type. **This operation alters the current vector.**

### `subtractScalar(scalar)`

Subtracts the `scalar` number parameter from each component of this vector.  
**This operation alters the current vector.**

### `toString()`

Returns a readable string containing the vector's components, joined with a space.

### Vector2

Object represented in a 2D space with a direction and a magnitude.

This class extends [Vector](#vector) and implements all of its abstract methods.

### Vector3

Object represented in a 3D space with a direction and a magnitude.

This class extends [Vector](#vector) and implements all of its abstract methods.

#### `cross(vector)`

Returns the cross product of this vector and the `vector` [Vector](#vector) parameter.

### Vector4

Object represented in a 4D space with a direction and a magnitude.

This class extends [Vector](#vector) and implements all of its abstract methods.

## Matrix

A set of numbers arranged in rows and columns to form a rectangular array.

Matrices extend the [Float32Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Float32Array) interface.

Most of the methods below return the current instance to allow chaining operations.

> The [Matrix](#matrix) class is abstract and should only be used in the client side for typedefs. For creating and using matrices, please refer to the [Matrix3](#matrix3) and [Matrix4](#matrix4) classes.

### `identity()`

Returns an identity [Matrix](#matrix). The matrix type is that of the underlying class.

This method is a static constructor.

### `orthographic(vector)`

Returns an orthographic [Matrix](#matrix) with the `vector` [Vector](#vector) parameter as viewport. The matrix type is that of the underlying class, and the `vector` type is [Vector2](#vector2) for [Matrix3](#matrix3) and [Vector3](#vector3) for [Matrix4](#matrix4).

This method is a static constructor.

### `translation(vector)`

Returns a [Matrix](#matrix) translated by the `vector` [Vector](#vector) parameter. The matrix type is that of the underlying class, and the `vector` type is [Vector2](#vector2) for [Matrix3](#matrix3) and [Vector3](#vector3) for [Matrix4](#matrix4).

This method is a static constructor.

### `scale(vector)`

Returns a [Matrix](#matrix) scaled by the `vector` [Vector](#vector) parameter. The matrix type is that of the underlying class, and the `vector` type is [Vector2](#vector2) for [Matrix3](#matrix3) and [Vector3](#vector3) for [Matrix4](#matrix4).

This method is a static constructor.

### `constructor(...elements)`

Creates a [Matrix](#matrix) instance.

The `elements` parameter is an spread number array. Only the first N $\times$ N elements will be used for a N-dimension matrix (e.g. the first 9 elements for a [Matrix3](#matrix3)).

### `constructor(matrix)`

Creates copy of the `matrix` [Matrix](#matrix) parameter. The new instance and the parameter must be of the same type.

### `invert()`

Inverts this matrix.

**This operation alters the current matrix.**

### `multiply(matrix)`

Multiply this matrix by the `matrix` [Matrix](#matrix) parameter.

The two matrices must have the same type.

**This operation alters the current matrix.**

### `multiplyScalar(scalar)`

Multiply each component of this matrix by the `scalar` number parameter.

**This operation alters the current matrix.**

### `transpose()`

Transposes this matrix.

**This operation alters the current matrix.**

### Matrix3

A set of 9 numbers arranged in rows and columns to form a 3 $\times$ 3 grid.

This class extends [Matrix](#matrix) and implements all of its abstract methods.

#### `rotation(scalar)`

Returns a [Matrix3](#matrix3) rotated by the `scalar` number parameter (expressed in radians).

This method is a static constructor.

### Matrix4

A set of 16 numbers arranged in rows and columns to form a 4 $\times$ 4 grid.

This class extends [Matrix](#matrix) and implements all of its abstract methods.

#### `lookAt(eye, target, up)`

Returns a "lookAt" [Matrix4](#matrix4) from the provided parameters (all [Vector3](#vector3)s).

This method is a static constructor.

#### `perspective(eye, target, up)`

Returns a perspective projection [Matrix4](#matrix4) from the provided parameters (all numbers).
- `fieldOfView` must be expressed in radians.
- `coordinateSystem` is either -1 for left-handed or 1 for right-handed.
- `bias` can be omitted and defaults to $\pi \over 2$.

This method is a static constructor.

#### `rotation(vector)`

Returns a [Matrix4](#matrix4) rotated by the `vector` [Vector3](#vector3) parameter.

This method is a static constructor.

## Utilities

Functions designed to help with number clamping and basic intersection checking.

### clamp

#### `max(a, b)`

Returns the largest value between `a` and `b`.

#### `min(a, b)`

Returns the smallest value between `a` and `b`.

#### `clamp(n, a, b)`

Returns the clamped value of `n` between `a` and `b`.

#### `lerp(a, b, t)`

Returns a value between `a` and `b`, linearly interpolated with the `t` factor.

### intersects

#### `intersects(point, boxPosition, boxSize)`

Creates a box from the top-left corner `boxPosition` [Vector2](#vector2) and size `boxSize` [Vector2](#vector2), and returns whether the `point` [Vector2](#vector2) is located within this box.

This function can be used for checking if an element is hovered by the mouse cursor.

# GUI API

## GUIComposite

A [composite](#composite) made for displaying graphical user interfaces.

### `#camera`

A [camera](#camera) to project the scene onto the composite.

### `#layerStack`

An array of [layers](#layer) used as a stack for the multiple GUI pages.

### `#rootComponents`

An array of the root [components](#component) currently rendered from the [layer stack](#layerstack).

### `#animatedComponents`

An array of the animatable and currently rendered [visual components](#visualcomponent).

Each frame, the composite calls their [update](#updatecontext-frameindex) method, which determines if the component needs to be re-computed and/or re-rendered.

### `#tree`

An array containing all currently rendered [components](#component). These include all components returned from [Layer.build](#buildcontext) calls.

### `#lastInsertionIndices`

An array containing all layer insertion indices for fast batch popping, similar to a [BucketStack](#bucketstack).

### `#eventListeners`

An object containing event listener callbacks filtered by their [events](#eventt) and stored into a [bucket stack](#bucketstack).

The keys are the event names.

### `#fonts`

An object containing the loaded [bitmap fonts](#bitmapfont), with their names as keys.

### `constructor({renderer, instance, fonts})`

Creates a [GUIComposite](#guicomposite) instance.

Takes an option object with the associated [GUI renderer](#guirenderer), the parent [instance](#instance) and an object containing the desired [bitmap fonts](#bitmapfont), with the font names as keys.

### `getFont(key)`

Returns the [bitmap font](#bitmapfont) named as the provided `key` string.

If no corresponding font is found, a [ReferenceError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError) is thrown.

### `getTexture(key)`

Returns the [texture wrapper](#texturewrapper) named as the provided `key` string from the renderer's [texture map](#_textures).

If no corresponding texture is found, a [ReferenceError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ReferenceError) is thrown.

### `build()`

This method asynchronously performs the following steps:
1. Load each the glyph map of every [font](#fonts).
2. Create a projection [Matrix4](#matrix4) based on the [instance renderer](#renderer)'s viewport and the instance's `current_scale` [parameter](#parameters).
3. Set the projection matrix onto the [renderer](#_renderer).
4. Set the projection matrix onto the [camera](#camera-1).
5. Build the GUI renderer.

### `compute()`

Re-calculates the absolute position of each [component](#component) of the render queue, all [layers](#layer) included.

This method must be called after you've changed the [alignment](#alignment-1), [margin](#margin), [size](#size) or [position](#position-1) of a component that is in the render queue.

See [Component.compute](#computeinitial-parentsize) for re-computing a single component.

### `update(frameIndex)`

Calls the [update](#updatecontext-frameindex) method of every [animated component](#animatedcomponents).

The `frameIndex` parameter is the **current frame index since the start of the loop** and not since the [visual component](#visualcomponent) build time.

If a [visual component](#visualcomponent) returned true from the update, it is added to the render queue.

If the composite's [scene](#_scene) is not empty after the loop, a new render is triggered.

> Note that [visual components](#visualcomponent) can trigger a new render themselves with the `context` [GUI composite](#guicomposite) parameter.

### `render()`

Calls the [render](#renderscene) method of the composite's [renderer](#_renderer) with the composite's [scene](#_scene) as argument.

The [scene](#_scene) is then cleared and the [instance renderer](#instancerenderer)'s composite texture is updated with the new canvas data.

### `resize(viewport)`

Resizes the viewport of the composite's [renderer](#_renderer), then triggers a re-computation and a new render.  
Resize events render **ALL** the components built from the [layer stack](#layerstack).

The `viewport` parameter is a [Vector4](#vector4) containing the X/Y offsets of the screen, the width and the height, in order.

### `push(layer)`

Pushes the provided `layer` [layer](#layer) parameter on top of the layer stack.

Calling this method will result in all the children of the new [layer](#layer) being registered into the render queue. The new components will be rendered on top of the previous ones.

### `pushToRenderQueue(component)`

Registers the provided `component` [component](#component) parameter in the render queue.

### `dispatchEvent(event)`

Dispatches the provided `event` [event](#eventt) parameter to the currently rendered components.

### `pop()`

Pops the top [layer](#layer) from the layer stack.

Calling this method will result in all the children of all the stacked [layers](#layer) being registered into the render queue and a new render being triggered.

If the layer stack is empty, an [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) is thrown.

### `onKeyPress(event)`

Dispatches a [key press event](#keypressevent) with a carry containing the `key` and `code` values of the `event` [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) parameter.

This is an event listener used by the parent [instance](#instance).

### `onKeyRelease(event)`

Dispatches a [key release event](#keyreleaseevent) with a carry containing the `key` and `code` values of the `event` [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) parameter.

This is an event listener used by the parent [instance](#instance).

### `onKeyRepeat(event)`

Dispatches a [key repeat event](#keyrepeatevent) with a carry containing the `key` and `code` values of the `event` [KeyboardEvent](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) parameter.

This is an event listener used by the parent [instance](#instance).

### `onMouseDown(event)`

Dispatches a [mouse down event](#mousedownevent) with a carry containing the `clientX`/`clientY` values of the `event` [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) parameter, arranged into a [Vector2](#vector2).

This is an event listener used by the parent [instance](#instance).

### `onMouseMove(event)`

Dispatches a [mouse move event](#mousemoveevent) with a carry containing the `clientX`/`clientY` values of the `event` [MouseEvent](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) parameter, arranged into a [Vector2](#vector2).

This is an event listener used by the parent [instance](#instance).

### `#addChildrenToRenderQueue(children, addToTree, registerEvents)`

Recursively adds each of the provided `children` [component](#component) array parameter to the render queue, and also to the [tree](#tree) if the `addToTree` flag is true.

If the `registerEvents` flag is true, the [component](#component) event listeners are registered for later use.

### `#pushEventListeners(component)`

Registers every event listener of the provided `component` [component](#component) parameter inside the [event listener object](#eventlisteners).

If an [event](#eventt) type is not already stored, a new [bucket stack](#bucketstack) is created for it.

### `#sealEventListenerBuckets()`

Closes the last bucket of every event listener [bucket stack](#bucketstack).

### `#popEventListenerBuckets()`

Pops the last bucket of every event listener [bucket stack](#bucketstack).

### `#buildLayer(layer)`

Calls the [build](#buildcontext) method of the provided `layer` [layer](#layer) parameter.

If the method didn't return a [component](#component), an [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) is thrown.

## GUIRenderer

A [WebGL renderer](#webglrenderer) extension used by the [GUI composite](#guicomposite) to draw 2D interfaces.

### `_canvas`

Stores the output canvas in the form of an [OffscreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas).

### `#projection`

Stores a [Matrix3](#matrix3) used for projecting the 2D GUI.

### `constructor()`

Creates a [GUIRenderer](#guirenderer) instance.

### `getCanvas()`

Returns the renderer's [canvas](#_canvas-2).

### `setProjection(projection)`

Replaces the current [projection matrix](#projection-1) with the `projection` [Matrix3](#matrix3) parameter.

### `build()`

Asynchronously builds the renderer, initializing the WebGL context, programs, attributes, uniforms and buffers.

### `render(scene)`

Renders the components from the provided `scene` [GUI scene](#guiscene) parameter onto the renderer's [canvas](#_canvas-2).

### `resize(viewport, projection)`

Replaces the renderer's viewport with the `viewport` [Vector4](#vector4) parameter and uploads the `projection` [Matrix4](#matrix4) parameter to its WebGL uniform.

## GUIScene

An [scene](#scene) extension for storing and rendering [visual components](#visualcomponent) on a GUI.

### `#subcomponentCount`

The cached number of [subcomponents](#subcomponent) in the queue.

### `constructor()`

Creates a [GUIScene](#guiscene) instance.

### `getQueue()`

Returns the [visual component](#visualcomponent) queue array.

### `getSubcomponentCount()`

Returns the [subcomponent count](#subcomponentcount).

### `add(component)`

Pushes the `component` [visual component](#visualcomponent) parameter onto the queue.

The [subcomponent count](#subcomponentcount) is updated accordingly.

### `clear()`

Clears the queue and resets the [subcomponent count](#subcomponentcount).

### `resetSubcomponentCount()`

Resets the [subcomponent count](#subcomponentcount).

## Layer

A "page" in a [GUI composite](#guicomposite).

### `build(context)`

Returns the layer's content in the form of a single [component](#component) (which can be either [structural](#structuralcomponent) or [visual](#visualcomponent)).

This method is abstract.

## Component

An element that composes a graphical user interface.

### `#eventDispatcher`

A reference to a [GUI composite](#guicomposite) for dispatching [events](#eventt). This is automatically set up when pushing a new [layer](#layer) onto the composite's render queue.

### `#position`

A [Vector2](#vector2) representing the component's absolute screen position, with the origin being on the top-left corner.

### `#alignment`

A packed integer representing the component's horizontal and vertical alignment.

This value must be one of the [Alignment](#alignment-1) module exports.

### `#margin`

A [Vector2](#vector2) representing the component's offset relative to its [alignment](#alignment).

### `#size`

A [Vector2](#vector2) representing the component's width and height.

### `#events`

A string array representing the [events](#eventt) the component is listening to.

Events are referenced by their [name](#name).

### `constructor(descriptor)`

Creates a [Component](#component) instance.

The `descriptor` object parameter must contain default values for the [alignment](#alignment) and [size](#size), and can contain optional values for the [margin](#margin) and [events](#events).

### `setEventDispatcher(eventDispatcher)`

Replaces the component's [event dispatcher](#eventdispatcher) by the `eventDispatcher` [GUI composite](#guicomposite) parameter.

### `getPosition()`

Returns the component's [position](#position-1).

### `setPosition(position)`

Replaces the component's [position](#position-1) by the `position` [Vector2](#vector2) parameter.

### `getAlignment()`

Returns the component's [alignment](#alignment).

### `getMargin()`

Returns the component's [margin](#margin).

### `setMargin(margin)`

Replaces the component's [margin](#margin) by the `margin` [Vector2](#vector2) parameter.

### `getSize()`

Returns the component's [size](#size).

### `setSize(size)`

Replaces the component's [size](#size) by the `size` [Vector2](#vector2) parameter.

### `getEvents()`

Returns the component's [events](#events).

### `compute(initial, parentSize)`

Computes the component's [position](#position-1) with the [alignment](#alignment), [margin](#margin) and [size](#size) values.

The computed position is restrained by the `initial` and `parentSize` [Vector2](#vector2) parameters, `initial` being a copy of the parent's position.

### `getWorld()`

Returns a [Matrix3](#matrix3) translated by the component's [position](#position-1) and scaled by its [size](#size).

This is essentially the component's 2D world matrix.

### `dispatchEvent(event)`

Emits the `event` [event](#eventt) parameter through the use of the component's [event dispatcher](#eventdispatcher).

### StructuralComponent

A [component](#component) acting as a container to restrain the positioning of its child components.

Structural components don't get rendered and are only used for layout purposes.

#### `#children`

A [component](#component) array representing the child components. This can contain other structural components.

#### `constructor(descriptor)`

Creates a [StructuralComponent](#structuralcomponent) instance.

The `descriptor` object parameter must contain default values for the [alignment](#alignment), [size](#size) and [children](#children), and can contain optional values for the [margin](#margin) and [events](#events).

#### `getChildren()`

Returns the component's [children](#children).

#### `compute(initial, parentSize)`

Computes the component's [position](#position-1) with the [alignment](#alignment), [margin](#margin) and [size](#size) values.

The computed position is restrained by the `initial` and `parentSize` [Vector2](#vector2) parameters, `initial` being a copy of the parent's position.

#### Group

The most basic [structural component](#structuralcomponent).

The child components are also re-computed when calling [compute](#computeinitial-parentsize-1).

### VisualComponent

A renderable (and potentially animatable) [component](#component) that can be textured. Unlike a [structural component](#structuralcomponent), it cannot have children.

#### `#texture`

A nullable [texture wrapper](#texturewrapper) representing the component's texture.

#### `#subcomponents`

A [subcomponent](#subcomponent) array representing the component's parts.

#### `constructor(descriptor)`

Creates a [VisualComponent](#visualcomponent) instance.

The `descriptor` object parameter must contain default values for the [alignment](#alignment), [size](#size) and [texture](#texture), and can contain optional values for the [margin](#margin) and [events](#events).

#### `getTexture()`

Returns the component's [texture](#texture).

#### `setTexture(texture)`

Replaces the component's [texture](#texture) with the `texture` [texture wrapper](#texturewrapper) parameter.

#### `getSubcomponents()`

Returns the component's [subcomponents](#subcomponents).

#### `setSubcomponents(subcomponents)`

Replaces the component's [subcomponents](#subcomponents) with the `subcomponents` [subcomponent](#subcomponent) array parameter.

#### `update(context, frameIndex)`

An abstract method triggered each frame with a `context` [GUI composite](#guicomposite) parameter to allow the component do computing/rendering on its own.

If it returns true, the component will be pushed onto the render queue and rendered on the next frame with the other queued components.

If it returns false, the component won't be pushed onto the render queue, but can push itself with the `context` before returning.  
If the render queue is empty the next frame, no render will be triggered.

The `frameIndex` number represents the elapsed frame count **since the loop start**, and not the component build time. To get the frame index relative to the component creation, you can store the `frameIndex` value inside a local variable once, and subtract `frameIndex` from this variable each time the udpate method is called.

> Since [structural components](#structuralcomponent) can't be pushed to the render queue, they don't have this method.

#### Image

A [visual component](#visualcomponent) extension which has a single [subcomponent](#subcomponent) for basic image rendering.

#### Text

A [visual component](#visualcomponent) adapted for multiline text rendering.

#### `constructor(descriptor)`

Creates a [Text](#text) instance.

The `descriptor` object parameter must contain default values for the [alignment](#alignment), [font](#bitmapfont) and [context](#guicomposite), and can contain optional values for the [margin](#margin), [events](#events), fontSize (defaults to 1) and [colorMask](#vector4) (defaults to $(255, 255, 255, 255)$).

The glyph generator used is [generateGlyphsFromMultilineString](#generateglyphsfrommultilinestringstring-fontsize-colormask).

## Alignment

An export file containing 6 numbers representing each possible alignment combination:
- `left`: Horizontal left alignment
- `middle`: Horizontal center alignment
- `right`: Horizontal right alignment
- `top`: Vertical top alignment
- `center`: Vertical center alignment
- `bottom`: Vertical bottom alignment

You can combine horizontal and vertical values with a bitwise OR to get full alignments, e.g. `left | top`.

## Subcomponent

An offsettable, resizeable and scalable quad portion of the texture of a [visual component](#visualcomponent). A color mask can also be applied to the opaque texels.

Subcomponents are rendered using [instanced drawing](https://en.wikipedia.org/wiki/Geometry_instancing).

### `#offset`

A [Vector2](#vector2) representing the subcomponent's offset, starting at the top-left corner of the parent [visual component](#visualcomponent).

Defaults to $(0, 0)$.

### `#size`

A [Vector2](#vector2) representing the subcomponent's width and height.

### `#scale`

A [Vector2](#vector2) representing the subcomponent's X and Y scale multipliers.

Defaults to $(1, 1)$.

### `#uv`

A [Vector2](#vector2) representing the subcomponent's texture coordinates, starting at the top-left corner of the texture.

Defaults to $(0, 0)$.

### `#colorMask`

A [Vector4](#vector4) representing the subcomponent's color mask applied to the opaque pixels of the parent [visual component](#visualcomponent).

The mask is expressed in non-normalized RGBA.

Defaults to $(255, 255, 255, 255)$.

### `constructor(descriptor)`

Creates a [Subcomponent](#subcomponent) instance.

The `descriptor` object parameter must contain a default value for the [size](#size-1) and can contain optional values for the [offset](#offset), [scale](#scale), [uv](#uv) and [color mask](#colormask).

### `constructor(subcomponent)`

Creates a copy of the `subcomponent` [subcomponent](#subcomponent) parameter.

### `getOffset()`

Returns the subcomponent's [offset](#offset).

### `setOffset(offset)`

Replaces the subcomponent's [offset](#offset) by the `offset` [Vector2](#vector2) parameter.

### `getSize()`

Returns the subcomponent's [size](#size-1).

### `setSize(size)`

Replaces the subcomponent's [size](#size-1) by the `size` [Vector2](#vector2) parameter.

### `getScale()`

Returns the subcomponent's [scale](#scale).

### `setScale(scale)`

Replaces the subcomponent's [scale](#scale) by the `scale` [Vector2](#vector2) parameter.

### `getUV()`

Returns the subcomponent's [texture coordinates](#uv).

### `setUV(uv)`

Replaces the subcomponent's [texture coordinates](#uv) by the `uv` [Vector2](#vector2) parameter.

### `getColorMask()`

Returns the subcomponent's [color mask](#colormask).

### `setColorMask(colorMask)`

Replaces the subcomponent's [color mask](#colormask) by the `colorMask` [Vector4](#vector4) parameter.

## Font

An abstract class representing a set of type of one particular face and size.

### `#lineSpacing`

The spacing between each line, in pixels.

### `constructor(descriptor)`

Creates a [Font](#font) instance.

The `descriptor` object parameter must contain a default value for the [line spacing](#linespacing).

### `getLineSpacing()`

Returns the font's [line spacing](#linespacing).

### BitmapFont

A [font](#font) extension which stores glyphs in an image and references them in what's called a *glyph map*.

#### `#glyphMapPath`

A string representing the endpoint to the glyph map JSON file.

#### `#texturePath`

A string representing the path to the bitmap texture, starting at the instance's [texture path parameter](#parameters).

#### `#glyphMap`

A nullable record of every glyph map entry extracted from the JSON file, associated to their string key.

A glyph map entry contains the following properties:
- `width`: a number specifying the glyph's width
- `uv`: an array of two numbers representing the glyph's top left texture coordinates

The glyph map is automatically initialized after the JSON file has loaded.

#### `#glyphs`

A nullable record of every glyph as a [subcomponent](#subcomponent) for use in text components.

The glyphs are automatically initialized after the JSON file has loaded.

#### `#tileHeight`

The height of a glyph tile, in pixels.

#### `#tileSpacing`

The spacing between two glyph tiles, in pixels.

#### `#customTileWidths`

A record containing every tile width exception to allow further customizing the glyph map **(not recommended)**.

The keys are the glyph keys from the [glyph map](#glyphmap) and the values are numbers representing the new width.

#### `#customTileOffsets`

A record containing every tile offset exception to allow further customizing the glyph map **(not recommended)**.

The keys are the glyph keys from the [glyph map](#glyphmap) and the values are numbers representing the new offset.

#### `constructor(descriptor)`

Creates a [BitmapFont](#bitmapfont) instance.

The `descriptor` object parameter must contain default values for the [glyph map path](#glyphmappath), [texture path](#texturepath) and [tile height](#tileheight), and can contain optional values for the [tile spacing](#tilespacing), [line spacing](#linespacing), [custom tile widths](#customtilewidths) and [custom tile offsets](#customtileoffsets).

#### `getGlyphMapPath()`

Returns the font's [glyph map path](#glyphmappath).

#### `getTexturePath()`

Returns the font's [texture path](#texturepath).

#### `getGlyphMap()`

Returns the font's [glyph map](#glyphmap).

#### `getGlyphs()`

Returns the font's [glyphs](#glyphs).

#### `getTileWidth(glyph)`

Returns the tile width corresponding to the `glyph` string key parameter.

If the glyph key exists within the [custom glyph widths](#customtilewidths), this value will be returned; otherwise, its width will be returned.

#### `getTileHeight()`

Returns the font's [tile height](#tileheight).

#### `getTileOffset(glyph)`

Returns the tile offset corresponding to the `glyph` string key parameter.

If the glyph key exists within the [custom glyph widths](#customtilewidths), this value will be returned; 0 otherwise.

#### `getTileSpacing()`

Returns the font's [tile spacing](#tilespacing).

#### `getCustomTileWidths()`

Returns the font's [custom tile widths](#customtilewidths).

#### `getCustomTileOffsets()`

Returns the font's [custom tile offsets](#customtileoffsets).

#### `loadGlyphMap(basePath)`

Asynchronously loads the glyph map from the JSON file. The path is made from the `basePath` string parameter and the font's [glyph map path](#glyphmappath) endpoint.

This initializes the font's [glyph map](#glyphmap) and [glyph](#glyphs) [subcomponent](#subcomponent) array.

#### `generateGlyphsFromString(string, fontSize, colorMask)`

Generates an array of glyph [subcomponents](#subcomponent) from a single-line `string` string parameter. Returns an object containing the glyph subcomponent array in a `glyph` key and a [Vector2](#vector2) representing the total string size in a `size` key.

The `fontSize` number parameter is a scale multiplier for every glyph in the string.

The `colorMask` [Vector4](#vector4) parameter will be applied to every glyph when generating the [subcomponents](#subcomponent).

If `string` contains newlines, an [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) is thrown.

#### `generateGlyphsFromMultilineString(string, fontSize, colorMask)`

Generates an array of glyph [subcomponents](#subcomponent) from a single-line or multiline `string` string parameter. Returns an object containing the glyph subcomponent array in a `glyph` key and a [Vector2](#vector2) representing the total string size in a `size` key.

The `fontSize` number parameter is a scale multiplier for every glyph in the string.

The `colorMask` [Vector4](#vector4) parameter will be applied to every glyph when generating the [subcomponents](#subcomponent).

### MonospacedBitmapFont

A [bitmap font](#bitmapfont) variant where all tiles have the same widths. Like bitmap fonts, exceptions can be made through the [custom tile widths](#customtilewidths).

#### `#tileWidth`

The width of a glyph tile, in pixels.

#### `constructor(descriptor)`

Creates a [MonospacedBitmapFont](#monospacedbitmapfont) instance.

The `descriptor` object parameter must contain default values for the [glyph map path](#glyphmappath), [texture path](#texturepath), [tile width](#tilewidth) and [tile height](#tileheight), and can contain optional values for the [tile spacing](#tilespacing), [line spacing](#linespacing), [custom tile widths](#customtilewidths) and [custom tile offsets](#customtileoffsets).

## Event\<T\>

An event containing a carry of generic type `T`, emitted by a [component](#component) or [GUI composite](#guicomposite) and caught by every [component](#component) listening to its type.

Custom events can be created by extending one of the default [event](#eventt) classes.

### `NAME`

A static string representing the event name and used by listeners. It must be unique amongst other [event](#eventt) types.

Defaults to `default`.

### `#carry`

A generic type `T` variable for storing custom data.

The carry type is determined by the JSDoc [@extends](https://jsdoc.app/tags-augments) keyword.

### `constructor(carry)`

Creates an [Event](#eventt) instance.

The `carry` parameter must be of type `T` (the event type).

### `getCarry()`

Returns the event carry.

### KeyPressEvent\<KeyEventCarry\>

A keyboard event emitted **once** when pressing a key (`key_press` event name).

The `KeyEventCarry` object contains the event `key` and `code` properties.

### KeyRepeatEvent\<KeyEventCarry\>

A keyboard event emitted **repeatedly** after pressing a key (`key_repeat` event name).

### KeyReleaseEvent\<KeyEventCarry\>

A keyboard event emitted when releasing a key (`key_release` event name).

### MouseDownEvent\<Vector2\>

A mouse event emitted when pressing the mouse button (`mouse_down` event name).

The event carry is a [Vector2](#vector2) representing the current pointer position.

### MouseMoveEvent\<Vector2\>

A mouse event emitted when moving the mouse around (`mouse_mouve` event name).

The event carry is a [Vector2](#vector2) representing the current pointer position.

# Getting started

This section is a tutorial for developing a counter application with Raven. You can follow along with the [demo](https://github.com/matteokeole/raven/tree/demo) branch of the repository.

## Setting up the project

Inside a directory of your choice, create an HTML file named `index.html`, an `assets` directory and a `public` directory.

The `assets` directory will contain the application assets, such as glyph map definitions, shaders, textures. I also like to put additionnal CSS here.

The `public` directory is the client-side code of your application. It will contain [components](#component), [layers](#layer) and the module entrypoint that we'll name `main.js`.

Paste the following code in `index.html`:

`/index.html`
```html
<!DOCTYPE html>

<html>
	<head>
		<meta charset="utf-8">
		<script type="module" src="public/main.js"></script>
		<title>Demo</title>
	</head>

	<body></body>
</html>
```

Open a local server and check that the `/public/main.js` module is correctly loaded.

Now that the client part is done, you can clone the Raven [main](https://github.com/matteokeole/raven) branch. Since the library's code will extensively be used within the client-side code, it can be cloned into a new `src` directory next to `public`:
```sh
$ git submodule add git@github.com:matteokeole/raven src --recurse-submodules
```

The `--recurse-submodules` flag is used to recursively clone the [math API](https://github.com/matteokeole/math) submodule.

## Creating an instance

To get started, you need an [instance](#instance). Instances are the foundation to every Raven application, as they compose the final render from every [composite](#composite) you give to them.

The instance constructor requires an [instance renderer](#instancerenderer), which is a standard [WebGL renderer](#webglrenderer), except for the fact that it has a [DOM canvas](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement) instead of an [offscreen canvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas), which are reserved for composite renderers.

Start by importing the [Instance](#instance) and [InstanceRenderer](#instancerenderer) classes:

`/public/main.js`
```js
import {Instance, InstanceRenderer} from "./index.js";

const instanceRenderer = new InstanceRenderer();
const instance = new Instance(instanceRenderer);
```

## Running the instance

To use the instance, you first need to [build](#build) it. The build step is an asynchronous operation on [instances](#instance), [composites](#composite) and [renderers](#webglrenderer) to initialize some complex or external property, such as a renderer's [canvas](#_canvas) [context](#_context) and [shader programs](#_programs) or a GUI composite [camera](#camera-1).

Building an instance will recursively build its [renderer](#instancerenderer) and [composites](#composite).

However the instance requires further information to build correctly. This information is specified through a [parameter](#parameters) object and mostly consists of resource paths. The following parameters are required:
- `root_path` (the Raven submodule path - defaults to "/")
- `font_path` (defaults to "/")
- `texture_path` (defaults to "/")

Start by creating the `fonts`, `shaders` and `textures` directories within `assets`. Then, use the instance's [setParameter](#setparameterkey-value) method to initialize the required parameters above:

`/public/main.js`
```js
// ...

instance.setParameter("root_path", "src/");
instance.setParameter("font_path", "assets/fonts/");
instance.setParameter("texture_path", "assets/textures/");
```

Don't forget the trailing slash at the end of the paths.

The instance has no bound composites yet. Create a [GUIComposite](#guicomposite) and a [GUIRenderer](#guirenderer) and bind them to your instance with [setComposites](#setcompositescomposites).

Adding a GUI composite will allow you to develop GUIs with [components](#component).

`/public/main.js`
```js
import {GUIComposite, GUIRenderer} from "../src/gui/index.js";

// ...

const guiRenderer = new GUIRenderer();
const guiComposite = new GUIComposite({
	renderer: guiRenderer,
	instance,
	fonts: {},
});

instance.setComposites([
	// A 3D composite could be added here to render a scene below the GUI
	guiComposite,
]);
```

Composites will be rendered in the order you provide them to [setComposites](#setcompositescomposites).

`/public/main.js`
```js
// ...

await instance.build();
```

You can now see that the instance renderer's canvas has been initialized, and you can add it to the DOM:

`/public/main.js`
```js
// ...

document.body.appendChild(instance.getRenderer().getCanvas());
```

Now that the instance is built, you can start the game loop!

`/public/main.js`
```js
// ...

instance.loop();
```

## Loading textures

Textures are images asynchronously loaded after building the [instance](#instance) and rendered by a [WebGL renderer](#webglrenderer).

[Loaders](#loader) have been written to manage external resource fetching. You'll need the [TextureLoader](#textureloader) extension to load textures:

`/public/main.js`
```js
import {TextureLoader} from "../src/Loader/index.js";

// ...

const textureLoader = new TextureLoader(instance.getParameter("texture_path"));
```

We provide the `texture_path` [parameter](#parameters) to the texture loader constructor.

All loaders have a [load](#loaddata) method, but each extension may have different arguments. The [TextureLoader](#textureloader)'s [load](#loadpath-1) method requires the relative path of a JSON file located inside the `textures` directory. This file lists the paths of the textures you want to use.

Let's add this [64 × 64 texture](https://github.com/matteokeole/raven/blob/demo/assets/textures/64x64.png) (credit: [Via Placeholder](https://via.placeholder.com/64x64)) to the project and reference it in `textures.json`.

`/assets/textures/textures.json`
```json
[
	"64x64.png"
]
```

You can now provide the JSON file's relative path to the texture loader:

`/public/main.js`
```js
// ...

const textures = await textureLoader.load("textures.json");
```

The texture loader returns an array of images representing the loaded textures. The final step is to provide this array to the GUI composite's [renderer](#guirenderer):

`/public/main.js`
```js
// ...

guiRenderer.createTextureArray(textures, false);
```

To do a quick test, open the browser's console, go to the Network tab and filter by image. You should see a loaded `64x64.png` file.

## Loading colors

Colors are monochromatic WebGL textures that are loaded synchronously. They are easier to set up than regular textures because they don't require to be in external files.

Colors are loaded through the [texture loader](#textureloader)'s [loadColors](#loadcolorsjson-viewport) method. The first parameter is the list of colors and the second is the size to use when creating a monochromatic texture from a color.

`/public/main.js`
```js
import {WebGLRenderer} from "../src/index.js";

// ...

const colors = textureLoader.loadColors([
	{
		name: "white",
		value: Uint8Array.of(255, 255, 255, 255),
	},
], WebGLRenderer.MAX_TEXTURE_SIZE);
```

Since colors and textures are stored the same way in [renderers](#webglrenderer), you can send them together to the [createTextureArray](#createtexturearraytextures-generatemipmaps) method:

`/public/main.js`
```js
// ...

- guiRenderer.createTextureArray(textures, false);
+ guiRenderer.createTextureArray(textures.concat(colors), false);

// ...
```

## Creating your first layer

[Layers](#layer) are virtual pages rendered by a [GUI composite](#guicomposite). They consist of a [build](#buildcontext) method, which must return a root [component](#component).

If the component is [structural](#structuralcomponent), it can contain children, thus creating a component tree.

Start by creating a `Layer` directory inside `public` and  put a `DemoLayer.js` file in it with the following code:

`/public/Layer/DemoLayer.js`
```js
import {GUIComposite, Layer} from "../../src/gui/index.js";

export class DemoLayer extends Layer {
	/**
	 * @param {GUIComposite} context
	 */
	build(context) {
		throw new Error("No implemented (yet)");
	}
}
```

Import the layer file in the entrypoint and use the GUI composite's [push](#pushlayer) method to push the layer to the render queue and display it on the screen.

`/public/main.js`
```js
import {DemoLayer} from "./Layer/DemoLayer.js";

// ...

guiComposite.push(new DemoLayer());
```

You should see the "Not implemented (yet)" error in the console. Let's replace it by a custom [component](#component).

## Creating your first component

The layer's [build](#buildcontext) method should return an instance of a class extending one of the component abstract classes. Since a layer usually has multiple components, we'll use a [group](#group), which is the standard [structural component](#structuralcomponent) extension, as the "foundation" and pass child components to it.

Import the [Group](#group) class in the layer.

When calling a component constructor, a descriptor must be provided with options like:
- The [alignment](#alignment) is a packed integer representing the component's horizontal and vertical origin from the screen's border.
- The [margin](#margin) is a [Vector2](#vector2) representing the component's offset from its alignment.
- The [size](#size) is a [Vector2](#vector2) representing the component's width and height.

Groups also need the [children](#children) descriptor option, which is a component array.

Create a `Group` instance with a simple descriptor and remove the "Not implemented (yet)" error.

`/public/Layer/DemoLayer.js`
```js
+ import * as Alignment from "../../src/gui/Alignment/index.js";
+ import {Group} from "../src/gui/Component/index.js";
+ import {Vector2} from "../../src/math/index.js";

// ...

- throw new Error("No implemented (yet)");
+ return new Group({
+     alignment: Alignment.left | Alignment.top,
+     margin: new Vector2(16, 16),
+     size: new Vector2(144, 64),
+     children: [],
+ });

// ...
```

Since structural components are used for layout purposes only, there won't be any visual changes.  
However, visual components will get rendered, so let's extend the [VisualComponent](#visualcomponent) class into a new file.

Create a new `Component` directory inside `public` and add the following file to it:

`/public/Component/Button.js`
```js
import {VisualComponent} from "../../src/gui/Component/index.js";

export class Button extends VisualComponent {}
```

To see our visual component on the screen, we need to give it at least one [subcomponent](#subcomponent).

Subcomponents are portions of the component's texture that can be moved, resized and rescaled. They are extensively used in text components (each character is a portion of the glyph map moved by its position in the text, resized by its glyph size and rescaled by the font size).

The [VisualComponent](#visualcomponent) class's constructor initializes the [subcomponents](#subcomponents) to an empty array. In our case we want the array to contain one subcomponent which will cover the whole component area, so we'll override the default constructor.

`/public/Component/Button.js`
```js
import {Subcomponent} from "../../src/gui/index.js";

// ...

/**
 * @param {import("../../src/gui/Component/VisualComponent.js").VisualComponentDescriptor} descriptor
 */
constructor(descriptor) {
	super(descriptor);

	this.setSubcomponents([
		new Subcomponent({
			size: this.getSize(),
		}),
	]);
}

// ...
```

Back in the layer, you can push an instance of `Button` in the `Group`'s [children](#children) array:

`/public/Layer/DemoLayer.js`
```js
import {Button} from "../Component/Button.js";

// ...

- children: [],
+ children: [
+     new Button({
+         alignment: Alignment.left | Alignment.top,
+         size: new Vector2(64, 64),
+         texture: context.getTexture("64x64.png"),
+     }),
+ ],

// ...
```

After refreshing the page, you should see the `64x64.png` texture on the top left corner of the page, with a small offset.

## Importing fonts

Raven supports bitmap fonts. To load one, you must provide a [bitmap](https://en.wikipedia.org/wiki/Bitmap) and a [glyph](https://en.wikipedia.org/wiki/Glyph) map.

The bitmap is a PNG image which will be loaded as a texture and used by text components.

The glyph map is an object storing key-value pairs of glyph and glyph data. This glyph data object contains two properties:
- `width`: the tile width on the texture (to avoid overflowing the next character)
- `uv`: an array representing the tile X/Y offset from the top-left corner of the bitmap

The demo features a bitmap and glyph map I made for [Quiver](https://github.com/matteokeole/quiver), a little rogue-like. We'll use them as the GUI font.

Put the glyph map into the `fonts` directory and the bitmap into the `textures` directory. Don't forget to reference the bitmap into `textures.json`:

`/assets/textures/textures.json`
```json
[
	"64x64.png",
	"quiver.png"
]
```

The font is now ready to be initialized. Open the entrypoint file and create a new [bitmap font](#bitmapfont) into the [GUI composite](#guicomposite) descriptor's `fonts` option:

`/public/main.js`
```js
import {BitmapFont} from "../src/fonts/index.js";

// ...

- fonts: {},
+ fonts: {
+     quiver: new BitmapFont({
+         glyphMapPath: "quiver.json",
+         texturePath: "quiver.png",
+         tileHeight: 12,
+         tileSpacing: 1,
+     }),
+ },

// ...
```

The `tileHeight` defines the height of all characters and the `tileSpacing` defines the horizontal spacing between two characters.

Now that the font is set up, you can start using it. We'll create another [visual component](#visualcomponent) to display text. We'll alter a bit its constructor arguments to carry font data.

`/public/Component/Text.js`
```js
import {BitmapFont} from "../../src/fonts/index.js";
import {GUIComposite} from "../../src/gui/index.js";
import {VisualComponent} from "../../src/gui/Component/index.js";
import {Vector2} from "../../src/math/index.js";

export class Text extends VisualComponent {
	/**
	 * @param {String} text
	 * @param {Object} descriptor
	 * @param {Number} descriptor.alignment
	 * @param {Vector2} [descriptor.margin]
	 * @param {BitmapFont} descriptor.font
	 * @param {GUIComposite} descriptor.context
	 */
	constructor(text, descriptor) {
		super({
			alignment: descriptor.alignment,
			margin: descriptor.margin,
			size: new Vector2(),
		});
	}
}
```

The $(0, 0)$ size is a default value that we'll override with the text size.

To generate glyphs from a given text with the given font, two methods are available in the [BitmapFont](#bitmapfont) class:
- [generateGlyphsFromString](#generateglyphsfromstringstring-fontsize-colormask) for single-line text
- [generateGlyphsFromMultilineString](#generateglyphsfrommultilinestringstring-fontsize-colormask) for multiline text

For our purposes we'll use the single-line generator. Let's use the `font` option to the component's descriptor to allow the client-side to select a font.

> Note: As of v0.3.0, Raven now includes a standard [Text](#text) component for multiline text rendering.

`/public/Component/Text.js`
```js
- import {Vector2} from "../../src/math/index.js";
+ import {Vector2, Vector4} from "../../src/math/index.js";

// ...

const {glyphs, size} = descriptor.font.generateGlyphsFromString(text, 2, new Vector4(255, 255, 255, 255));
```

The returned object can be destructured into a `glyphs` array containing [subcomponents](#subcomponent) for each character of the text, generated with the font's parameter we set earlier in the entrypoint and a `size` [Vector2](#vector2) representing the text size (that we'll apply to the component).

Let's also set the font's bitmap as the component's [texture](#texture). This operation requires a [GUI composite](#guicomposite). That's why we ask for one in the descriptor's options.

`/public/Component/Text.js`
```js
// ...

this.setSize(size);
this.setTexture(descriptor.context.getTexture(descriptor.font.getTexturePath()));
this.setSubcomponents(glyphs);
```

Then, import the `Text` class into the layer and create an instance of it after the `Button` instance:

`/public/Layer/DemoLayer.js`
```js
import {Text} from "../Component/Text.js";

// ...

new Text("0 clicks", {
	alignment: Alignment.left | Alignment.center,
	margin: new Vector2(80, 0),
	font: context.getFont("quiver"),
	context,
}),
```

Refresh the page and you'll see the "0 clicks" text right next to the `64x64.png` texture.

## Dispatching events

For the time being, we've only used the rendering pipeline of the GUI composite. To define interactions between components, Raven offers an [Event](#eventt) API.

An event is an instance of the [Event](#eventt) class containing a [carry](#carry) and that can be dispatched/listened tp by components. The API provides multiple extensions for keyboard and mouse listening:
- [KeyPressEvent](#keypresseventkeyeventcarry)
- [KeyReleaseEvent](#keyreleaseeventkeyeventcarry)
- [KeyRepeatEvent](#keyrepeateventkeyeventcarry)
- [MouseDownEvent](#mousedowneventvector2)
- [MouseMoveEvent](#mousemoveeventvector2)

These events can be listened to by adding their [NAME](#name) value into the component's [event array](#events).

Let's make the `Button` class listen to the [MouseDownEvent](#mousedowneventvector2) event:

`/public/Layer/DemoLayer.js`
```js
import {MouseDownEvent} from "../../src/gui/Event/index.js";

// ...

new Button({
	alignment: Alignment.left | Alignment.top,
	size: new Vector2(64, 64),
+     events: [
+         MouseDownEvent.NAME,
+     ],
	texture: context.getTexture("64x64.png"),
}),

// ...
```

Then, create a listener function inside the component class:

`/public/Component/Button.js`
```js
- import {Subcomponent} from "../../src/gui/index.js";
+ import {GUIComposite, Subcomponent} from "../../src/gui/index.js";
import {MouseDownEvent} from "../../src/gui/Event/index.js";
import {Vector2} from "../../src/math/index.js";

// ...

/**
 * @param {Vector2} carry
 * @param {GUIComposite} context
 */
[MouseDownEvent.NAME](carry, context) {}
```

We can now react to mouse clicks on this component. But what if we want to tell the neighbor text component to update? We need a custom event which is:
- dispatched by `Button`
- listened to by `Text`

A custom event is a client-side class which extends [Event](#eventt), similar to layers and components.

Create an `Event` directory inside `public` and write an `IncrementCounterEvent` class which will carry a number: the count.

`/public/Event/IncrementCountEvent.js`
```js
import {Event} from "../../src/gui/Event/index.js";

/**
 * @extends {Event<Number>}
 */
export class IncrementCountEvent extends Event {
	static NAME = "increment_count";
}
```

[Event names](#name) are usually written in snake case.

Then, add a private `#count` number to the `Button` class and increment it while dispatching an `IncrementCountEvent` when a [MouseDownEvent](#mousedowneventvector2) is triggered:

`/public/Component/Button`:
```js
import {IncrementCountEvent} from "../Event/IncrementCountEvent.js";

// ...

+ /**
+  * @type {Number}
+  */
+ #count;

/**
 * @param {import("../../src/gui/Component/VisualComponent.js").VisualComponentDescriptor} descriptor
 */
constructor(descriptor) {
	super(descriptor);

+     this.#count = 0;

	this.setSubcomponents([
		new Subcomponent({
			size: this.getSize(),
		}),
	]);
}

/**
 * @param {Vector2} carry
 * @param {GUIComposite} context
 */
- [MouseDownEvent.NAME](carry, context) {}
+ [MouseDownEvent.NAME](carry, context) {
+     this.#count++;
+
+     this.dispatchEvent(new IncrementCountEvent(this.#count));
+ }
```

Since the mouse events are triggered in the whole screen and not just within the component bounds, we need to check that the pointer is located on the component before incrementing `#count`. We can do it by importing an utility from the math API.

`/public/Component/Button`:
```js
- import {Vector2} from "../../src/math/index.js";
+ import {Vector2, intersects} from "../../src/math/index.js";

// ...

[MouseDownEvent.NAME](carry, context) {
+     if (!intersects(carry, this.getPosition(), this.getSize())) {
+         return;
+     }

	// ...
}
```

Update the `Text` class to listen to the `IncrementCountEvent` event and create a listener function for it:

`/public/Component/Text.js`
```js
import {IncrementCountEvent} from "../Event/IncrementCountEvent.js";

// ...

super({
	alignment: descriptor.alignment,
	margin: descriptor.margin,
	size: new Vector2(),
+     events: [
+         IncrementCountEvent.NAME,
+     ],
});

// ...

/**
 * @param {Number} carry
 * @param {GUIComposite} context
 */
[IncrementCountEvent.NAME](carry, context) {
	debugger;
}
```

Refresh the page, open the console and try clicking on the `64x64.png` texture to trigger the debugger. You should see 1 when hovering over the `carry` parameter.

Here is the event listener pipeline:
- Clear the old text
- Generate a new text with the event carry
- Render the new text

We'll use the [GUI composite](#guicomposite) (`context`) to do the clearing/rendering. To generate the text, we need a [bitmap font](#bitmapfont); we can store the one provided in the constructor inside a private variable.

`/public/Component/Text.js`
```js
// ...

+ /**
+  * @type {BitmapFont}
+  */
+ #font;

// ...

constructor(text, descriptor) {
	// ...

	this.#font = descriptor.font;

-     const {glyphs, size} = descriptor.font.generateGlyphsFromMultilineString(text, 2, new Vector4(255, 255, 255, 255));
+     const {glyphs, size} = this.#font.generateGlyphsFromMultilineString(text, 2, new Vector4(255, 255, 255, 255));

	// ...
-     this.setTexture(descriptor.context.getTexture(descriptor.font.getTexturePath()));
+     this.setTexture(descriptor.context.getTexture(this.#font.getTexturePath()));

	// ...
}

/**
 * @param {Number} carry
 * @param {GUIComposite} context
 */
[IncrementCountEvent.NAME](carry, context) {
-     debugger;
+   // Clear
+   {
+       // Set the texture to the same as the background color
+       this.setTexture(context.getTexture("white"));
+
+       // Push the component to the render queue
+       context.pushToRenderQueue(this);
+
+       // Render the queue
+       context.render();
+   }
+
+   // Generate the text
+   {
+       const text = `${carry} clicks`;
+       const {glyphs, size} = this.#font.generateGlyphsFromMultilineString(text, 2, new Vector4(255, 255, 255, 255));
+
+       this.setSize(size);
+       this.setTexture(context.getTexture(this.#font.getTexturePath()));
+       this.setSubcomponents(glyphs);
+   }
+
+   // Render
+   {
+       // Re-compute the currently rendered layers,
+       // because the component's size has changed
+       context.compute();
+
+       // Push the component to the render queue
+       context.pushToRenderQueue(this);
+
+       // Render the queue
+       context.render();
+   }
}
```

Refresh the page and click on the `64x64.png` texture: the text should update with the correct count value.

# Future plans

## Graphics API

The underlying graphics API will likely be replaced by WebGPU. Here are the main reasons as to why.

### Cross-platform compatibility

I want the library to run on other platforms than the web and [WebGPU](https://www.w3.org/TR/webgpu) seems like a good solution to me. At the time of writing, there are 2 main implementations of the WebGPU spec ([Dawn](https://dawn.googlesource.com/dawn) and [wgpu](https://wgpu.rs)). Using one of these could enable support for multiple environments, including web thanks to WASM compilation with a tool like [Emscripten](https://emscripten.org). Here is a list of the targeted platforms:

- Windows
- Linux
- Web (need WASM/WebGPU support)

### Performance

By migrating to WebGPU, we'll get new features that WebGL doesn't support such as compute shaders or indirect draw/dispatch calls, as well as a performance boost in at least some cases. The main downside is the code complexity which comes with WebGPU.

## Low-level language

The library's language is being reconsidered. Since there are C++ and Rust WebGPU implementations, these languages are very probable choices, with a personal preference for C++.

The code structure will also be refactored with OOP in mind.

## Future

- **More complex 2D components.**
	The GUI should not be limited by quads. The reason why components can only be quads is that it makes instanced drawing possible. Using meshes with different geometry will likely need a full rewrite of the GUI renderer.
- **Component clearing and overdraw reduction.**
	To clear a component with the current Composite API, you need to:
	- set the component texture to one that matches the background
	- push the component to the render queue
	- render

	This will effectively create a draw call for only one component, thus not using the advantages of instancing. The clear request should be added in the next render queue and be executed like a draw request, because that's what it is: a component with a texture that matches the texture below it.

	But there are a few problems with this method. Firstly, if a component gets cleared, the component above it will be at least partially erased as well. Secondly, how to write a new Composite API which will handle this "clear-draw" technique while also being easy to develop with?
- **No more layers and offscreen renderers.**
	Layers could entirely disappear, due to the limit of active WebGL contexts (16 at best). A single web page may not be able to run multiple instances of the library at the same time.

	If layers do get removed, their concept must remain because of its use with event propagation, GUI separation from the scene and post-processing overlays. One solution is to sort the components within a compute shader, where we could also do culling, but this is under consideration.

	Since layers will certainly be removed, their offscreen renderers also will. Not only the limit of active contexts is low, but the OffscreenCanvas API is also not supported everywhere. Like layers, their concept could remain, maybe in the form of framebuffers bound to the instance renderer.
- **Perspective-projected GUIs.**
	I'd like to add support for twisted GUIs (e.g. Subnautica/Lethal Company).
- **3D rendering integration.**
	A `Mesh` abstract class could be written to allow extensions for 2D shapes (the existing `Component` class) and 3D shapes.