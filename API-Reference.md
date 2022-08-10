## Data Types

### ivec2
- *ivec2()*
- *ivec2( xy `number` )*
- *ivec2( x `number`, y `number` )*
- *ivec2( vector `vec2` )*
- *ivec2( vector `ivec2` )*

A 2-dimensional vector, that takes integer numbers.

**Parameters**
- *x* `number` The X component.
- *y* `number` The y component.

### vec2
- *vec2()*
- *vec2( xy `number` )*
- *vec2( x `number`, y `number` )*
- *vec2( vector `vec2` )*
- *vec2( vector `ivec2` )*

A 2-dimensional vector, that takes floating-point numbers.

**Parameters**
- *x* `number` The X component.
- *y* `number` The Y component.

**Functions**
- *floor()* `number` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `number` Returns the vector, with the components rounded up to their integer values.
- *round()* `number` Returns the vector, with the components rounded to the nearest integer values.

### ivec3
- *ivec3()*
- *ivec3( xyz `number` )*
- *ivec3( x `number`, y `number`, z `number` )*
- *ivec3( xy `ivec2`, z `number` )*
- *ivec3( vector `ivec3` )*

A 3-dimensional vector, that takes integer numbers.

**Parameters**
- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

### vec3
- *vec3()*
- *vec3( xyz `number` )*
- *vec3( x `number`, y `number`, z `number` )*
- *vec3( xy `vec2`, z `number` )*
- *vec3( vector `vec3` )*

A 3-dimensional vector, that takes floating-point numbers.

**Parameters**
- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

**Functions**
- *floor()* `number` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `number` Returns the vector, with the components rounded up to their integer values.
- *round()* `number` Returns the vector, with the components rounded to the nearest integer values.

### ivec4
- *ivec4()*
- *ivec4( xyzw `number` )*
- *ivec4( x `number`, y `number`, z `number`, w `number` )*
- *ivec4( xy `ivec2`, z `number`, w `number` )*
- *ivec4( xy `ivec2`, zw `ivec2` )*
- *ivec4( xyz `ivec3`, w `number` )*
- *ivec4( vector `ivec4` )*

A 4-dimensional vector, that takes integer numbers.

**Parameters**
- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *w* `number` The W component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.
- *a* `number` Alias for *w*.

### vec4
- *vec4()*
- *vec4( xyzw `number` )*
- *vec4( x `number`, y `number`, z `number`, w `number` )*
- *vec4( xy `vec2`, z `number`, w `number` )*
- *vec4( xy `vec2`, zw `vec2` )*
- *vec4( xyz `vec3`, w `number` )*
- *vec4( vector `vec4` )*

A 4-dimensional vector, that takes floating-point numbers.

**Parameters**
- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *w* `number` The W component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.
- *a* `number` Alias for *w*.

**Functions**
- *floor()* `number` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `number` Returns the vector, with the components rounded up to their integer values.
- *round()* `number` Returns the vector, with the components rounded to the nearest integer values.

## Classes

### Audio
- *Audio( filepath `string`, type `string` )*

Represents an audio file. Requires a type of either:

- "_static_": Statically loads the audio into memory. Preferred for small sound files, as larger files will block the program.
- "_stream_": Streams a portion of the audio into memory at a time. Preferred for larger music files.

**Parameters**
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

**Functions**
- *play()* `void` Plays the audio.
- *stop()* `void` Stops the audio.
- *pause()* `void` Pauses the audio.
- *resume()* `void` Resumes the audio.
- *release()* `void` Destroys the audio resource.

### Glyph
- *Glyph( character `string`, foreground_colour `vec3`, background_colour `vec3` )*

Represents a character on the window, with its foreground/background colours.

**Parameters**
- *character* `string` The character assigned to this *Glyph*.
- *foreground_colour* `vec3` The text colour of the *Glyph*.
- *background_colour* `vec3` The background colour of the *Glyph*.

### Object
- *Object( position `vec2`, size `ivec2` )*

Represents an object, or a collection of *Glyph*s.

**Parameters**
- *position* `vec2` The position of the *Object* in the window.
- *size* `ivec2` The number of rows/columns that represent the *Object*.
- *active* `boolean` Is this object active?

**Functions**
- *release()* `void` Destroys the object and removes it from the window.

## Events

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

### OnKeyDown
*OnKeyDown( key `string` )* `void`

