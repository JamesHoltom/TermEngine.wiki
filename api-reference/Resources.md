# Resources

## Base Resource

All resource-type classes derive from a base class with the following properties and methods.

### Properties

- *type* `string` The type of the resource.
- *name* `string` The name of the resource.

### Functions

- *release()* `void` Marks the resource for removal at the end of the frame.
- *preventRelease()* `void` Un-marks the resource for removal.

---

## Animation

- *Animation( name `string` )*

Stores a series of animation frames, to be rendered to a *GameObject*.

### Properties

- *frameCount* `number` The number of *AnimationFrame*s in the animation.
- *frames* `table` The list of *AnimationFrame*s.

### Functions

- *addFrame( frame `AnimationFrame` )* `void` Pushes an *AnimationFrame* to the end of the animation.
- *addFrame( frame `AnimationFrame`, index `number` )* `void` Adds an *AnimationFrame* to the animation at the given index.
- *setFrame( frame `AnimationFrame`, index `number` )* `void` Sets the *AnimationFrame* of the animation at the given index.
- *removeFrame( index `number` )* `void` Removes the frame from the *AnimationFrame* at the given index.

## Audio

- *Audio( filepath `string`, type `string` )*

Represents an audio file. Requires a type of either:

- "*static*": Statically loads the audio into memory. Preferred for small sound files, as larger files will block the program.
- "*stream*": Streams a portion of the audio into memory at a time. Preferred for larger music files.

### Properties

- *playing* `boolean` Is the audio playing?
- *paused* `boolean` Is the audio paused?
- *looping* `boolean` Does the audio loop?
- *cursor* `number` The cursor (i.e. current position) of the audio, in seconds.
- *length* `number` The length of the audio, in seconds.
- *pan* `number` Gets/sets the amount of panning in the audio. Accepts a value in between -1.0 and 1.0, and defaults at 0.0.
- *pitch* `number` Gets/sets the pitch of the audio. Accepts any value above 0.0, and defaults at 1.0.
- *position* `Vec2` Gets/sets the position of the audio.
- *volume* `number` Gets/sets the volume. Accepts any value above 0.0 and 1.0, with higher values amplifying the volume.

### Functions

- *play()* `void` Plays the audio.
- *stop()* `void` Stops the audio.
- *pause()* `void` Pauses the audio.
- *rewind()* `void` Rewinds the audio to its starting point.
- *seek( time `number` )* `void` Moves the cursor to the given point in the audio, in milliseconds (ms).

## Font

Manages a font for a *GameWindow*.

### Functions

- *characterSize( fontSize `number` )* `Ivec2` Returns the size of a character for a given font size, in pixels (px).

## Image

Manages a texture that is drawn by a *Background*.

### Properties

- *size* `Ivec2` The size of the image, in pixels (px).

## ShaderProgram

Manages the shader that renders to a *GameWindow*.

The *setUniform* function takes the following data types as an input value:

- number
- Ivec2
- Vec2
- Ivec3
- Vec3
- Ivec4
- Vec4

### Functions

- *setUniform( name `string`, value `any` )* `void` Sets the uniform in the shader with the given value.
