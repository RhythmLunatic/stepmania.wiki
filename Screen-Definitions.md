Screens can provide actors written in C++.

Usually to utilize some of the actors and functions in these screens you would make a screen that falls back on one of these screens. For example, to define a new screen and use the features in ScreenWithOptionsList, you would add this to metrics.ini:
```ini
[ScreenDebug]
Fallback="ScreenWithOptionsList"
```
"ScreenDebug" is then the name of your new screen.

# ScreenSelectMusic
Provides the MusicWheel. Also provides the OptionsList if you've enabled it in metrics.

# ScreenSelectMaster
Screen for menus. Refer to [The other documentation](https://github.com/RhythmLunatic/stepmania/wiki/ActorScroller-&-ScreenSelectMaster) for more information.

# ScreenWithOptionsList
Like ScreenSelectMusic but only provides the OptionsList. Good if you want to use your own MusicWheel but still have access to the OptionsList.

# ScreenLowLevelInput
A screen that checks a pressed button every frame, for when you need low level inputs. It exposes a **SetInputCallback(inputs, rawInputs, fDeltaTime)** function.

To utilize it, add a `SCREENMAN:GetTopScreen():SetInputCallback(lowLevelInputs);` to the OnCommand of any actor in any layer of your screen, where your function would be named lowLevelInputs.

The function takes three arguments: inputs, rawInputs, fDeltaTime.
| parameter | type | information |
| --------- | ---- | ----------- |
| inputs | {string} | An array of strings containing mapped inputs. Will not include inputs that aren't mapped, of course. |
| rawInputs | {string} | An array of strings containing all pressed inputs, the raw keys before being mapped to a controller. Includes unmapped keys. |
| fDeltaTime | float | The time since the last frame was displayed. You should take this into account so your game logic is preformed at a constant speed, ex. movement speed is 10*fDeltaTime |