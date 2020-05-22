ActorScroller is a built in class that's used to display menus such as the title screen, play mode, and style select.

There are two ways to load it. You can create one in lua with Def.ActorScroller{} or you can derive a screen that uses a "built in" actor scroller through metrics.

# Caveats
The icon choice draws below the scroller choice...