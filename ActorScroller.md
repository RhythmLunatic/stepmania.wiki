ActorScroller is a built in class that's used to display menus such as the title screen, play mode, and style select.

There are two ways to load it. You can create one in lua with Def.ActorScroller{} or you can derive a screen that uses a "built in" actor scroller through metrics.

# Caveats

## Scroller icons draw below scroller choices
There is a fix for this but it's not easy.
Disable icons in metrics. Then move all your icons to the overlay of your screen in BGAnimations, for example ScreenSelectStyle overlay.

Then inside your default.lua (ex. BGAnimations/ScreenSelectStyle overlay/default.lua) do:
```lua
local t = Def.ActorFrame{}

local ChoiceNames = split(",",THEME:GetMetric(Var("LoadingScreen"),"ChoiceNames"))

--Insert this for loop wherever you want it to display, if you want it to display on top of everything then put this at the end.
for i,text in ipairs(ChoiceNames) do
    t[#t+1] = LoadActor("Choice_"..text)..{ --Ex. Choice_Easy, Choice_Medium, Choice_Hard
        InitCommand=cmd(Center);
        MenuSelectionChangedMessageCommand=function(self)
            if SCREENMAN:GetTopScreen():GetSelectionIndex(GAMESTATE:GetMasterPlayerNumber())+1 == i then
                --Do whatever you would do in GainFocusCommand here
                self:visible(true)
            else
                --Do whatever you would do in LoseFocusCommand here
                self:visible(false)
            end;
        end;
    };
end;

return t;
```

# Creating one using metrics.ini
This is much easier but doesn't give you full control. Simply define a new screen then set fallback as ScreenSelectMaster. For example, here is a basic scroller to get you started:
```ini
[ScreenSelectModeCustom]
Fallback="ScreenSelectMaster"
PrevScreen="ScreenTitleMenu"
NextScreen=Branch.StartGame()

#Change these to your own choices! If you need help, check the gamecommand wiki page or look at other themes.
DefaultChoice="Game"
ChoiceNames="Game,Freestyle,Customize"
ChoiceGame="applydefaultoptions;text,GAME MODE;setenv,GameMode,arcade;screen,"..Branch.StartGame()
ChoiceFreestyle="applydefaultoptions;text,FREE STYLE;setenv,GameMode,freestyle;screen,ScreenSelectPlayMode"
ChoiceCustomize="screen,ScreenCustomize;text,CUSTOMIZE"

ShowScroller=true
WrapScroller=true
LoopScroller=true
ScrollerSecondsPerItem=0.2

ScrollerX=SCREEN_CENTER_X
ScrollerY=SCREEN_CENTER_Y
ScrollerTransform=function(self,offsetFromCenter,itemIndex,numItems) \
	self:x(offsetFromCenter * SCREEN_WIDTH); \
end;

ShowIcon=false
UseIconMetrics=false
PerChoiceScrollElement=false
PerChoiceIconElement=false
```

There's a lot of stuff here, so scroll down to the Glossary and come back to find out what it all means. Or keep reading. Either way is fine.

Now that you've copypasted that into your metrics.ini (probably), you can add graphics for the scroller to display.

The name of the Screen is ScreenSelectModeCustom and PerChoiceScrollElement is false, so all the scroller items will be loaded from Graphics/ScreenSelectModeCustom scroller.

Of course you don't want the same item to be loaded for every choice, so here is the standard trick everyone uses:

1. Create a folder named "ScreenSelectModeCustom scroller" in Graphics.
2. Inside the folder's default lua, put this in:
```lua
local gc = Var("GameCommand");
return Def.ActorFrame{
    LoadActor(gc:GetName());
}
```
3. Create lua files or graphics that match the name of the choice and put them inside the ScreenSelectModeCustom scroller folder (where ScreenSelectModeCustom is the name of your screen, of course). Ex. Freestyle.lua, Customize.lua, Game.lua.
4. I don't know where else to put this so I'm putting it here. All children actors of a ScreenSelectMaster derived screen can use GainFocusCommand and LoseFocusCommand. These play when you select/deselect the item in the scroller, of course.
5. If you would like icons to go along with the scroller such as a description for each choice, set ShowIcon=true. Then it will load from "Graphics/ScreenSelectModeCustom icon choice" where ScreenSelectModeCustom is replaced by the name of your screen. Note that icons do not change position when you scroll.

### scroller choice actor example
```lua
return Def.ActorFrame{
    LoadActor("Cool_Backing_Icon");
    --Text
    LoadFont("Common Normal")..{
        --[[
        Warning: This is not localization safe.
        If you want to translate it into other languages, use
        Text=THEME:GetString("ScreenTitleMenu",gc:GetText());
        instead and set the text in metrics to match
        ]]
        Text=gc:GetText();
        InitCommand=cmd(diffusealpha,0;shadowcolor,Color("Black");shadowlength,1);
        OnCommand=cmd(addx,-300;sleep,index/8;decelerate,.2;addx,200;);
        GainFocusCommand=cmd(stoptweening;linear,.1;addx,5;diffuse,Color("HoloBlue"));
        LoseFocusCommand=cmd(stoptweening;linear,.1;addx,-5;diffuse,Color("White"));
	};
}
```

