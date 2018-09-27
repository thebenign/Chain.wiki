# The Entity  
An entity is simply a generic container which holds components and has a unique ID. With no components, an entity does nothing and essentially does not exist. The working idea is to completely separate the entity from the engine code.  

 To give the entity a position in space, it acquires the `position` component.  
 To make the entity visible, it acquires the `sprite` component.  

Simply by acquiring those two components, the entity will immediately become visible in the world.  
Almost everything your game needs will be an entity!

## The Entity Script
Each entity is a `.lua` file.  
These files should be located in the directory `/include/entity/`  where `/` is the root directory of your project.  
When the engine starts, it will load each file in this directory as an entity in the game.  
The engine will name the loaded entities by the same name as the file itself.  
> i.e. ball.lua will be known as `ball` to the engine.  

The code is checked for errors and pre-loaded into the engine, but is not run until you, or some other script, calls the `chain.new(name)` function.

---
### Creating an entity
All entities must register to Chain at the top of the file and return at the bottom.  
> Technical note: When Chain loads files from the `entity` folder, a new special sandbox environment is created.
> It may seem like `chain` is a global table but in actuality it is local to the scope of the function environment
> defined within your entity file. Your entity knows about the user-facing functions of Chain as if they are all
> available within scope. The custom function environment is then given a metatable of the global lua table,
> restoring standard Lua and Love operation. Due to this structure, if you somehow override the metatable of
> your entity's fenv, that entity will lose access to the global table. You've been warned.  

Registering the entity gives it all the variables, functions, and methods to use Chain.  
Let's make a new entity file named `ball.lua`
```Lua
-- ball.lua contents
local ball = chain.register()

return ball
```
At the top of the file, we define a local variable and register it with Chain. You may use any valid name here. Components of the entity will be accessed through this variable, so make it something short but descriptive.  
At the end of the file, we must return the variable to the engine.  
This simple script is now technically an entity. However it doesn't do anything at all, so the engine ignores it.  
To make our entity more interesting, it needs to acquire components.  

### Acquiring components
To do this, we use the `has` method. We will be acquiring 2 components for this entity: `position` and `sprite`.  
```Lua
-- ball.lua contents
local ball = chain.register()

ball:has("position", "Sprite")

return ball
```
The `has` method accepts components as arguments in a comma separated list. The entity now has a position and a sprite.  
Now they need to be set up with the component's system before they behave as expected.

### Setting up components
Most components will need to be initialized in some way before they do anything. Some components are set up with some reasonable defaults just to get things going.  
At this point, it would be a good idea to review the component reference section of the wiki so you are comfortable with the components you need and how they work.  
Let's initialize these two components.
```Lua
-- ball.lua contents
local ball = chain.register()

ball:has("position", "Sprite")

ball.position:set(300, 150)  -- Set the position of the ball in the world
ball.sprite:set("ball", 1)  -- Set the sprite to the "ball" image, set the depth index to 1)

return ball
```
This entity is now ready to be in the game. Run your project and marvel at your AAA title!  
_It should look something like this_
![What a beaut](https://github.com/thebenign/chain/blob/master/tutorial/Untitled_Game_01.png)