Fires when a *key* is held down.

### OnKeyPress
*OnKeyPress( key `string` )* `void`

Fires when a *key* has been pressed.

### OnKeyRelease
*OnKeyRelease( key `string` )* `void`

Fires when a *key* has been released.

### OnMouseDown
*OnMouseDown( button `number` )* `void`

Fires when a mouse *button* is held down.

### OnMousePress
*OnMousePress( button `number` )* `void`

Fires when a mouse *button* has been pressed.

### OnMouseRelease
*OnMouseRelease( button `number` )* `void`

Fires when a mouse *button* has been released.

### OnMouseMove
*OnMouseMove( delta `ivec2` )* `void`

Fires when the mouse moves.

## Functions / Variables

### audio
- *audio.trigger( filepath `string` )* `void` Plays an audio file, without making it a resource.
- *audio.count()* `number` Returns the number of loaded audio resources.
- *audio.exists( filepath `string` )* `boolean` Checks if a resource exists at the given filepath.

### background
- *background.set( filepath `string` )* `void` Sets the background image to display in the back of the window.
- *background.remove()* `void` Removes the background image.

### file
- *file.getFileList( directory `string` )* `array` Returns a list of files in the given *directory*, relative to the project path.
- *file.getFolderList( directory `string` )* `array` Returns a list of folders in the given *directory*, relative to the project path.

### font
- *font.set( filepath `string`, size `number` )* `void` Sets the font to use when rendering *Glyph*s.
- *font.isSquare()* `boolean` Checks if *Glyph*s will be rendered as squares (equal to the font height), or to fit the font.
- *font.path()* `string` Gets the path to the font in use.
- *font.size()* `number` Gets the size of the font in use, in pixels (px).
- *font.defaultPath()* `string` Gets the path to the default font.
- *font.defaultSize()* `number` Gets the default font size.
- *font.tabSize* `number` The number of spaces that represent a tab.

### fps
- *fps.print()* `void` Prints framerate information to the log.
- *fps.average()* `number` Returns the average framerate of the program.
- *fps.usingTarget()* `boolean` Returns if a target framerate is set.
- *fps.getTarget()* `number` Returns the target framerate, or *0* if disabled.
- *fps.setTarget( target `number` )* `void` Sets the target framerate. Setting it to *0* will disable the target framerate.
- *fps.frames()* `number` Returns the number of frames since the program started.

### glyphs
- *glyphs.size* `vec2` Returns the size of glyphs, in pixels (px).
- *glyphs.NO_CHARACTER* `string` Represents a *Glyph* having no character.
- *glyphs.DEFAULT_FOREGROUND_COLOUR* `vec3` The default text colour for *Glyph*s.
- *glyphs.DEFAULT_BACKGROUND_COLOUR* `vec3` The default background colour for *Glyph*s.

### keyboard
- *keyboard.isDown( key `string` )* `boolean` Checks if a key is being held down.
- *keyboard.isPressed( key `string` )* `boolean` Checks if a key has been pressed.
- *keyboard.isReleased( key `string` )* `boolean` Checks if a key has been released.

### mouse
- *mouse.LEFT* `number` Represents the left mouse button.
- *mouse.MIDDLE* `number` Represents the middle mouse button.
- *mouse.RIGHT* `number` Represents the right mouse button.
- *mouse.position* `ivec2` The position of the mouse, in pixels (px).
- *mouse.movement* `ivec2` The amount of mouse movement since the last frame, in pixels (px).
- *mouse.isDown( button `number` )* `boolean` Checks if a button is being held down.
- *mouse.isPressed( button `number` )* `boolean` Checks if a button has been pressed.
- *mouse.isReleased( button `number` )* `boolean` Checks if a button has been released.

### objects
- *objects.count()* `number` Returns the number of created objects.
- *objects.dirty()* `void` Forces an update of all objects, redrawing them to the window.
- *objects.is_dirty()* `boolean` 

### random
- *random.get()* `number` Returns a random number between *0* and *1*.
- *random.get( range `number` )* `number` Returns a random number between *0* and `range`.
- *random.get( range `number`, offset `number` )* `number` Returns a random number between `range` and `range + offset`.

### wireframe
- *wireframe.enable()* `void` Enables wireframe mode. For debugging purposes.
- *wireframe.disable()* `void` Disables wireframe mode.
