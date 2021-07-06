~~Unlike the per-machine unlock system that stock SM has, StepAMW has a per-profile unlock system.~~ Soon

In order for the unlock system to function at all, the preference `HiddenSongs` has to be enabled!

# Selectable

### NO
This song will not appear in the music wheel.

If you picked this song for the Extra or One More Extra Stage it will show up during those stages.

### YES
This song will appear in the music wheel.

### EASY
This song will show up only in Basic Mode.

Basic Mode is controlled entirely through lua, so you can call `GAMESTATE:SetBasicMode()` at any time in order to make these songs show up.