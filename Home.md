# JokerDisplay API Documentation

## Getting Started

If you want to add support for another mod or edit how vanilla Jokers look, it's recommended that you first look at how Jokers are already defined in [display_definitions.lua](https://github.com/nh6574/JokerDisplay/blob/main/display_definitions.lua).

If you are adding support in your mod, first you want to check if the player has JokerDisplay installed and that the main JokerDisplay object is loaded.

In Steamodded 1.0 it can be done like this:
```lua
if SMODS.Mods["JokerDisplay"] and _G["JokerDisplay"] then
    -- Definition code
end
```

It's also recommended to write the definitions in a separate file so they don't take too much space in your code. This can be done with NFS.

```lua
if SMODS.Mods["JokerDisplay"] and _G["JokerDisplay"] then
    NFS.load(SMODS.current_mod.path .. "joker_display_definitions.lua")()
end
```

Then either inside the conditional or in a separate file you have to define your Joker under `JokerDisplay.Definitions` using the Joker's key.
```lua
local jd_def = JokerDisplay.Definitions -- You can assign it to a variable to use as shorthand

jd_def["j_prefix_key"] = {
    -- Definition
}
```

Here's an example of of how Bloodstone is defined so you can look at the general structure:
```lua

```