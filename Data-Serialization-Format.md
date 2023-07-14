### Supported Types

#### Number

- `u8`, `i8`, `f32`, `f64` are encoded in little endian bytes order.
- `u16`, `u32`, `u64`, `u128` are encoded in [LEB128](https://en.wikipedia.org/wiki/LEB128)
- `i16`, `i32`, `i64`, `i128` are first encoded with `ZigZag` code and then encoded in [LEB128](https://en.wikipedia.org/wiki/LEB128)

