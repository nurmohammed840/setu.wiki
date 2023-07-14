[TypeId](https://github.com/nurmohammed840/frpc/blob/main/libs/type-id/src/lib.rs#L15)
trait used to retrieve
[Ty](https://github.com/nurmohammed840/frpc/blob/main/libs/type-id/src/lib.rs#L24),
which represents the actual type.

Every rust primitive types implements `TypeId` trait.

Complex type such as `struct` or `enum` implements `TypeId` trait using derive
macros (`Input`, `Output`, `Message`)

[`fn_sig()`](https://github.com/nurmohammed840/frpc/blob/main/src/__private.rs#L6)
uses
[`FnOnce`](https://github.com/nurmohammed840/frpc/blob/main/libs/std-lib/src/fn_trait.rs#L1)
trait to get information about perematers and output types from the function
signature.
