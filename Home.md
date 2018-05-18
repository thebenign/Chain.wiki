![](https://github.com/thebenign/chain/blob/master/data/icons/banner-glow.png)
# Welcome to the Chain wiki!  
Documentation for the Chain API is found here. The wiki is a work in progress and incomplete.  

_Note: Chain is still under development and, as such, the basic structure is still evolving. Some support "scaffolding" still exists in places. These kinds of commands will be marked as such, and may eventually be removed entirely._
## Introduction  
Chain is an Entity Component System game development library and engine. It is programmed entirely in Lua, leveraging the powerful Love2D framework. Chain is designed for rapid game development with these goals:
* Provide a game engine that works "Out of the box"
* Obfuscate most of the tedious aspects of game programming by providing easy to manage, high level components
* Trade strict and bloated Object Oriented game development for a purely top-level Entity system. (Where reasonable)
* Provide tools that may be helpful for even faster development.

While Chain does prove to be a major deviation from Love2D's development flow, it does not disrupt your usage of Love2D or Lua in any way. All love2D functions and callbacks are still available under the global `love` table.
### Usage
To use Chain, `require` it at the top of your main lua file, and all functionality is available through the returned table.
```Lua
local chain = require("chain")
```  
> _Currently you must also_
> ```Lua
> local env = require('env')
> local world = require('world')
> ```
> This will not be necessary after the next update.

Once Chain has been required, it's all up to the **entity** scripts to build the meat-and-potatoes of a game.