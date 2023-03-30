# Event Types

## key_down

Fires when the player presses a key.

### Data Properties

- *key* `string` The name of the key being pressed.
- *alt* `boolean` Is the left/right Alt key also being pressed?
- *ctrl* `boolean` Is the left/right Ctrl key also being pressed?
- *shift* `boolean` Is the left/right Shift key also being pressed?
- *gui* `boolean` Is the Windows key also being pressed?
- *capslock* `boolean` Is CapsLock enabled?
- *numlock* `boolean` Is NumLock enabled?
- *scrolllock* `boolean` Is ScrollLock enabled?

## key_up

Fires when the player releases a key.

### Data Properties

- *key* `string` The name of the key being pressed.
- *alt* `boolean` Is the left/right Alt key also being pressed?
- *ctrl* `boolean` Is the left/right Ctrl key also being pressed?
- *shift* `boolean` Is the left/right Shift key also being pressed?
- *gui* `boolean` Is the Windows key also being pressed?
- *capslock* `boolean` Is CapsLock enabled?
- *numlock* `boolean` Is NumLock enabled?
- *scrolllock* `boolean` Is ScrollLock enabled?

## mouse_down

Fires when the player presses a button on the mouse.

### Data Properties

- *button* `number` The button that was pressed. See the [mouse variables](https://github.com/JamesHoltom/TermEngine/wiki/API-Reference#mouse) for button names.
- *clicks* `number` The number of times the button was pressed. I.e. a single click returns 1, and a double click returns 2.
- *position* `ivec2` The position of the mouse when the button was pressed.

## mouse_up

Fires when the player releases a button on the mouse.

### Data Properties

- *button* `number` The button that was released. See the [mouse variables](https://github.com/JamesHoltom/TermEngine/wiki/API-Reference#mouse) for button names.
- *clicks* `number` The number of times the button was pressed. I.e. a single click returns 1, and a double click returns 2.
- *position* `ivec2` The position of the mouse when the button was released.

## mouse_move

Fires when the player moves the mouse.

### Data Properties

- *movement* `ivec2` The amount the mouse has moved by.
- *position* `ivec2` The new position of the mouse.

## mouse_scroll

Fires when the player moves the scroll wheel on the mouse.

### Data Properties

- *movement* `ivec2` The amount the scroll wheel has moved by.

## window_keyboard_focus

Fires when the window gains keyboard focus.

TODO: Explain the difference between mouse and keyboard focus.

## window_keyboard_blur

Fires when the window loses keyboard focus.

TODO: Explain the difference between mouse and keyboard focus.

## window_mouse_focus

Fires when the window gains mouse focus.

TODO: Explain the difference between mouse and keyboard focus.

## window_mouse_blur

Fires when the window loses mouse focus.

TODO: Explain the difference between mouse and keyboard focus.

## window_hidden

Fires when the window is hidden.

TODO: Explain what showing/hiding the window does.

## window_shown

Fires when the window is shown.

TODO: Explain what showing/hiding the window does.

## window_minimised

Fires when the window is minimised.

## window_maximised

Fires when the window is maximised.

## window_restored

Fires when the window is restored to its original size.

## window_moved

Fires when the window is moved.

### Data Properties

- *position* `ivec2` The new position of the window.

## window_resized

Fires when the window is resized.

### Data Properties

- *size* `ivec2` The new size of the window.