## Metrics Glossary
| Metrics values | type | What they do |
| -------------- | ---- | ------------ |
| WrapCursor | bool | Possibly allows you the cursor to loop back to the first item after reaching the end? |
| ScrollerSecondsPerItem | float | The time it takes for your scroller to move from one selection to another. If set to 0, the scroller will not move. |
| ScrollerNumItemsToDraw | int | Number of items to draw. duh. |
| ScrollerTransform | Transform Function | The scroller transform function. |
| ScrollerSubdivisions | float | Normally the scroller will only calculate the next point for the actor to scroll towards in the TransformFunction. Setting this to a value above 1 will add a point for it to tween towards before stopping at the end point. (In English: you can make circular strollers with it.) |
| ShowIcon | bool | If the scroller should load additional actors from Graphics/ScreenName Icon Choice (For example, ScreenSelectPlayMode icon Choice). Unlike scroll choice, icons do not change position when you scroll. Also read the description for PerChoiceIconElement. |
| ShowCursor | bool | If the scroller should load additional actors from Graphics/ScreenName CursorPX (For example, ScreenSelectDifficulty CursorP1 and ScreenSelectDifficulty CursorP2). This seems to be for the difficulty select in MAX~EXTREME style themes. |
| ShowScroller | bool | If the scroller should load actors from Graphics/ScreenName Scroll Choice (For example, ScreenSelectPlayMode Scroll Choice). Setting this to false would defeat the purpose of your scroller... Also read the description for PerChoiceIconElement. |
| WrapScroller | bool | ??? |
| LoopScroller | bool | ??? |
| ScrollerX <br> ScrollerY | float | Take a wild guess. |
| PerChoiceIconElement | bool | If this is true, instead of loading 'Graphics/ScreenName Icon Choice' for every choice, it will instead load 'Graphics/ScreenName Icon ChoiceNAME_OF_CHOICE', where NAME_OF_CHOICE is the name of the choice defined in ChoiceNames of your metrics. I really recommend keeping this false since it's unnecessary and makes your theme very messy. |
PerChoiceScrollElement | bool | Same as above except for 'Graphics/ScreenName Scroll Choice'. I really recommend keeping this false since it's unnecessary and makes your theme very messy. |
| SharedSelection | bool | If there are one or two cursors. I think ShowCursor has to be true for this to work. |
| ChoiceNames | string | A string containing the choices you want in your scroller. For example: "Game,Freestyle,Customize" |
| ChoiceXXXX | [gamecommand](https://github.com/RhythmLunatic/stepmania/wiki/gamecommands) | Where XXXX is a choice you defined with ChoiceNames. The command set here will be executed when pressing start. For example, `ChoiceFreestyle="applydefaultoptions;text,FREE STYLE;setenv,GameMode,freestyle;screen,ScreenSelectPlayMode"` |

There are other metrics values available but it's unlikely you'll need them unless you're an advanced themer or trying to do something from the MAX~EXTREME era.

| Old metrics you probably don't need | type | what they do |
| ----------------------------------- | ---- | ------------ |
| DoSwitchAnyways | bool | ??? |
| AllowRepeatingInput | bool | ??? |
| OverrideSleepAfterTweenOffSeconds | bool | Unknown purpose, false by default. |
| SleepAfterTweenOffSeconds | float | Unknown purpose. 0 by default. |
| NumCodes | int | Unknown Purpose |
| OptionOrderUp, OptionOrderDown, OptionOrderLeft, OptionOrderRight, OptionOrderAuto | ??? | ??? | 
| PreSwitchPageSeconds | float | Controls the animation for multi page scrollers (DDR EXTREME style) |
| PostSwitchPageSeconds | float | Controls the animation for multi page scrollers (DDR EXTREME style) |
| NumChoicesOnPage1 | int | This is for the old DDRMAX~EXTREME style difficulty select where there were two pages. |
| UseIconMetrics | bool | Just... Don't ever touch this. Don't use it. It's insane. |
| CursorPXOffsetXFromIcon <br> CursorPXOffsetYFromIcon | float | Where PX is P1, P2... You need to define it for all the players. | 
| DisabledColor| color | I have no idea what this does. |
| DoublePressToSelect | bool | Take a wild guess. |
| IconChoiceXSwitchToPage1Command <br> IconChoiceXSwitchToPage2Command <br> IconChoiceXOnCommand <br> IconChoiceXOffCommand <br> IconChoiceXOffFocusedCommand <br> IconChoiceXOffUnfocusedCommand | Command (You know, like cmd()) | Where X is the icon index. There is no reason to ever use this. |
| IdleCommentSeconds | float | For the announcer. |
| IdleTimeoutSeconds | float | ??? |
| UpdateOnMessage | MessageCommand? | Possibly subscribes to a broadcast? |

# Creating one using lua
Using lua instead of metrics provides some benefits (along with some drawbacks).

Pros:
- Can have as many scrollers in one screen as you want.
- Can jump more than one value at a time.

Cons:
- Must implement your own input handler (Don't worry, the example tells you how)
- Must reimplement GainFocus and LoseFocus (Don't worry, the example tells you how)
- Scroller items don't know their own index. Can be somewhat dealt with by assigning them an index in a for loop.