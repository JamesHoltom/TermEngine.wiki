# Todo List

## Repo

- Update the API documentation.
- Update the README.

## Code

- Add *CharacterSet*, *FontAtlas*, *GameScene*, *AnimationFrame* and *AnimationState* to the serialisation functions.

## Post 0.9

- Create form-related objects:
  - *InputObject*
  - *NumberInputObject*
  - *SliderObject*
  - *2DSliderObject*
  - *RadioObject*
  - *CheckboxObject*
  - *ButtonObject*
  - *TabMenuObject*
- Review the current API, and address areas of concern. Notably:
  - The conversion functions (i.e. position <-> row-column <-> index) should have an extra parameter on non-*GameScene* types to indicate if the given value is absolute (i.e. relative to the game scene), rather than relative to the object.
  - *GameScene*s should not be tied to *Window*s. This was an oversight, and should be fixed to allow changing *GameScene*s without having to create a new *Window*.
  - *GameObject*s, like *AnimationFrames*, should make use of *CharacterMap*s, rather than a vector of *Character*s.
  - *CharacterMap*s should not have a position value. This only applies to classes like the *GameObject*.
  - Non-project Lua files should likely be compiled into the executable (this depends on the overall filesize).
- Add project-level config files for setting the default scene parameters, etc.

## Post 1.0

- Finish tutorial guide & examples.
- Write up a full testing plan.
- Finish Sudoku game.
- Finish Minesweeper.
  - Implement flood-fill for revealing empty tiles.
  - Add keybinds for starting new game, resizing board, etc.
- Add bindable key-actions (can do this via Lua).
- Investigate where optimisations can be made:
  - Use *std::string_view* or *const char\** to reduce memory allocations.
- Add the following features to *SetText* and *SetMenuOptions*:
  - Text alignment
  - RTL support
  - Overflow control
- Add support to set offset, rotation and scale of individual *Character*s.
- Add manipulation options to the debug window.
- Implement sound groups & effects.
- Add gamepad support.
- Add HTTP + URL support.

## Considerations

- Add support for GLM matrix types in Lua.
- Add support for using a tileset, instead of a font.
- Add the concept of *Particle*s.
- Implement array uniforms in *ShaderProgram*.
- Add multithreading for rendering/scripts.
