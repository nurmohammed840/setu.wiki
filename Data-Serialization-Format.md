## Primitive Types

### Number

- `u8`, `i8`, `f32`, `f64` are encoded in little endian bytes order.
- `u16`, `u32`, `u64`, `u128`, `usize` are encoded in [LEB128](https://en.wikipedia.org/wiki/LEB128)
- `i16`, `i32`, `i64`, `i128`, `isize` are first encoded with `ZigZag` code and then encoded in [LEB128](https://en.wikipedia.org/wiki/LEB128)

### Boolean

Boolean value encoded in a single byte.

- `false` is represented by the value `0`
- `true` is represented by the value `1`

### String

First the length of the string is encoded using [BEU30](https://docs.rs/databuf/latest/databuf/var_int/struct.BEU30.html), It is a variable-length encoder type for non-negative integer values.

Then the actual string in encoded using [UTF-8](https://en.wikipedia.org/wiki/UTF-8)

### Optional And Result Type

