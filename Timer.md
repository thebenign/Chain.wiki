# Timer Component
The `timer` component allows an entity to create new timers for whatever you may need to time.  
When the timer triggers, it executes the function defined as `call`. Timers can be set to loop infinitely or run only once.  
Calling the timer component as a function returns a new timer instance. The timer component may not be used as a singleton.  
Example: `local reload_timer = timer()`

## Call Function
Each timer instance has a function named `call`  
This is the function that is called when the timer triggers.
Example:  
```Lua
reload_timer.call = function()
  ready_shoot = true
  ammo = 10
end
```

## Instance Methods  
```Lua
set(t, loop)
```
> Sets the timer and looping behaviour

|Argument|Description|default
|---|---|---
|`t`| `number` Amount of time in game steps|60
|`loop`| `boolean` Whether or not to loop|false

---
```Lua
start()
```
> Starts the timer

```Lua
stop()
```
> Stops the timer. Stopping a timer also resets its counter to 0

```Lua
pause()
```
> Pauses the timer. This does not reset the counter.

```Lua
reset()
```
> Reset the timer without stopping it.

