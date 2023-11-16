# Game Objects

## Base Object

All object-type classes derive from a base class with the following properties and methods.

Any objects that have the *active* flag set to `false` will not render, and will not be updated.

### Properties

- *id* `number` `readonly` The ID of the object.
- *type* `string` The type of the object.
- *active* `boolean` Is the object active, i.e. being rendered and updated?

### Functions

- *release()* `void` Marks the object for removal at the end of the frame.
- *preventRelease()* `void` Un-marks the object for removal.

---

## GameObject

- *GameObject( position `ivec2`, size `ivec2`, [ game_scene `string` ] )*

Represents an object on the screen, containing a set of *Character*s.

If the game scene is not passed, the default game scene is used.

**NB**: Any *Character*s with an empty character (i.e. '') are not drawn, background colour and all.  To render the background colour, set the character to a space (i.e. ' ').

### Properties

- *position* `ivec2` The position of the object in the window.
- *layer* `number` The layer (or Z-index) for this object. Objects on higher layers will be rendered on top of those with lower values.
- *characterMap* `CharacterMap` The *Character* data in the object.
- *hovering* `boolean` Is the mouse currently hovering over this object?
- *animation* `AnimationState` The *AnimationState* for this object.
- *gameScene* `GameScene` The *GameScene* this object renders on.

### Functions

- *set( func( data `table`, index `number` ) => `Character` )* `void` Runs a user-defined function to set the *Character*s in the list of data.
- *moveToGameScene( game_scene `GameScene` )* `void` Moves the object to the given *GameScene*.
- *copyToGameScene( game_scene `GameScene` )* `GameObject` Copies the object to the given *GameScene* and returns it.

## TimedFunction

- *TimedFunction( delay `number`, started `boolean`, repeat `boolean`, callback `function` )*

Used to delay the execution of a function by a set amount of time.

**NB**: The *started* parameter is used to set the *active* flag on this object.

### Properties

- *delay* `number` The amount of time before the function is called, in milliseconds (ms).
- *repeat* `boolean` Will the function be called more than once?
- *timesRepeated* `number` The number of times this function has been called.

---

The following classes are Lua-made implementations of *GameObject*.

## BoxObject

- *BoxObject( position `Ivec2`, size `Ivec2`, game_scene `string` )*

Implements the *GameObject* usertype to make drawing boxes simpler.

### Properties

- *id* `number` The ID of the object.
- *position* `Ivec2` The position of the object in the *GameScene*.
- *size* `Ivec2` The size of the object, in rows/columns.
- *active* `boolean` Is this object active?
- *fill* `Character` The character used for the fill of a box.
- *outline* `Character` The character used for the outline of a box.

### Functions

- *hasOutline()* `boolean` Does the object have an outline?
- *unsetOutline()* `void` Removes the outline from the object.
- *release()* `void` Destroys the object and removes it from the *GameScene*.

## InputObject

- *InputObject( position `Ivec2`, size `Ivec2`, game_scene `string` )*

Implements the *GameObject* usertype to make user input simpler.

### Properties

- *id* `number` The ID of the object.
- *position* `Ivec2` The position of the object in the *GameScene*.
- *size* `Ivec2` The size of the object, in rows/columns.
- *active* `boolean` Is this object active?
- *hovering* `boolean` Is the mouse hovering over this object?
- *label* `string` The label of the input. This is shown when there is no input value.
- *value* `string` The input value.
- *cursor* `number` The position of the cursor.

### Functions

- *doHoverEvent( event `table` )* `void` Updates the object with data from `object_hover` events.
- *doClickEvent( event `table` )* `void` Updates the object with data from `mouse_down` events.
- *doKeyEvent( event `table` )* `void` Updates the object with data from `key_down` events.
- *doTextEvent( event `table` )* `void` Updates the object with data from `text_input` events.
- *release()* `void` Destroys the object and removes it from the *GameScene*.

## LineObject

- *LineObject( start `Ivec2`, end `Ivec2`, character `Character`, game_scene `string` )*

Implements the *GameObject* usertype to make drawing lines simpler.

### Properties

- *id* `number` The ID of the object.
- *position* `Ivec2` The position of the object in the *GameScene*.
- *size* `Ivec2` The size of the object, in rows/columns.
- *active* `boolean` Is this object active?
- *startPosition* `Ivec2` The starting position of the line.
- *endPosition* `Ivec2` The ending position of the line.
- *character* `Character` The character used to draw the line.

### Functions

- *release()* `void` Destroys the object and removes it from the *GameScene*.

## MenuObject

- *MenuObject( position `Ivec2`, game_scene `string` )*

Implements the *GameObject* usertype to make menus simpler to setup.

### Properties

- *id* `number` The ID of the object.
- *position* `Vec2` The position of the object in the *GameScene*.
- *size* `Ivec2` The size of the object, in rows/columns.
- *options* `table` Returns the list of *MenuOption*s in the object.
- *selected_option* `number` The index of the *MenuOption* being hovered over.
- *use_keys* `boolean` Can the arrow keys be used to navigate the menu?

### Functions

- *addOption( _index `number`, _params `table` )* `void` Adds an option to the specified index. *_params* takes a *title* and a *callback*.
- *removeOption( _index `number` )* Removes an option from the object with the given index.
- *doKeyEvent( event `table` )* `void` Updates the object with data from `key_down` events.
- *release()* `void` Destroys the object and removes it from the window.

## TextObject

- *TextObject( position `Ivec2`, size `Ivec2`, game_scene `string` )*

Implements the *GameObject* usertype to make writing text simpler.

### Properties

- *id* `number` The ID of the object.
- *position* `Ivec2` The position of the object in the *GameScene*.
- *size* `Ivec2` The size of the object, in rows/columns.
- *active* `boolean` Is this object active?
- *text* `string` The text being rendered to the object.
- *fit_text* `boolean` Does the background colour fill the object bounds fully, or up to the text?
- *tab_size* `number` The number of spaces that make up a tab (i.e. *\t*) character.
- *fg_colour* `Vec3` The colour to use when rendering the text.
- *bg_colour* `Vec3` The colour to use when rendering the background.

### Functions

- *release()* `void` Destroys the object and removes it from the window.
