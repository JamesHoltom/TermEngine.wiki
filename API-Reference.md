# API Reference

## Data Types

### ivec2

- *ivec2()*
- *ivec2( xy `number` )*
- *ivec2( x `number`, y `number` )*
- *ivec2( vector `vec2` )*
- *ivec2( vector `ivec2` )*

A 2-dimensional vector, that takes integer numbers.

#### Parameters

- *x* `number` The X component.
- *y* `number` The y component.

#### Functions

- *abs()* `ivec2` Returns the vector, with the components converted to their absolute values.

### vec2

- *vec2()*
- *vec2( xy `number` )*
- *vec2( x `number`, y `number` )*
- *vec2( vector `vec2` )*
- *vec2( vector `ivec2` )*

A 2-dimensional vector, that takes floating-point numbers.

#### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.

#### Functions

- *floor()* `vec2` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `vec2` Returns the vector, with the components rounded up to their integer values.
- *round()* `vec2` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `vec2` Returns the vector, with the components converted to their absolute values.

### ivec3

- *ivec3()*
- *ivec3( xyz `number` )*
- *ivec3( x `number`, y `number`, z `number` )*
- *ivec3( xy `ivec2`, z `number` )*
- *ivec3( vector `ivec3` )*

A 3-dimensional vector, that takes integer numbers.

#### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

#### Functions

- *abs()* `ivec3` Returns the vector, with the components converted to their absolute values.

### vec3

- *vec3()*
- *vec3( xyz `number` )*
- *vec3( x `number`, y `number`, z `number` )*
- *vec3( xy `vec2`, z `number` )*
- *vec3( vector `vec3` )*

A 3-dimensional vector, that takes floating-point numbers.

#### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

#### Functions

- *floor()* `vec3` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `vec3` Returns the vector, with the components rounded up to their integer values.
- *round()* `vec3` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `vec3` Returns the vector, with the components converted to their absolute values.

### ivec4

- *ivec4()*
- *ivec4( xyzw `number` )*
- *ivec4( x `number`, y `number`, z `number`, w `number` )*
- *ivec4( xy `ivec2`, z `number`, w `number` )*
- *ivec4( xy `ivec2`, zw `ivec2` )*
- *ivec4( xyz `ivec3`, w `number` )*
- *ivec4( vector `ivec4` )*

A 4-dimensional vector, that takes integer numbers.

#### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *w* `number` The W component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.
- *a* `number` Alias for *w*.

#### Functions

- *abs()* `ivec4` Returns the vector, with the components converted to their absolute values.

### vec4

- *vec4()*
- *vec4( xyzw `number` )*
- *vec4( x `number`, y `number`, z `number`, w `number` )*
- *vec4( xy `vec2`, z `number`, w `number` )*
- *vec4( xy `vec2`, zw `vec2` )*
- *vec4( xyz `vec3`, w `number` )*
- *vec4( vector `vec4` )*

A 4-dimensional vector, that takes floating-point numbers.

#### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *w* `number` The W component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.
- *a* `number` Alias for *w*.

#### Functions

- *floor()* `vec4` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `vec4` Returns the vector, with the components rounded up to their integer values.
- *round()* `vec4` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `vec4` Returns the vector, with the components converted to their absolute values.

## Classes

### Audio

- *Audio( filepath `string`, type `string` )*

Represents an audio file. Requires a type of either:

- "*static*": Statically loads the audio into memory. Preferred for small sound files, as larger files will block the program.
- "*stream*": Streams a portion of the audio into memory at a time. Preferred for larger music files.

#### Properties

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

#### Functions

- *play()* `void` Plays the audio.
- *stop()* `void` Stops the audio.
- *pause()* `void` Pauses the audio.
- *rewind()* `void` Rewinds the audio to its starting point.
- *seek( time `number` )* `void` Moves the cursor to the given point in the audio, in milliseconds (ms).
- *release()* `void` Destroys the audio resource.

### Character

- *Character()*
- *Character( character `Character` )*
- *Character( character `string`, foreground_colour `vec3`, background_colour `vec3` )*

Represents a character on the window, with its foreground/background colours.

#### Properties

- *character* `string` The character assigned to this character.
- *foreground_colour* `vec3` The text colour of the character.
- *background_colour* `vec3` The background colour of the character.

### CharacterMap

Holds the list of characters for a *GameScene*.

#### Properties

- *character* `string` The character assigned to this character.
- *foreground_colour* `vec3` The text colour of the character.
- *background_colour* `vec3` The background colour of the character.

### EventListener

- *EventListener( event_type `string`, callback( self `userdata`, data `table` ) => `void` )*

Listens for events, and triggers a callback function when that event is emitted.

Callback functions are defined with the following parameters:

- *self* `userdata` A reference to the event listener.
- *data* `table` The data passed to the event.

#### Properties

