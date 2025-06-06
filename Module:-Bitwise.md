> [!important]
> Documentation has moved to the [docs](https://demiurgequantified.github.io/StarlitLibrary/). This wiki will no longer be updated, and may be deleted in the future.
```lua
local Bitwise = require("Starlit/utils/Bitwise")
```
The Bitwise module defines some [bitwise operations](https://en.wikipedia.org/wiki/Bitwise_operation) helper functions. These are generally faster than other implementations I've come across.

## Functions
```lua
Bitwise.get(int: integer, pos: integer) -> bit: boolean
```
Checks the value of a single bit within an integer. **pos** is the position of the bit, counting from the right, starting with 1.

***

```lua
Bitwise.set(int: integer, pos: integer, value: boolean) -> int: integer
```
Returns the passed integer **int** modified with the specified bit changed. **pos** is the position of the bit, counting from the right, starting with 1.