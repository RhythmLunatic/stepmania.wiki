Better known as "trigonometry class in action".

# Circular Tween
```lua
--[[
x = x offset
y = y offset
r = radius of circle
Change the second and third argument of scale to the expected range of i. In this case it is a range from 0 to 1 because it's tweening based on the seconds in the timer.

If you don't want to tween based on timer, make i=0, i=i+delta then stop tweening when you have enough of i (so 10 for 10 seconds)
]]
local timer;
local function updateFunction(self,delta)
	local x, y, r = 0, 0, 36.5
	local i = timer:GetSeconds() % 1
	local angle = scale(i,0,1,1,360) * math.pi / 180
	local ptx, pty = x + r * math.cos( angle ), y + r * math.sin( angle )
	self:GetChild("light"):xy(ptx,pty)
	self:GetChild("Numbers"):settext(math.floor(timer:GetSeconds()))
end;

return Def.ActorFrame{
	--Condition=PREFSMAN:GetPreference("MenuTimer");
	InitCommand=cmd(xy,THEME:GetMetric(Var("LoadingScreen"),"TimerX"),THEME:GetMetric(Var("LoadingScreen"),"TimerY"));
	OnCommand=function(self)
		timer = SCREENMAN:GetTopScreen():GetChild("Timer");
		assert(timer,"This screen doesn't seem to have a timer, so the lua timer cannot be loaded.");
		self:SetUpdateFunction(updateFunction)
	end;
	Def.Sprite{
		Texture=THEME:GetPathG("_timer","ring");
	};
	Def.Sprite{
		Name="light";
		Texture=THEME:GetPathG("_timer","light");
		InitCommand=cmd(blend,Blend.Add);
	};
	Def.Sprite{
		Texture=THEME:GetPathG("_timer","remaining");
		InitCommand=cmd(y,-25);
	};
	LoadFont("Timer Numbers")..{
		Name="Numbers";
		Text="99";
	};
};
```