- *active* `boolean` Is the event listener actively listening for events?
- *type* `string` The type of event being listened for.

#### Functions

- *trigger( data `table` )* `void` Emits the event with the given data.
- *release()* `void` Destroys the event listener.

### Object

- *Object( position `ivec2`, size `ivec2` )*

Represents an object, or a collection of *Character*s.

**NB**: Any *Character*s with an empty character (i.e. '') are not drawn, background colour and all.  To render the background colour, set the character to a space (i.e. ' ').

#### Properties

- *position* `ivec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *active* `boolean` Is this object active?
- *data* `table` Returns the *Character* data in the object.

#### Functions

- *set( func( data `table`, index `number`, character `Character` ) => `void` )* `void` Runs a user-defined function on every *Character* in the object.
- *release()* `void` Destroys the object and removes it from the window.

### BoxObject

- *BoxObject( position `ivec2`, size `ivec2` )*

Built on top of *Object* to make drawing boxes simpler.

#### Properties

- *position* `ivec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *active* `boolean` Is this object active?
- *fill* `Character` The character used for the fill of a box.
- *outline* `Character` The character used for the outline of a box.

#### Functions

- *hasOutline()* `boolean` Does the object have an outline?
- *unsetOutline()* `void` Removes the outline from the object.
- *release()* `void` Destroys the object and removes it from the window.

### TextObject

- *TextObject( position `ivec2`, size `ivec2` )*

Built on top of *Object* to make writing text simpler.

#### Properties

