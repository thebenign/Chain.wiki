# Velocity Component  
The velocity component gives the entity dynamic movement. Velocity is added to the entity's position on every game step. Velocity is always given as a vector of (direction, magnitude) in that order. Direction is an angle in radians with right at 0 and increasing in the clockwise direction.
For example, to give an entity a velocity heading down with a magnitude (speed) of 5 pixels per game step:
```Lua
entity.velocity:set(math.rad(90), 5)
```
The velocity component also controls gravity and friction.

## Component Methods  
```Lua
set(dir, mag)
```
> Sets the velocity for the entity. 

|Argument|Description|default
|---|---|---
|dir| `number` The angle in radians|0
|mag| `number` The magnitude (speed) in pixels per game step|0
---
```Lua
add(dir, mag)
```
> Adds the given vector to the current heading. The result will be vector addition. 

|Argument|Description|default
|---|---|---
|dir| `number` The angle in radians|_required_
|mag| `number` The magnitude (speed) in pixels per game step|_required_
---