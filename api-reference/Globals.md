# Global Functions / Variables

## Init

*Init()* `boolean`

Fires when TermEngine has initialised.

If *false* is returned here, the application will close.

## Loop

*Loop( timestep `number` )* `void`

Fires every frame.

## Quit

*Quit()* `boolean`

Fires when the user closes TermEngine.

If *false* is returned here, the application will not close.

---

- *getIndexFromPosition( size `ivec2`, position `ivec2` )* `number` Returns the data index for the given position.
- *getRowColFromPosition( position `ivec2` )* `ivec2` Returns the row/column for the given position.
- *getPositionFromIndex( size `ivec2`, index `number` )* `ivec2` Returns the position for the given data index.
- *getRowColFromIndex( size `ivec2`, index `number` )* `ivec2` Returns the row/column for the given data index.
- *getIndexFromRowCol( size `ivec2`, rowcol `ivec2` )* `number` Returns the data index for the given row/column.
- *getPositionFromRowCol( rowcol `ivec2` )* `ivec2` Returns the position for the given row/column.

## audio

- *audio.trigger( filepath `string` )* `void` Plays an audio file, without making it a resource.

## characters

- *characters.NO_CHARACTER* `Character` Represents a *Character* having no character.
- *characters.DEFAULT_FOREGROUND_COLOUR* `vec4` The default foreground colour for *Character*s.
- *characters.DEFAULT_BACKGROUND_COLOUR* `vec4` The default background colour for *Character*s.

## debug_info

- *debug_info.get( option `number`, line `number` )* `string` Returns the stringified list of debugging information. *line* can be used to scroll through the list.
- *debug_info.getCount()* `number` Returns the number of items of debugging information.
- *debug_info.getLineCount()* `number` Returns the total number of lines of debugging information.

## font

- *font.load( filepath `string` )* `FontAtlas` Loads a *FontAtlas* with the given filepath.
- *font.getDefaultPath()* `string` Returns the path to the default font.
- *font.getDefaultSize()* `number` Returns the default font size.
- *font.tabSize* `number` The number of spaces that represent a tab.

## fps

- *fps.print()* `void` Prints framerate information to the log.
- *fps.getAverage()* `number` Returns the average framerate of the program.
- *fps.usingTarget()* `boolean` Returns if a target framerate is set.
- *fps.getTarget()* `number` Returns the target framerate, or *0* if disabled.
- *fps.setTarget( target `number` )* `void` Sets the target framerate. Setting it to *0* will disable the target framerate.
- *fps.getFrames()* `number` Returns the number of frames since the program started.

## fs

- *fs.read( filename `string` )* `string` Reads and returns the contents of the given file.
- *fs.write( filename `string`, data `string`, append `boolean` )* `void` Writes (and optionally appends) data to the given file.
- *fs.exists( filename `string` )* `boolean` Checks if the given file exists.
- *fs.getFiles( directory `string` )* `array` Returns a list of files in the given *directory*, relative to the project path.
- *fs.getFolders( directory `string` )* `array` Returns a list of folders in the given *directory*, relative to the project path.

## keyboard

- *keyboard.isDown( key `string` )* `boolean` Checks if a key is being held down.
- *keyboard.isPressed( key `string` )* `boolean` Checks if a key has been pressed.
- *keyboard.isReleased( key `string` )* `boolean` Checks if a key has been released.

## mouse

- *mouse.LEFT* `number` Represents the left mouse button.
- *mouse.MIDDLE* `number` Represents the middle mouse button.
- *mouse.RIGHT* `number` Represents the right mouse button.
- *mouse.getPosition* `ivec2` Returns the position of the mouse, in pixels (px).
- *mouse.getMovement* `ivec2` Returns the amount of mouse movement since the last frame, in pixels (px).
- *mouse.isDown( button `number` )* `boolean` Checks if a button is being held down.
- *mouse.isPressed( button `number` )* `boolean` Checks if a button has been pressed.
- *mouse.isReleased( button `number` )* `boolean` Checks if a button has been released.

## view

- *view.getPosition()* `vec2` Returns the position of the view in the window.
- *view.setPosition( position `vec2` )* `void` Sets the position of the view in the window.
- *view.getSize()* `ivec2` Returns the size of the view, in rows/columns.
- *view.setSize( size `ivec2` )* `void` Sets the size of the view, in rows/columns.

## window

- *window.vsync* `boolean` Represents if vsync is enabled (i.e. is the frame rate tied to the user monitor's refresh rate?).
