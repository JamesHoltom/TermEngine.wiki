# Data Types

## ivec2

- *ivec2()*
- *ivec2( xy `number` )*
- *ivec2( x `number`, y `number` )*
- *ivec2( vector `vec2` )*
- *ivec2( vector `ivec2` )*

A 2-dimensional vector, that takes integer numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The y component.

### Functions

- *abs()* `ivec2` Returns the vector, with the components converted to their absolute values.

## vec2

- *vec2()*
- *vec2( xy `number` )*
- *vec2( x `number`, y `number` )*
- *vec2( vector `vec2` )*
- *vec2( vector `ivec2` )*

A 2-dimensional vector, that takes floating-point numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.

### Functions

- *floor()* `vec2` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `vec2` Returns the vector, with the components rounded up to their integer values.
- *round()* `vec2` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `vec2` Returns the vector, with the components converted to their absolute values.

## ivec3

- *ivec3()*
- *ivec3( xyz `number` )*
- *ivec3( x `number`, y `number`, z `number` )*
- *ivec3( xy `ivec2`, z `number` )*
- *ivec3( vector `ivec3` )*

A 3-dimensional vector, that takes integer numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

### Functions

- *abs()* `ivec3` Returns the vector, with the components converted to their absolute values.

## vec3

- *vec3()*
- *vec3( xyz `number` )*
- *vec3( x `number`, y `number`, z `number` )*
- *vec3( xy `vec2`, z `number` )*
- *vec3( vector `vec3` )*

A 3-dimensional vector, that takes floating-point numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

### Functions

- *floor()* `vec3` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `vec3` Returns the vector, with the components rounded up to their integer values.
- *round()* `vec3` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `vec3` Returns the vector, with the components converted to their absolute values.

## ivec4

- *ivec4()*
- *ivec4( xyzw `number` )*
- *ivec4( x `number`, y `number`, z `number`, w `number` )*
- *ivec4( xy `ivec2`, z `number`, w `number` )*
- *ivec4( xy `ivec2`, zw `ivec2` )*
- *ivec4( xyz `ivec3`, w `number` )*
- *ivec4( vector `ivec4` )*

A 4-dimensional vector, that takes integer numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *w* `number` The W component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.
- *a* `number` Alias for *w*.

### Functions

- *abs()* `ivec4` Returns the vector, with the components converted to their absolute values.

## vec4

- *vec4()*
- *vec4( xyzw `number` )*
- *vec4( x `number`, y `number`, z `number`, w `number` )*
- *vec4( xy `vec2`, z `number`, w `number` )*
- *vec4( xy `vec2`, zw `vec2` )*
- *vec4( xyz `vec3`, w `number` )*
- *vec4( vector `vec4` )*

A 4-dimensional vector, that takes floating-point numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *w* `number` The W component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.
- *a* `number` Alias for *w*.

### Functions

- *floor()* `vec4` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `vec4` Returns the vector, with the components rounded up to their integer values.
- *round()* `vec4` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `vec4` Returns the vector, with the components converted to their absolute values.

## Character

- *Character()*
- *Character( character `Character` )*
- *Character( character `string`, foreground_colour `vec3`, background_colour `vec3` )*

Represents a character on the window, with its foreground/background colours.

### Properties

- *character* `string` The character assigned to this character.
- *foreground_colour* `vec3` The text colour of the character.
- *background_colour* `vec3` The background colour of the character.