- *position* `ivec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *active* `boolean` Is this object active?
- *text* `string` The text being rendered to the object.
- *fit_text* `boolean` Does the background colour fill the object bounds fully, or up to the text?
- *fg_colour* `vec3` The colour to use when rendering the text.
- *bg_colour* `vec3` The colour to use when rendering the background.

#### Functions

- *release()* `void` Destroys the object and removes it from the window.

### MenuOption

- *MenuOption( title `string`, callback `function` )*

Represents an option in a *MenuObject*.

#### Properties

- *title* `string` The title of the option.
- *hovering* `boolean` Is this option being hovered over?
- *fg_colour* `vec3` The default colour of the option text.
- *bg_colour* `vec3` The default colour of the option background.
- *fg_colour_hover* `vec3` The colour of the option text when hovered over.
- *bg_colour_hover* `vec3` The colour of the option background when hovered over.

#### Functions

- *fire()* `void` Triggers the callback function for this option.

### MenuObject

- *MenuObject( position `vec2` )*

Built on top of *Object* to make menus simpler to setup.

#### Properties

- *position* `vec2` The position of the object in the window.
- *size* `ivec2` The number of rows/columns that represent the object.
- *active* `boolean` Is this object active?
- *option_size* `ivec2` The size of each option.
- *options* `table` Returns the list of *MenuOption*s in the object.
- *active_object* `MenuObject` Returns the *MenuOption* being hovered over.
- *active_option* `number` The index of the *MenuOption* being hovered over.

#### Functions

- *addOption( _index `number`, _params `table` )* `void` Adds an option to the specified index. *_params* takes a *title* and a *callback*.
- *removeOption( _index `number` )* Removes an option from the object with the given index.
- *release()* `void` Destroys the object and removes it from the window.

### Timer

- *Timer()*

Used to measure the duration of time between when the *Timer* is started/paused/stopped.

#### Properties

- *started* `boolean` Is the timer running?
- *paused* `boolean` Is the timer paused?
- *duration* `number` The amount of time the timer has been running for, in milliseconds (ms).
- *paused_duration* `number` The amount of time the timer has been paused for, in milliseconds (ms).

#### Functions

- *start()* `void` Starts the timer.
- *stop()* `void` Stops the timer.
- *pause()* `void` Pauses the timer.
- *resume()* `void` Resumes the timer.
- *intervalMs()* `number` Returns the amount of time, in milliseconds (ms), since the timer was started or since this function was last called.
- *intervalSecs()* `number` Returns the amount of time, in seconds, since the timer was started or since this function was last called.

## Functions / Variables

### Init

*Init()* `boolean`

Fires when TermEngine has initialised.

If *false* is returned here, the application will close.

### Loop

*Loop( timestep `number` )* `void`

Fires every frame.

### Quit

*Quit()* `boolean`

Fires when the user closes TermEngine.

If *false* is returned here, the application will not close.

### audio

- *audio.trigger( filepath `string` )* `void` Plays an audio file, without making it a resource.
- *audio.count()* `number` Returns the number of loaded audio resources.
- *audio.exists( filepath `string` )* `boolean` Checks if a resource exists at the given filepath.

### background

- *background.set( filepath `string` )* `void` Sets the background image to display in the back of the window.
- *background.remove()* `void` Removes the background image.

### event

- *event.countListeners( type `string` )* `number` Returns the number of created listeners for the given event type.
- *event.clearListeners( type `string` )* `void` Destroys all listeners for the given event type.
- *event.getListenerTypes()* `table` Returns a list of event types with event listeners attached.

#### font

- *font.set( filepath `string`, size `number` )* `void` Sets the font to use when rendering *Character*s.
- *font.isSquare()* `boolean` Checks if *Character*s will be rendered as squares (equal to the font height), or to fit the font.
- *font.getPath()* `string` Returns the path to the font in use.
- *font.getSize()* `number` Returns the font size, in pixels (px).
- *font.getCharacterSize()* `ivec2` Returns the size of a character's texture, in pixels (px).
- *font.setCharacterSize()* `void` Sets the size to render a character at, in pixels (px).
- *font.resetCharacterSize()* `void` Resets the texture size to the default for the font.
- *font.getDefaultPath()* `string` Returns the path to the default font.
- *font.getDefaultSize()* `number` Returns the default font size.
- *font.getTabSize* `number` Returns the number of spaces that represent a tab.

#### fps

- *fps.print()* `void` Prints framerate information to the log.
- *fps.getAverage()* `number` Returns the average framerate of the program.
- *fps.usingTarget()* `boolean` Returns if a target framerate is set.
- *fps.getTarget()* `number` Returns the target framerate, or *0* if disabled.
- *fps.setTarget( target `number` )* `void` Sets the target framerate. Setting it to *0* will disable the target framerate.
- *fps.getFrames()* `number` Returns the number of frames since the program started.

#### fs

- *fs.read( filename `string` )* `string` Reads and returns the contents of the given file.
- *fs.write( filename `string`, data `string`, append `boolean` )* `void` Writes (and optionally appends) data to the given file.
- *fs.exists( filename `string` )* `boolean` Checks if the given file exists.
- *fs.getFiles( directory `string` )* `array` Returns a list of files in the given *directory*, relative to the project path.
- *fs.getFolders( directory `string` )* `array` Returns a list of folders in the given *directory*, relative to the project path.

### characters

- *characters.NO_CHARACTER* `string` Represents a *Character* having no character.
- *characters.DEFAULT_FOREGROUND_COLOUR* `vec3` The default text colour for *Character*s.
- *characters.DEFAULT_BACKGROUND_COLOUR* `vec3` The default background colour for *Character*s.

### keyboard

- *keyboard.isDown( key `string` )* `boolean` Checks if a key is being held down.
- *keyboard.isPressed( key `string` )* `boolean` Checks if a key has been pressed.
- *keyboard.isReleased( key `string` )* `boolean` Checks if a key has been released.

### mouse

- *mouse.LEFT* `number` Represents the left mouse button.
- *mouse.MIDDLE* `number` Represents the middle mouse button.
- *mouse.RIGHT* `number` Represents the right mouse button.
- *mouse.getPosition* `ivec2` Returns the position of the mouse, in pixels (px).
- *mouse.getMovement* `ivec2` Returns the amount of mouse movement since the last frame, in pixels (px).
- *mouse.isDown( button `number` )* `boolean` Checks if a button is being held down.
- *mouse.isPressed( button `number` )* `boolean` Checks if a button has been pressed.
- *mouse.isReleased( button `number` )* `boolean` Checks if a button has been released.

### objects

- *objects.getCount()* `number` Returns the number of created objects.
- *objects.isDirty()* `boolean` Returns if any objects are dirty, and require a redraw.
- *objects.dirty()* `void` Forces an update of all objects, redrawing them to the window.

#### project

- *project.load( directory `string` )* `void` Loads the project at the given directory.
- *project.reload()* `void` Reloads the current project.

### view

- *view.getPosition()* `vec2` Returns the position of the view in the window.
- *view.setPosition( position `vec2` )* `void` Sets the position of the view in the window.
- *view.getSize()* `ivec2` Returns the size of the view, in rows/columns.
- *view.setSize( size `ivec2` )* `void` Sets the size of the view, in rows/columns.

### window

- *window.getPosition()* `ivec2` Returns the position of the window.
- *window.setPosition( position `ivec2` )* `void` Sets the position of the window.
- *window.centerPosition()* `void` Centers the window to the monitor.
- *window.getSize()* `ivec2` Returns the size of the window, in pixels (px).
- *window.setSize( size `ivec2` )* `void` Sets the size of the window, in pixels (px).
- *window.fitToView()* `void` Fits the window size to the size of the view.
- *window.isResizable()* `boolean` Can the window be resized by the user?
- *window.setResizable( flag `boolean` )* `void` Sets if the window can be resized by the user.
- *window.isMinimised()* `boolean` Is the window minimised?
- *window.isMaximised()* `boolean` Is the window maximised?
- *window.minimise()* `void` Minimises the window.
- *window.maximise()* `void` Maximises the window.
- *window.restore()* `void` Restores the window to its original size (before being minimised/maximised).
- *window.isCaptured()* `boolean` Is the window capturing mouse input?
- *window.setCapture( flag `boolean` )* `void` Sets if the window should capture mouse input.
- *window.getClearColour()* `vec3` Returns the colour used to clear the window before rendering.
- *window.setClearColour( colour `vec3` )* `void` Sets the colour to clear the window with before rendering.
- *window.isVsync()* `boolean` Returns if vsync is enabled (i.e. is the frame rate tied to the user monitor's refresh rate?).
- *window.setVsync( flag `boolean` )* `void` Sets if vsync is enabled.

### wireframe

- *wireframe.enable()* `void` Enables wireframe mode. For debugging purposes.
- *wireframe.disable()* `void` Disables wireframe mode.

### Other functions

- *getIndexFromPosition( size `ivec2`, position `ivec2` )* `number` Returns the data index for the given position.
- *getRowColFromPosition( position `ivec2` )* `ivec2` Returns the row/column for the given position.
- *getPositionFromIndex( size `ivec2`, index `number` )* `ivec2` Returns the position for the given data index.
- *getRowColFromIndex( size `ivec2`, index `number` )* `ivec2` Returns the row/column for the given data index.
- *getIndexFromRowCol( size `ivec2`, rowcol `ivec2` )* `number` Returns the data index for the given row/column.
- *getPositionFromRowCol( rowcol `ivec2` )* `ivec2` Returns the position for the given row/column.

## Event Types

### key_down

Fires when the player presses a key.

#### Data Properties

- *key* `string` The name of the key being pressed.
- *alt* `boolean` Is the left/right Alt key also being pressed?
- *ctrl* `boolean` Is the left/right Ctrl key also being pressed?
- *shift* `boolean` Is the left/right Shift key also being pressed?
- *gui* `boolean` Is the Windows key also being pressed?
- *capslock* `boolean` Is CapsLock enabled?
- *numlock* `boolean` Is NumLock enabled?
- *scrolllock* `boolean` Is ScrollLock enabled?

### key_up

Fires when the player releases a key.

#### Data Properties

- *key* `string` The name of the key being pressed.
- *alt* `boolean` Is the left/right Alt key also being pressed?
- *ctrl* `boolean` Is the left/right Ctrl key also being pressed?
- *shift* `boolean` Is the left/right Shift key also being pressed?
- *gui* `boolean` Is the Windows key also being pressed?
- *capslock* `boolean` Is CapsLock enabled?
- *numlock* `boolean` Is NumLock enabled?
- *scrolllock* `boolean` Is ScrollLock enabled?

### mouse_down

Fires when the player presses a button on the mouse.

#### Data Properties

- *button* `number` The button that was pressed. See the [mouse variables](https://github.com/JamesHoltom/TermEngine/wiki/API-Reference#mouse) for button names.
- *clicks* `number` The number of times the button was pressed. I.e. a single click returns 1, and a double click returns 2.
- *position* `ivec2` The position of the mouse when the button was pressed.

### mouse_up

Fires when the player releases a button on the mouse.

#### Data Properties

- *button* `number` The button that was released. See the [mouse variables](https://github.com/JamesHoltom/TermEngine/wiki/API-Reference#mouse) for button names.
- *clicks* `number` The number of times the button was pressed. I.e. a single click returns 1, and a double click returns 2.
- *position* `ivec2` The position of the mouse when the button was released.

### mouse_move

Fires when the player moves the mouse.

#### Data Properties

- *movement* `ivec2` The amount the mouse has moved by.
- *position* `ivec2` The new position of the mouse.

### mouse_scroll

Fires when the player moves the scroll wheel on the mouse.

#### Data Properties

- *movement* `ivec2` The amount the scroll wheel has moved by.

### window_keyboard_focus

Fires when the window gains keyboard focus.

TODO: Explain the difference between mouse and keyboard focus.

### window_keyboard_blur

Fires when the window loses keyboard focus.

TODO: Explain the difference between mouse and keyboard focus.

### window_mouse_focus

Fires when the window gains mouse focus.

TODO: Explain the difference between mouse and keyboard focus.

### window_mouse_blur

Fires when the window loses mouse focus.

TODO: Explain the difference between mouse and keyboard focus.

### window_hidden

Fires when the window is hidden.

TODO: Explain what showing/hiding the window does.

### window_shown

Fires when the window is shown.

TODO: Explain what showing/hiding the window does.

### window_minimised

Fires when the window is minimised.

### window_maximised

Fires when the window is maximised.

### window_restored

Fires when the window is restored to its original size.

### window_moved

Fires when the window is moved.

#### Data Properties

- *position* `ivec2` The new position of the window.

### window_resized

Fires when the window is resized.

#### Data Properties

- *size* `ivec2` The new size of the window.
