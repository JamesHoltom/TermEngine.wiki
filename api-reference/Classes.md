# C++ Classes

## Background

Displays a background in a *GameScene*.

### Properties

- *position* `ivec2` The position of the background in the *GameScene*, in pixels (px).
- *size* `ivec2` The size of the background in the *GameScene*, in pixels (px).
- *imageSize* `ivec2` The size of the background texture, in pixels (px).
- *colour* `vec4` The colour of the background.

### Functions

- *reset()* `void` Resets the position and size of the background in the *GameScene*.
- *load( filepath `string` )* `void` Loads the background with the given texture, and applies it to the *GameScene*.
- *unload()* `void` Removes the background from the *GameScene*.

## CharacterMap

Holds the list of characters for a *GameScene*.

### Properties

- *position* `ivec2` The position of the character map in the *GameScene*, in pixels (px).
- *size* `ivec2` The size of the character map, in rows/columns.
- *hideEmptyCharacters* `boolean` Should empty characters display their background colour?

## FontAtlas

Manages a font for a *GameScene*.

### Properties

- *filepath* `string` The path to the font file.

### Functions

- *characterSize( fontSize `number` )* `ivec2` Returns the size of a character for a given font size, in pixels (px).

## ShaderProgram

Manages the shader that renders to a *GameScene*.

The *setUniform* function takes the following data types as an input value:

- number
- ivec2
- vec2
- ivec3
- vec3
- ivec4
- vec4

### Properties

- *linked* `boolean` Is the shader program compiled and linked?

### Functions

- *attach( filepath `string` )* `void` Attachs and compiles a GLSL shader stage, loaded from the given file.
- *link()* `void` Links the shader program. Call this after attaching at least the vertex and fragment shader stages.
- *setUniform( name `string`, value `any` )* `void` Sets the uniform in the shader with the given value.

## Timer

- *Timer()*

Used to measure the duration of time between when the *Timer* is started/paused/stopped.

### Properties

- *started* `boolean` Is the timer running?
- *paused* `boolean` Is the timer paused?
- *duration* `number` The amount of time the timer has been running for, in milliseconds (ms).
- *paused_duration* `number` The amount of time the timer has been paused for, in milliseconds (ms).

### Functions

- *start()* `void` Starts the timer.
- *stop()* `void` Stops the timer.
- *pause()* `void` Pauses the timer.
- *resume()* `void` Resumes the timer.
- *intervalMs()* `number` Returns the amount of time, in milliseconds (ms), since the timer was started or since this function was last called.
- *intervalSecs()* `number` Returns the amount of time, in seconds, since the timer was started or since this function was last called.

## Window

Manages the window for a *GameScene*.

### Parameters

- *title* `string` The title that is displayed in the window's titlebar.
- *position* `ivec2` The position of the window in the user's screen, in pixels (px).
- *size* `ivec2` The size of the window, in pixels (px).
- *resizable* `boolean` Can the window be resized by the user?
- *minimised* `boolean` Is the window minimised?
- *maximised* `boolean` Is the window maximised?
- *captured* `boolean` Is the window capturing mouse input?
- *clearColour* `vec4` The colour used to clear the window before rendering.
- *closeBehaviour* `number` Defines how the window should act when the user closes it. See *Values.CLOSE_LOGIC* for possible values.

### Functions

- *centerPosition()* `void` Centers the window within the user's screen.
- *restore()* `void` Restores the window to its original size.
- *show()* `void` Makes the window visible to the user.
- *hide()* `void` Hides the window and it's icon in the taskbar from the user.

---

# C++ Classes - Objects

All object-type classes derive from a base class with the following properties and methods:

## BaseObject

### Properties

- *id* `number` `readonly` The ID of the object.
- *active* `boolean` Is the object active, i.e. being rendered and updated?

### Functions

- *release()* `void` Destroys the object.

## Audio

- *Audio( filepath `string`, type `string` )*

Represents an audio file. Requires a type of either:

- "*static*": Statically loads the audio into memory. Preferred for small sound files, as larger files will block the program.
- "*stream*": Streams a portion of the audio into memory at a time. Preferred for larger music files.

### Properties

- *filepath* `string` The filepath to the audio file.
- *playing* `boolean` Is the audio playing?
- *paused* `boolean` Is the audio paused?
- *looping* `boolean` Does the audio loop?
- *cursor* `number` The cursor (i.e. current position) of the audio, in seconds.
- *length* `number` The length of the audio, in seconds.
- *pan* `number` Gets/sets the amount of panning in the audio. Accepts a value in between -1.0 and 1.0, and defaults at 0.0.
- *pitch* `number` Gets/sets the pitch of the audio. Accepts any value above 0.0, and defaults at 1.0.
- *position* `vec2` Gets/sets the position of the audio.
- *volume* `number` Gets/sets the volume. Accepts any value above 0.0 and 1.0, with higher values amplifying the volume.

