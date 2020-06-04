# It's a work in progress

Lua doesn't behave exactly like other OOP languages you might know, but you can do similar things.

# "Constructors" in lua files
LoadActor() takes a second argument which will be passed in as the variable `...`.
Usually this is the player, ex. `LoadActor("lifebar",PLAYER_1)`
You can also pass in a table and then expand the table. For example:
```lua
LoadActor("lifebar",{PLAYER_1, true, "AAA","BBB"})
```
Then in the "lifebar.lua":
```
local tbl = ...
local player = tbl[1]
local is_EXHARD = tbl[2]
local name = (you get the idea)
```
(For some reason ...[1] and ...[2] does not work, but table variables are just pointer references anyways so declaring `local tbl` will not waste memory)

# Declaring a "class"
Lua doesn't have classes. But you can copy tables and treat them as classes.
## Example 1: instancing objects
This example shamelessly stolen from Simply Love and Rave It Out's code.
In C# and C++ this is better known as a struct, not a class.
```lua
PlayerDefaults = {
JudgmentGraphic = "Season 2",
ScreenFilter = 0
}
```
We copy these tables into a another table...
```lua
PlayerOptions = {
PLAYER_1,
PLAYER_2
}
```

# Example 2: metatables
The actual way to create classes in lua.
Usually copying a table is enough, but...