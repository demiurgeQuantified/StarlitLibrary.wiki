## Using Modules

Starlit Library's API is developed modularly. This means that to access the API, your Lua file must first `require` the module and place it into a local variable. To require a module, you must call the Lua function `require(path)` with the path to the file where the module is defined. Every module's page on this wiki includes sample code for requiring the module.

For example, to use the Version module to check the current version of Starlit, you must require the Version module, place it into a local variable, and then call its functions.
```lua
-- require the Version module and put it into a local variable called Version
local Version = require("Starlit/Version")

-- print the current Starlit version
print("Current Starlit Library version is " .. Version.VERSION_STRING)

-- show a warning to the player if the current version is not at least 1.4.0
Version.ensureVersion(1, 4, 0)
```

## Using Events

Starlit Library uses a custom implementation of events for performance and API reasons. They use similar logic to Vanilla events, but their syntax is different.

```lua
event:addListener(myFunction)
event:removeListener(myFunction)
```

Additionally, they are not stored in a global Events table. Events are objects stored within modules, which must as always be required to be accessed.

An example of using the `onFillItemTooltip` event from the `InventoryUI` module:
```lua
-- require the module so we can use it
local InventoryUI = require("Starlit/client/ui/InventoryUI")

-- create our event listener function
local function myListener()
    print("onFillItemTooltip fired!")
end

-- register the listener to the event
InventoryUI.onFillItemTooltip:addListener(myListener)
```

## Intellisense

> If you don't already have it, you will need [Umbrella](https://github.com/asledgehammer/Umbrella) to define the Vanilla game types. Intellisense for Starlit Library will still work without it, but its usefulness will be limited.

Starlit Library's code is fully type annotated. To get code completion, error checking and other IDE features for Starlit modules, add the ``media/lua/`` folder of your mod installation as a library to your IDE/Lua plugin. The process to do this is IDE specific. Only [VSCode](https://code.visualstudio.com)'s [Lua](https://marketplace.visualstudio.com/items?itemName=sumneko.lua) extension is officially supported, but it should work with any IDE that supports LuaCATS annotations.

### VSCode + Lua extension
In extension settings, search for the `Lua - Workspace: Library` setting and add the path to the `lua` folder of your Starlit Library installation. For example, a typical path on Windows would be `C:\Program Files (x86)\Steam\steamapps\workshop\content\108600\3378285185\mods\StarlitLibrary\42\media\lua`. This may differ if your Steam library is installed to a different place, or you are not using the Steam workshop.

![image](https://github.com/user-attachments/assets/cabdb184-f528-45b8-8333-aa78c0b1b321)

