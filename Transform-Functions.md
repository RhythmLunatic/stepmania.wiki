# I'll get to it eventually

Special functions that update every frame. Kind of?

A very basic example:
```lua
ScrollerTransform=function(self,offsetFromCenter,itemIndex,numItems) \
	self:x(offsetFromCenter * SCREEN_WIDTH); \
end;
```