#Welcome to the TRIK-Upload wiki!
**TRIK-Upload** is quite minimalistic in many senses hence one doesn't need a big Wiki to use this plugin right.

But it might be useful to see the complete use case (from installation to actual running). And there are still might be a couple of things to point out.

First of all let me clarify what TRIK-Upload does exactly.
It simply uploads your Release\* folder (omitting .vshost all VS files) to remote machine. Despite simple task it handles a lot of cases to get it done right. 
After uploading you can start and terminate your applications with TRIK-Upload (receiving output directly to VS pane).

So that is all.

##Requirements
To work with **TRIK-Upload** you need to set up ssh-server on your remote device.
An attempt to run uploaded project assumes you has working mono distribution. TRIK-Sharp doesn't require any specific mono version, but needs mono to be set in your PATH.

## Installing
Instead of usual documentation we will get through installing and simple usage example.

As it's been said in the README, **TRIK-Upload** can be installed from Visual Studio extension gallery.

You can go to [TRIK-Upload page](https://visualstudiogallery.msdn.microsoft.com/bb3b4bd8-d612-4a86-a75a-62d224de6632). But I'd rather install it directly from the VS

+ Use "Tools > Extensions and Updates" to get in the VS extensions gallery. 
[[media/installing1.png]]

+ Switch to "Online" tab, then type TRIK-Upload in the search box.
[[media/installing2.png]]
+ Visual Studio will kindly offer you to restart VS instance. Do consider following this (VS will even reopen your current project and files).
+ All UI in TRIK-Upload that is used for configuration and working is presented as a single toolbar. Another part of the user interface is implemented with VS status bar and output pane. A toolbar will be probably hidden in VS by default. Please press the right button on a mouse or trackpad in toolbar zone and then active TRIK-Upload toolbar as follows:  
[[media/installing3.png]]

## Using
If installation succeeds then you should see small toolbar with listbox and several buttons for working with remote controller as well as friendly output pane (It might be also hidden by your VS, dock output pane for better experience).

The next part of this wiki is a simple workflow. Here's the C# solution with a program (that you might have already noticed in the installing part), that prints values in a loop. To run this program on a Raspberry Pi or other remote linux machine (in my case it's TRIK) you need to set up a connection with this device.

The following steps are self-explanatory, so let us cover them briefly.
+ The default ip for remote controller is 192.168.1.1. If it doesn't match your needs, press "Manage Controllers". [[media/working1.png]]
+ Configure a new profile for your device. [[media/working2.png]]

+ Select your profile in a listbox. It will cause a connection routine the details of which you can spot in an output pane and VS statusbar. [[media/working3.png]]
+ To work with a certain project press Properties button (wrench) on a toolbar (our solution consists of one project, so there's only one available option). [[media/working4.png]]

+ After successful connecting press "Upload" button, it'll copy all of the files in you Release\ folder. Notice that TRIK-Upload works only with Release builds (as created for IoT devices, where difference in configurations may be significant). That's why it forces you to use "Release Build" configuration for your project when uploading (in case you have not updated release build for latest changes) [[media/working5.png]]
##Results
Here is the final result of our work. The uploaded program is running on a remote device. We can see the interactive output from program. [[media/result-small.gif]]
Hope this helps.


