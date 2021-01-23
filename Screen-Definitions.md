Screens can provide actors written in C++.

Usually to utilize some of the actors and functions in these screens you would make a screen that falls back on one of these screens. For example, to define a new screen and use the features in ScreenWithOptionsList, you would add this to metrics.ini:
```ini
[ScreenDebug]
Fallback="ScreenWithOptionsList"
```
"ScreenDebug" is then the name of your new screen, and will load on top of the predefined values in "ScreenWithOptionsList".

If you don't want to fall back on anything for some reason, you can also manually choose what class you want and fall back on "Screen". Note that this requires filling out all the metrics values, so you'd rarely want this.

```ini
[ScreenWithStartButton]
Class="ScreenInstructions"
Fallback="Screen"
```

# ScreenWithMenuElements

The base screen most screens derive from.

Does not have any special input handlers, so you have to write your own using lua.

# ScreenWithMenuElementsBlank

The same as ScreenWithMenuElements but no background is shown.

# ScreenWithMenuElementsSimple

No idea. I don't think this screen has any changes, so its implementation is probably unfinished?

# ScreenPrompt

Screen with yes, no, and cancel options

# ScreenInstructions

It's identical to ScreenWithMenuElements but Back and Start is mapped to go to the previous or next screen.

(Why this is called ScreenInstructions is a mystery, as nothing in this screen requires instructions... It should be called ScreenWithStartButton or something)

Since this screen class doesn't have a predefined screen already, to use it you would have to do this:

```ini
[ScreenWithStartButton]
Class="ScreenInstructions"
Fallback="ScreenWithMenuElements"
```

# ScreenSelectMusic
Provides the MusicWheel. Also provides the OptionsList if you've enabled it in metrics.

# ScreenSelectMaster
Screen for menus. Refer to [The other documentation](https://github.com/RhythmLunatic/stepmania/wiki/ActorScroller-&-ScreenSelectMaster) for more information.

# ScreenWithOptionsList
Like ScreenSelectMusic but only provides the OptionsList. Good if you want to use your own MusicWheel but still have access to the OptionsList.

# ScreenLowLevelInput
A screen that checks a pressed button every frame, for when you need low level inputs. It exposes a **SetInputCallback(func)** function.

To utilize it, add a `SCREENMAN:GetTopScreen():SetInputCallback(lowLevelInputs);` to the OnCommand of any actor in any layer of your screen, where your function would be named lowLevelInputs.

The function takes three arguments: inputs, rawInputs, fDeltaTime.
| parameter | type | information |
| --------- | ---- | ----------- |
| inputs | {string} | An array of strings containing mapped inputs. Will not include inputs that aren't mapped, of course. |
| rawInputs | {string} | An array of strings containing all pressed inputs, the raw keys before being mapped to a controller. Includes unmapped keys. |
| fDeltaTime | float | The time since the last frame was displayed. You should take this into account so your game logic is preformed at a constant speed, ex. movement speed is 10*fDeltaTime |

## Quick and dirty example
This example will move an actor across the screen every frame.

```lua
function has_value (tab, val)
    for index, value in ipairs(tab) do
    	if value == val then
            return true
        end
    end
    return false
end

-- The quad inside the ActorFrame will be assigned here.
local q;

local function lowLevelInputs(inputs, rawInputs, fDeltaTime)
    --[[
    fDeltaTime is the time between this function being called last, which is dependent on your frame rate.
    Usually it's 0.0167 (60fps), so 10 * 0.0167 = move 0.1667 every frame
    If it's 120fps it would be 10*0.0083 but since it's being called twice as fast it's the same speed. Same for 30fps, 144fps, or other frame rates.
    Make sure you use fDeltaTime or your screen will break on higher/lower frame rates!
    ]]
    local moveSpeed = 10*fDeltaTime;
    if has_value(inputs,"MenuLeft") then
        q:x(GetX()-moveSpeed);
    elseif has_value(inputs,"MenuRight") then
        q:x(GetX()+moveSpeed);
    end;
end;

local t = Def.ActorFrame{
    OnCommand=function(self)
        SCREENMAN:GetTopScreen():SetInputCallback(lowLevelInputs);
        --Pro tip: AddInputCallback still works. You can have one low level input and multiple high level input callbacks.
    end;
    Def.Quad{
        Name='Quad';
        InitCommand=cmd(setsize,100,100;Center);
        OnCommand=function(self)
            q = self;
        end;
    };
}

return t;
```