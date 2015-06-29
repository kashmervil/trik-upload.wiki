#Welcome to the TRIK-Upload wiki!
**TRIK-Upload** is quite minimalistic in many senses, so, in my opinion, there's no need for big Wiki to use this plugin right. 

But it might be useful to see the complete use case (from installation to actual running). And there's still might be a couple of things to point out.

First of all it needs to be figure out what **TRIK-Upload** exactly does.
It simply uploads your "Release\*" folder (omitting .vshost all VS files) to remote machine. Despite simple task it handles a lot of cases to get it done right. 
After uploading you can start and terminate your applications with TRIK-Upload (receiving output directly to VS pane).

So that is all.

##Requirements
To work with **TRIK-Upload** you need to set up ssh-server on your remote device.
Attempt to run uploaded project assumes you has working mono distribution. TRIK-Sharp doesn't require any specific mono version, but needs mono to be set in your PATH.

## Installing
Instead of usual documentation we will get through installing and simple use case.

As it's been said in the README, **TRIK-Upload** can be installed from Visual Studio extension gallery.

You can go to [TRIK-Upload page](https://visualstudiogallery.msdn.microsoft.com/bb3b4bd8-d612-4a86-a75a-62d224de6632). But I'd rather install it directly from the VS

+ Use "Tools > Extensions and Updates" to get VS extensions gallery 
[[media/installing1.png]]

+ Switch to "Online" tab, then type TRIK-Upload in the search box
[[media/installing2.png]]
+ Visual Studio will kindly offer you to restart VS instance. Do consider following this (VS will even reopen your current project and files).
+ All user interface in TRIK-Upload that is used for configuration and working is presented as a single toolbar. Another part of UI is implemented with VS status bar and output pane. A toolbar will be probably hidden in VS by default. Please press the right button on a mouse or trackpad in toolbar zone and then active TRIK-Upload toolbar as follows  
[[media/installing3.png]]

## Using
If installation succeed you should see small toolbar with listbox and several buttons for working with remote controller as well as friendly output pane.
[[media/working1.png]]
[[media/working2.png]]
[[media/working3.png]]
[[media/working4.png]]
[[media/working5.png]]



