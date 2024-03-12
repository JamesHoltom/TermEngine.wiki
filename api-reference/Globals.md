# Global Functions / Variables

## Init

*Init()* `boolean`

Fires when TermEngine has initialised.

If *false* is returned here, the application will close.

## Loop

*Loop( timestep `number` )* `void`

Fires every frame.

## Quit

*Quit()* `void`

Fires when the user closes TermEngine.

---

- *getIndexFromPosition( size `Ivec2`, position `Ivec2` )* `number` Returns the data index for the given position.
- *getPositionFromIndex( size `Ivec2`, index `number` )* `Ivec2` Returns the position for the given data index.
- *getRowColFromPosition( position `Ivec2` )* `Ivec2` Returns the row/column for the given position.
- *getPositionFromRowCol( rowcol `Ivec2` )* `Ivec2` Returns the position for the given row/column.
- *getRowColFromIndex( size `Ivec2`, index `number` )* `Ivec2` Returns the row/column for the given data index.
- *getRowColFromIndex( character_map `CharacterMap`, index `number` )* `Ivec2` Returns the row/column for the given data index.
- *getRowColFromIndex( object `GameObject`, index `number` )* `Ivec2` Returns the row/column for the given data index.
- *getRowColFromIndex( frame `AnimationFrame`, index `number` )* `Ivec2` Returns the row/column for the given data index.
- *getRowColFromIndex( scene `GameScene`, index `number` )* `Ivec2` Returns the row/column for the given data index.
- *getRowColFromIndex( window `GameWindow`, index `number` )* `Ivec2` Returns the row/column for the given data index.
- *getIndexFromRowCol( size `Ivec2`, rowcol `Ivec2` )* `number` Returns the data index for the given row/column.
- *getIndexFromRowCol( character_map `CharacterMap`, rowcol `Ivec2` )* `number` Returns the data index for the given row/column.
- *getIndexFromRowCol( object `GameObject`, rowcol `Ivec2` )* `number` Returns the data index for the given row/column.
- *getIndexFromRowCol( frame `AnimationFrame`, rowcol `Ivec2` )* `number` Returns the data index for the given row/column.
- *getIndexFromRowCol( scene `GameScene`, rowcol `Ivec2` )* `number` Returns the data index for the given row/column.
- *getIndexFromRowCol( window `GameWindow`, rowcol `Ivec2` )* `number` Returns the data index for the given row/column.
- *getEventListenerById( id `number` )* `EventListener` Returns the *EventListener* with the given ID.
- *getGameObjectById( id `number` )* `GameObject` Returns the *GameObject* with the given ID.
- *getTimedFunctionById( id `number` )* `TimedFunction` Returns the *TimedFunction* with the given ID.
- *getGameSceneByName( name `string` )* `GameScene` Returns the *GameScene* with the given name.

## audio

- *audio.play( filepath `string` )* `void` Loads an audio file directly and plays it, without making it a resource. Useful for small sound clips.
- *audio.stopAll()* `void` Stops all *Audio* resources.
- *masterVolume* `number` The master audio volume.

## characters

- *characters.NO_CHARACTER* `Character` Represents a *Character* having no character.
- *characters.DEFAULT_FOREGROUND_COLOUR* `Vec4` The default foreground colour for *Character*s.
- *characters.DEFAULT_BACKGROUND_COLOUR* `Vec4` The default background colour for *Character*s.

## clipboard

- *clipboard.isFilled()* `boolean` Returns if there is data in the clipboard.
- *clipboard.get()* `string` Returns the data in the clipboard.
- *clipboard.set( data `string` )* Copies the given data to the clipboard.

## closeBehaviour

**NB**: The default window cannot be configured to use any value other than *QUIT*.

- *HIDE* `number` Configures a *GameWindow* to hide itself (i.e. calling *Hide()*) when the user closes it.
- *CLOSE* `number` Configures a *GameWindow* to close (i.e. calling *Close()*) when the user closes it.
- *QUIT* `number` Configures a *GameWindow* to quit the program (i.e. calling *Quit()*) when the user closes it.

## fps

- *fps.print()* `void` Prints framerate information to the log.
- *fps.getAverage()* `number` Returns the average framerate of the program.
- *fps.usingTarget()* `boolean` Returns if a target framerate is set.
- *fps.target()* `number` Returns the target framerate, or *0* if disabled.
- *fps.target( target `number` )* `void` Sets the target framerate. Setting it to *0* will disable the target framerate.
- *fps.getFrames()* `number` Returns the number of frames since the program started.

## filesystem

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
- *mouse.isDown( button `number` )* `boolean` Checks if a button is being held down.
- *mouse.isPressed( button `number` )* `boolean` Checks if a button has been pressed.
- *mouse.isReleased( button `number` )* `boolean` Checks if a button has been released.
- *mouse.getPosition()* `Ivec2` Returns the position of the mouse, in pixels (px).
- *mouse.getMovement()* `Ivec2` Returns the amount of mouse movement since the last frame, in pixels (px).

## project

- *project.load( filepath `string` )* `void` Unloads the current project and loads the project at the given filepath.
- *project.reload()* `void` Unloads and reloads the current project.

## resources

- *resources.remove( name `Animation|Audio|Background|Font|ShaderProgram|string` )* `void` Removes the given resource.

## textInput

- *textInput.isActive()* `boolean` Returns if "text input" mode is active.
- *textInput.start()* `void` Enables "text input" mode.
- *textInput.stop()* `void` Disables "text input" mode.

## window

- *window.vsync()* `boolean` Returns if vsync is enabled (i.e. is the frame rate tied to the user monitor's refresh rate?).
- *window.vsync( \[flag `boolean`\] )* `void` Sets if vsync is enabled/disabled.
