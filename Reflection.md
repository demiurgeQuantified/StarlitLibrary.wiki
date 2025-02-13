```lua
local Reflection = require("Starlit/utils/Reflection")
```
The reflection module provides functions for inspecting and modifying classes and objects, both from Lua and from Java.

## Functions

```lua
Reflection.getClassName(object)
```
Returns the string name of the class of the passed object. If the class has been registered with **Reflection.registerClassName**, it will return that name. In the case of Java objects, this will be the short name of the class, without the names of any packages or enclosing classes. If it is a Lua object, it will attempt to read the class's name from the Type field, which is set by ISBaseObject. If there is no Type, it will return "table". If the passed object is not a java object or lua object, it will return the lua name of the type (e.g. "string", "number", etc)

---

```lua
Reflection.registerClassName(metatable, name)
```
Registers the name of the class defined by the passed metatable as the passed name. This will then be returned by **Reflection.getClassName()** by objects using that metatable.

---

```lua
Reflection.getClassFieldNames(class)
```
Returns a table of field names declared by the java class named by the **class** argument. Currently does not support unexposed classes.

---

```lua
Reflection.getUnexposedObjectField(object, name)
```
Returns the value of the field **name** on the object **object**. This is less efficient than a field access using the **object.name** syntax, but works even on objects of classes that are not exposed.