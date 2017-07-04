# Welcome to the Chain wiki!  
Documentation for the Chain API is found here. The wiki is a work in progress and may be incomplete at this time.  
Note: Chain is still under development and, as such, the basic structure is still evolving. Some support "scaffolding" still exists in places. These kinds of commands will be marked as such, and may eventually be removed entirely.
## Introduction  
Chain is an Entity Component System game development library and engine. It is programmed entirely in Lua, leveraging the powerful Love2D framework. To use Chain, `require` it at the top of your main lua file, and all functionality is available through the returned table.
```Lua
local chain = require("chain")
```