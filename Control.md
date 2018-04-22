> Note: The method system for _control_ is going to change in the next update. This component will be deprecated.
# Control Component
The _control_ component allows an entity to access keyboard input, and gives functions to script what the buttons do. Naturally, this is how you control a game entity with the keyboard.
Keys can be defined one at a time, or in sets if multiple keys have the same function.

## Call Function
The _call_ function is called whenever a type of keyboard input is detected. There is a unique _call_ function for each type.  
There are 3 types of keyboard input: On, OnPress, and OnRelease.
* _On_ is called for every game step the button is held down. Useful for things like moving and shooting.
* _OnPress_ is called only once when the button is pressed. It will not be called again until the button is released and pressed again.
* _OnRelease_ is called when a button is released. This event also only happens once (obviously)

Once you define the _call_ function for an input type, it is called for that event.

Example:  
```Lua
control:on("up", function()
    hero.position:relative(true)
    hero.position:set(0, -1)
  end
)
```

## Component Methods  
```Lua
on(key, call)
```
> Defines the _call_ for _on_ input type.

|Argument|Description|default
|---|---|---
|`key`| `KeyConstant` The key to check
|`call`| `function` The function to call when key is being pressed

---

```Lua
onPress(key, call)
```
> Defines the _call_ for _onPress_ input type.

|Argument|Description|default
|---|---|---
|`key`| `KeyConstant` The key to check
|`call`| `function` The function to call when key is pressed

---

```Lua
onRelease(key, call)
```
> Defines the _call_ for _onRelease_ input type.

|Argument|Description|default
|---|---|---
|`key`| `KeyConstant` The key to check
|`call`| `function` The function to call when key is released
