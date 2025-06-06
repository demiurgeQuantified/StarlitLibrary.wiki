> [!important]
> Documentation has moved to the [docs](https://demiurgequantified.github.io/StarlitLibrary/). This wiki will no longer be updated, and may be deleted in the future.
```lua
local BaseSquareCursor = require("Starlit/client/BaseSquareCursor")
```
BaseSquareCursor is a base class for square cursors, such as the Vanilla building cursor. It exists primarily because Vanilla does not have an easy to use base cursor class: every cursor is built on top of the building cursor, manually disabling all of its functionality. This is hard to work with and requires a large amount of boilerplate code.

To activate a cursor, create an instance of the class and set it as the player's drag:
```lua
local cursor = MyCursor.new(player)
getCell():setDrag(player:getPlayerNum(), cursor)
```

> The following names are reserved for internal Starlit usage in this class:  
> `_isStarlitCursor`, `_selectedThisTick`, `_isValidCache`, `_isValidCacheSquare`, `rotateKey`  
> If you create new members with these names, you may run into issues.

## Instance Fields
```lua
BaseSquareCursor.player: IsoPlayer
```
The player the cursor belongs to.

## Static Functions
```lua
BaseSquareCursor.new(player: IsoPlayer) -> BaseSquareCursor
```
Creates a new BaseSquareCursor for a player. You don't want to actually instance this base class as it does nothing, but you will need to call it in the constructor for your inheriting class.

## Instance Functions
```lua
BaseSquareCursor:select(square: IsoGridSquare, hide?: boolean)
```
Called when the player clicks on a valid square. You will usually want to override this function to make the cursor actually do something. Overrides of this function should call this as it sets some internal state.  
If **hide** is true or not given, the cursor will be removed from the player afterwards.

---

```lua
BaseSquareCursor:isValidInternal(square: IsoGridSquare?) -> boolean
```
Called to determine whether a square is valid or not. The result is cached as long as the square doesn't change: if this is undesirable you can override ``isValid`` instead.  
Overriding functions do not need to call this base function: it does nothing.

---
```lua
BaseSquareCursor:render(x: integer, y: integer, z: integer, square: IsoGridSquare?)
```
Called each frame while the cursor is active to render the cursor. The default implementation draws a square on the ground, similar to the Vanilla 'walk to' cursor. The square will be green if the square is valid, and red if not.  
Overriding functions do not need to call this base function.

---

```lua
BaseSquareCursor:isValid(square: IsoGridSquare?) -> boolean
```
Called when testing if a square is valid. All this does is cache the result of ``isValidInternal``, only calling the function to recalculate it if the **square** has changed. If you need to disable this caching, override this function. Otherwise it is much better for performance to override ``isValidInternal`` internal.

### Input
---
```lua
BaseSquareCursor:keyPressed(key: integer)
```
Called when the player presses any keyboard or mouse key while the cursor is active. The default implementation does nothing.

---
```lua
BaseSquareCursor:onJoypadPressA(joypadData: JoypadData)
```
Called when a controller player presses A with the cursor active. The default implementation triggers ``select`` if the square is valid.

---
```lua
BaseSquareCursor:onJoypadPressB(joypadData: JoypadData)
```
Called when a controller player presses B with the cursor active. The default implementation removes the cursor.

---
```lua
BaseSquareCursor:onJoypadPressY(joypadData: JoypadData)
```
Called when a controller player presses Y with the cursor active. The default implementation resets the cursor position to the player's square.

---
```lua
BaseSquareCursor:onJoypadPressLB(joypadData: JoypadData)
BaseSquareCursor:onJoypadPressRB(joypadData: JoypadData)
```
Called when a controller player presses the corresponding bumper with the cursor active. The default implementations do nothing.

---
```lua
BaseSquareCursor:onJoypadDirUp(joypadData: JoypadData)
BaseSquareCursor:onJoypadDirDown(joypadData: JoypadData)
BaseSquareCursor:onJoypadDirLeft(joypadData: JoypadData)
BaseSquareCursor:onJoypadDirRight(joypadData: JoypadData)
```
Called when a controller player press the corresponding direction on the directional pad. The default implementations move the cursor on square in that direction.

---
```lua
BaseSquareCursor:onJoypadPressButton(joypadIndex: integer, joypadData: JoypadData, button: integer)
```
Called when any joypad button is pressed.  
It usually makes more sense to override the individual ``onJoypadPress...`` functions.
> The base implementation of this function calls the ``onJoypadPress...`` functions. If an overriding function doesn't call the base function, they will no longer be called.

---
```lua
BaseSquareCursor:getAPrompt() -> string | nil
BaseSquareCursor:getBPrompt() -> string | nil
BaseSquareCursor:getYPrompt() -> string | nil
BaseSquareCursor:getLBPrompt() -> string | nil
BaseSquareCursor:getRBPrompt() -> string | nil
```
Called to get the text for the on-screen controls prompt for the corresponding button shown while the cursor is active. If `nil` is returned, no prompt is shown for that button.

## Examples

For an example of an implementation of a square cursor using this class as a base, see [Excavation](https://github.com/demiurgeQuantified/Excavation)'s [DigCursor](https://github.com/demiurgeQuantified/Excavation/blob/main/Contents/mods/Excavation/42/media/lua/client/Excavation/DigCursor.lua).