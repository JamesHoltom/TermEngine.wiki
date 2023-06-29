# Todo List

## Repo

- Finish tutorial guide & examples.
- Update the API documentation.
- Update the README.
- Write up a full testing plan.
- Finish Sudoku game.
- Finish Minesweeper.
  - Implement flood-fill for revealing empty tiles.
  - Add keybinds for starting new game, resizing board, etc.

## Code

- Add *CharacterSet*, *FontAtlas*, *GameScene*, *AnimationFrame* and *AnimationState* to the serialisation functions.
- Create form-related objects:
  - *InputObject*
  - *NumberInputObject*
  - *SliderObject*
  - *2DSliderObject*
  - *RadioObject*
  - *CheckboxObject*
  - *ButtonObject*
  - *TabMenuObject*
- Add the following features to *SetText* and *SetMenuOptions*:
  - Text alignment
  - RTL support
  - Overflow control

## Post 1.0

- Add bindable key-actions (can do this via Lua).
- Add support to set offset, rotation and scale of individual *Character*s.
- Add manipulation options to the debug window.
- Implement sound groups & effects.
- Add gamepad support.
- Add HTTP + URL support.
- Add project-level config files for setting the default scene parameters, etc.

## Considerations

- Add support for GLM matrix types in Lua.
- Add support for using a tileset, instead of a font.
- Add the concept of *Particle*s.
- Implement array uniforms in *ShaderProgram*.
- Add multithreading for rendering/scripts.
