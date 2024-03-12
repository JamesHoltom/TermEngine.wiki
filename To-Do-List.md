# Todo List

## Repo

- Update the README.

## Post 1.0

- Write up a full testing plan.
- Add *FormObject* and associated controls to the wiki.
- Finish tutorial guide & examples.
- Create form controls:
  - *SliderControl*
- Add option to set where control appears after label for all form controls.
- Add following to *DropdownControl* and *CheckboxControl*:
  - Functions to add/remove options.
  - Function to set selected values.
- Combine *form.lua*'s event functionality with *interactive.lua*.
- Add support to set offset, rotation and scale of individual *Character*s.
- Add mouse support to *FormObject*s, allowing the cursor to highlight text
- Add the following features to *SetText*:
  - Text alignment + justification
  - Omit spaces at the end of lines
  - RTL support
  - Overflow control
- Finish Sudoku game.
- Finish Minesweeper.
  - Implement flood-fill for revealing empty tiles.
  - Add buttons for starting new game, resizing board, etc.
- Add support for loading ZIP files.
  - Add support for dragging in *main.lua*/ZIP files to an existing window to load it.
- Investigate where optimisations can be made:
  - Use *std::string_view* or *const char\** to reduce memory allocations.
  - Non-project Lua files can be compiled into the executable (this depends on the overall filesize).
- Make more object data available in shaders.
- Add manipulation options to the debug window.
- Implement sound groups & effects.
- Add gamepad support.

## Considerations

- Add HTTP + URL support.
- Add support for GLM matrix types in Lua.
- Add support for using a tileset, instead of a font.
- Add support for recording windows.
- Add the concept of *Particle*s.
- Implement array uniforms in *ShaderProgram*.
- Add multithreading for rendering/scripts.
