> [!important]
> Documentation has moved to the [docs](https://demiurgequantified.github.io/StarlitLibrary/). This wiki will no longer be updated, and may be deleted in the future.
This page explains how to read information on this wiki.

### Functions
Functions are annotated in a style inspired by Python type annotations. These Python style annotations are used in the hopes that it will avoid confusion about what is and isn't code, as these annotations are completely invalid in Lua.

A parameter's name is followed by its type, separated with a colon. For example, the following declares a function called `myFunction` with one argument called `arg` of type `string`.
```lua
myFunction(arg: string)
```
A function's return type is annotated with ``->`` followed by a similar pair of ``name: type``. For example, the following declares a function with no arguments that returns a `boolean` named `result`.
```lua
myFunction() -> result: boolean
```
If a function is not followed by a ``->``, the function does not return anything.

---

The `?` character is a special character. When included in a parameter name, it means the parameter is optional. The following function could be called with or without a single `string` argument.
```lua
myFunction(arg?: string)
```
When included in a parameter/return type, it means that `nil` is also a valid type. The following function could be called with an `IsoPlayer` as an argument, or `nil`.
```lua
myFunction(arg: IsoPlayer?)
```
> Note: in Lua, there is no functional difference between passing `nil` and not passing anything. However, we still make a distinction between an 'optional' parameter and one that accepts `nil`. A function with an optional parameter has different functionality when nothing/`nil` is passed, such as resorting to a default value, whereas a parameter that accepts `nil` will actually use `nil` as the value.

---

The only other special character is `|`. `|` represents a type union: a parameter annotated as `string | integer` accepts either a `string` or an `integer`. You can think of it as an 'OR'. These are used as sparingly as possible as they tend to complicate code with little benefit.
> In a type reference, `type?` is equivalent to `type | nil`. `?` will only be used when there is only one other type, and `nil` represents passing none.

### Events
Events are declared by their name, followed by a table of arguments, with their types and a description. For example:
```lua
FakeModule.onPlayerReadWikiPage
```
| Argument | Type | Notes |
| --- | --- | --- |
| player | IsoPlayer | The player reading the wiki. |
| page | string | The URL of the page being read. |

A function listening to the event should expect these arguments to be passed to it _(but it is up to the function whether it does anything with them, or even catches them at all)_.

The Type field follows the same rules as type references do in the above _Functions_ section.