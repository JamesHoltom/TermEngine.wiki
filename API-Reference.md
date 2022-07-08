## Data Types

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

### Glyph
- *Glyph( character `string`, foreground_colour `vec3`, background_colour `vec3` )*

Represents a character on the window, combined with its foreground/background colours.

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

### background
- *background.set( filename `string` )* `void` Sets the background image to display in the back of the window.
- *background.remove()* `void` Removes the background image.

### file
- *file.getFileList( directory `string` )* `array` Returns a list of files in the given *directory*, relative to the project path.
- *file.getFolderList( directory `string` )* `array` Returns a list of folders in the given *directory*, relative to the project path.

### font
- *font.set( filename `string`, size `number` )* `void` Sets the font to use when rendering *Glyph*s.
- *font.path()* `string` Gets the path to the font in use.
- *font.size()* `number` Gets the size of the font in use, in pixels (px).
- *font.defaultPath()* `string` Gets the path to the default font.
- *font.defaultSize()* `number` Gets the default font size.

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