### Functions

- *play()* `void` Plays the audio.
- *stop()* `void` Stops the audio.
- *pause()* `void` Pauses the audio.
- *rewind()* `void` Rewinds the audio to its starting point.
- *seek( time `number` )* `void` Moves the cursor to the given point in the audio, in milliseconds (ms).

## EventListener

- *EventListener( event_type `string`, [ game_scene `string` ], callback( self `userdata`, data `table` ) => `void` )*

Listens for events, and triggers a callback function when that event is emitted on the given game scene.

If the game scene is not passed, the default game scene is used.

Callback functions are defined with the following parameters:

- *self* `userdata` A reference to the event listener.
- *data* `table` The data passed to the event.

### Properties

- *type* `string` The type of event being listened for.

### Functions

- *trigger( data `table` )* `void` Emits the event with the given data.

## GameObject

- *GameObject( position `ivec2`, size `ivec2`, [ game_scene `string` ] )*

Represents an object on the screen, containing a set of *Character*s.

If the game scene is not passed, the default game scene is used.

**NB**: Any *Character*s with an empty character (i.e. '') are not drawn, background colour and all.  To render the background colour, set the character to a space (i.e. ' ').

### Properties

- *position* `ivec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *data* `table` Returns the *Character* data in the object.

### Functions

- *set( func( data `table`, index `number` ) => `Character` )* `void` Runs a user-defined function on every *Character* in the object.

## GameScene

- *GameScene( name `string` )*

Displays a window on the user's screen, which other *GameObject*s can render to.

### Properties

- *name* `string` The name of the game scene.
- *background* `Background` The background image displayed behind the game scene.
- *charmap* `CharacterMap` The map of `Character`s rendered to the game scene.
- *font* `FontAtlas`
- *fontSize* `number`
- *backgroundShader* `Shader`
- *textShader* `Shader`
- *window* `Window`

### Functions

- *preventClose()* `void` Prevents the game scene from being closed by user input.
- *resizeToFit()* `void` Resizes the game scene window to fit it's character map.

---

# Lua Classes - Objects

The following classes are Lua-made extensions of *GameObject*.

## BoxObject

- *BoxObject( position `ivec2`, size `ivec2` )*

Built on top of *GameObject* to make drawing boxes simpler.

### Properties

- *position* `ivec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *active* `boolean` Is this object active?
- *fill* `Character` The character used for the fill of a box.
- *outline* `Character` The character used for the outline of a box.

### Functions

- *hasOutline()* `boolean` Does the object have an outline?
- *unsetOutline()* `void` Removes the outline from the object.
- *release()* `void` Destroys the object and removes it from the window.

## TextObject

- *TextObject( position `ivec2`, size `ivec2` )*

Built on top of *GameObject* to make writing text simpler.

### Properties

- *position* `ivec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *active* `boolean` Is this object active?
- *text* `string` The text being rendered to the object.
- *fit_text* `boolean` Does the background colour fill the object bounds fully, or up to the text?
- *fg_colour* `vec3` The colour to use when rendering the text.
- *bg_colour* `vec3` The colour to use when rendering the background.

### Functions

- *release()* `void` Destroys the object and removes it from the window.

## MenuOption

- *MenuOption( title `string`, callback `function` )*

Represents an option in a *MenuObject*.

### Properties

- *title* `string` The title of the option.
- *hovering* `boolean` Is this option being hovered over?
- *fg_colour* `vec3` The default colour of the option text.
- *bg_colour* `vec3` The default colour of the option background.
- *fg_colour_hover* `vec3` The colour of the option text when hovered over.
- *bg_colour_hover* `vec3` The colour of the option background when hovered over.

### Functions

- *fire()* `void` Triggers the callback function for this option.

## MenuObject

- *MenuObject( position `vec2` )*

Built on top of *GameObject* to make menus simpler to setup.

### Properties

- *position* `vec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *active* `boolean` Is this object active?
- *option_size* `ivec2` The size of each option.
- *options* `table` Returns the list of *MenuOption*s in the object.
- *active_object* `MenuObject` Returns the *MenuOption* being hovered over.
- *active_option* `number` The index of the *MenuOption* being hovered over.

### Functions

- *addOption( _index `number`, _params `table` )* `void` Adds an option to the specified index. *_params* takes a *title* and a *callback*.
- *removeOption( _index `number` )* Removes an option from the object with the given index.
- *release()* `void` Destroys the object and removes it from the window.
