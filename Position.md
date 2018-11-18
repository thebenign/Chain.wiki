# Position Component
The position component gives the entity a position in space. An entity does not need to have a position component. If the entity will be drawn on the screen then this is required.
The position component is a singleton, there is only one instance.

## Component Methods  
```Lua
cameraRelative(bool)
```
> Sets whether or not the position is relative to the Camera-space. If this is true, then the object will move relative to the camera. If false, the object will remain stationary in screen-space. This is useful for HUD type objects.

|Argument|Description|default
|---|---|---
|bool| `boolean` Relative to camera|true

---

```Lua
relative(bool)
```
> Sets whether or not the position is set relative to itself. If this is true, then the _set_ method will add to the previous position instead of moving it to a new position.

|Argument|Description|default
|---|---|---
|bool| `boolean` Relative to itself|false

---

```Lua
set(x, y)
```
> Sets the x and y position of the entity

```Lua
get()
```
> Returns the x and y position of the entity, returned as two values.

## Table Values  
|variable|description
|---|---
|x| x position
|y| y position
|a| angle in radians