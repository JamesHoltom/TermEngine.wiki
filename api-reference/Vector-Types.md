# Data Types

## Ivec2

- *Ivec2()*
- *Ivec2( xy `number` )*
- *Ivec2( x `number`, y `number` )*
- *Ivec2( vector `Vec2` )*
- *Ivec2( vector `Ivec2` )*

A 2-dimensional vector, that takes integer numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The y component.

### Functions

- *abs()* `Ivec2` Returns the vector, with the components converted to their absolute values.
- *min( rhs `Ivec2` )* `Ivec2` Returns the vector, with the components set to the lesser value of each vector.
- *min( rhs `number` )* `Ivec2` Returns the vector, with the components set to the lesser value of the vector/number.
- *min( rhs `Ivec2` )* `Ivec2` Returns the vector, with the components set to the greater value of each vector.
- *min( rhs `number` )* `Ivec2` Returns the vector, with the components set to the greater value of the vector/number.
- *clamp( min `Ivec2`, max `Ivec2` )* `Ivec2` Returns the vector, with each component clamped to the minimum/maximum values.
- *clamp( min `number`, max `number` )* `Ivec2` Returns the vector, with each component clamped to the minimum/maximum values.

## Vec2

- *Vec2()*
- *Vec2( xy `number` )*
- *Vec2( x `number`, y `number` )*
- *Vec2( vector `Vec2` )*
- *Vec2( vector `Ivec2` )*

A 2-dimensional vector, that takes floating-point numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.

### Functions

- *floor()* `Vec2` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `Vec2` Returns the vector, with the components rounded up to their integer values.
- *round()* `Vec2` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `Vec2` Returns the vector, with the components converted to their absolute values.
- *min( rhs `Vec2` )* `Vec2` Returns the vector, with the components set to the lesser value of each vector.
- *min( rhs `number` )* `Vec2` Returns the vector, with the components set to the lesser value of the vector/number.
- *min( rhs `Vec2` )* `Vec2` Returns the vector, with the components set to the greater value of each vector.
- *min( rhs `number` )* `Vec2` Returns the vector, with the components set to the greater value of the vector/number.
- *clamp( min `Vec2`, max `Vec2` )* `Vec2` Returns the vector, with each component clamped to the minimum/maximum values.
- *clamp( min `number`, max `number` )* `Vec2` Returns the vector, with each component clamped to the minimum/maximum values.

## Ivec3

- *Ivec3()*
- *Ivec3( xyz `number` )*
- *Ivec3( x `number`, y `number`, z `number` )*
- *Ivec3( xy `Ivec2`, z `number` )*
- *Ivec3( vector `Ivec3` )*

A 3-dimensional vector, that takes integer numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

### Functions

- *abs()* `Ivec3` Returns the vector, with the components converted to their absolute values.
- *min( rhs `Ivec3` )* `Ivec3` Returns the vector, with the components set to the lesser value of each vector.
- *min( rhs `number` )* `Ivec3` Returns the vector, with the components set to the lesser value of the vector/number.
- *min( rhs `Ivec3` )* `Ivec3` Returns the vector, with the components set to the greater value of each vector.
- *min( rhs `number` )* `Ivec3` Returns the vector, with the components set to the greater value of the vector/number.
- *clamp( min `Ivec3`, max `Ivec3` )* `Ivec3` Returns the vector, with each component clamped to the minimum/maximum values.
- *clamp( min `number`, max `number` )* `Ivec3` Returns the vector, with each component clamped to the minimum/maximum values.

## Vec3

- *Vec3()*
- *Vec3( xyz `number` )*
- *Vec3( x `number`, y `number`, z `number` )*
- *Vec3( xy `Vec2`, z `number` )*
- *Vec3( vector `Vec3` )*

A 3-dimensional vector, that takes floating-point numbers.

### Parameters

- *x* `number` The X component.
- *y* `number` The Y component.
- *z* `number` The Z component.
- *r* `number` Alias for *x*.
- *g* `number` Alias for *y*.
- *b* `number` Alias for *z*.

### Functions

- *floor()* `Vec3` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `Vec3` Returns the vector, with the components rounded up to their integer values.
- *round()* `Vec3` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `Vec3` Returns the vector, with the components converted to their absolute values.
- *min( rhs `Vec3` )* `Vec3` Returns the vector, with the components set to the lesser value of each vector.
- *min( rhs `number` )* `Vec3` Returns the vector, with the components set to the lesser value of the vector/number.
- *min( rhs `Vec3` )* `Vec3` Returns the vector, with the components set to the greater value of each vector.
- *min( rhs `number` )* `Vec3` Returns the vector, with the components set to the greater value of the vector/number.
- *clamp( min `Vec3`, max `Vec3` )* `Vec3` Returns the vector, with each component clamped to the minimum/maximum values.
- *clamp( min `number`, max `number` )* `Vec3` Returns the vector, with each component clamped to the minimum/maximum values.

## Ivec4

- *Ivec4()*
- *Ivec4( xyzw `number` )*
- *Ivec4( x `number`, y `number`, z `number`, w `number` )*
- *Ivec4( xy `Ivec2`, z `number`, w `number` )*
- *Ivec4( xy `Ivec2`, zw `Ivec2` )*
- *Ivec4( xyz `Ivec3`, w `number` )*
- *Ivec4( vector `Ivec4` )*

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

- *abs()* `Ivec4` Returns the vector, with the components converted to their absolute values.
- *min( rhs `Ivec4` )* `Ivec4` Returns the vector, with the components set to the lesser value of each vector.
- *min( rhs `number` )* `Ivec4` Returns the vector, with the components set to the lesser value of the vector/number.
- *min( rhs `Ivec4` )* `Ivec4` Returns the vector, with the components set to the greater value of each vector.
- *min( rhs `number` )* `Ivec4` Returns the vector, with the components set to the greater value of the vector/number.
- *clamp( min `Ivec4`, max `Ivec4` )* `Ivec4` Returns the vector, with each component clamped to the minimum/maximum values.
- *clamp( min `number`, max `number` )* `Ivec4` Returns the vector, with each component clamped to the minimum/maximum values.

## Vec4

- *Vec4()*
- *Vec4( xyzw `number` )*
- *Vec4( x `number`, y `number`, z `number`, w `number` )*
- *Vec4( xy `Vec2`, z `number`, w `number` )*
- *Vec4( xy `Vec2`, zw `Vec2` )*
- *Vec4( xyz `Vec3`, w `number` )*
- *Vec4( vector `Vec4` )*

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

- *floor()* `Vec4` Returns the vector, with the components rounded down to their integer values.
- *ceil()* `Vec4` Returns the vector, with the components rounded up to their integer values.
- *round()* `Vec4` Returns the vector, with the components rounded to the nearest integer values.
- *abs()* `Vec4` Returns the vector, with the components converted to their absolute values.
- *min( rhs `Vec4` )* `Vec4` Returns the vector, with the components set to the lesser value of each vector.
- *min( rhs `number` )* `Vec4` Returns the vector, with the components set to the lesser value of the vector/number.
- *min( rhs `Vec4` )* `Vec4` Returns the vector, with the components set to the greater value of each vector.
- *min( rhs `number` )* `Vec4` Returns the vector, with the components set to the greater value of the vector/number.
- *clamp( min `Vec4`, max `Vec4` )* `Vec4` Returns the vector, with each component clamped to the minimum/maximum values.
- *clamp( min `number`, max `number` )* `Vec4` Returns the vector, with each component clamped to the minimum/maximum values.
