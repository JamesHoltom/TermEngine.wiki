# Todo List

## Repo

- Update the README.

## Post 0.9

- Write up a full testing plan.
- Fix the default window not hiding/quitting the application after being closed, if other windows exist.
- Create form-related objects:
  - *SliderControl*
  - *2DSliderControl*
  - *RadioControl*
  - *CheckboxControl*
  - *ButtonControl*
  - *TabMenuControl*
- Add option to match *LabelControl* colours wih its associated control.
- Add optional buttons to *NumberControl* to increment/decrement value in steps.
- Add the following features to *SetText* and *SetMenuOptions*:
  - Text alignment + justification
  - Omit spaces at the end of lines
  - RTL support
  - Overflow control
- Make more object data available in shaders.

## Post 1.0

- Finish tutorial guide & examples.
- Finish Sudoku game.
- Finish Minesweeper.
  - Implement flood-fill for revealing empty tiles.
  - Add keybinds for starting new game, resizing board, etc.
- Add support for loading ZIP files.
  - Add support for dragging in *main.lua*/ZIP files to an existing window to load it.
- Investigate where optimisations can be made:
  - Use *std::string_view* or *const char\** to reduce memory allocations.
  - Non-project Lua files can be compiled into the executable (this depends on the overall filesize).
- Add support to set offset, rotation and scale of individual *Character*s.
- Add mouse support to *FormObject*s, allowing the cursor to highlight text
- Add manipulation options to the debug window.
- Implement sound groups & effects.
- Add gamepad support.
- Add HTTP + URL support.

## Considerations

- Add support for GLM matrix types in Lua.
- Add support for using a tileset, instead of a font.
- Add support for recording windows.
- Add the concept of *Particle*s.
- Implement array uniforms in *ShaderProgram*.
- Add multithreading for rendering/scripts.
