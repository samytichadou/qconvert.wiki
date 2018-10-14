QConvert is a simple command line utility.

It aims at converting on a single right click files (or bunch of files) in command line without GUI.

For now, it's a very rough utility, which can only output h264 files.

![qconvert](https://filedn.com/l1cLtWLFxuk7RgOfhLQBgzu/tumblr%20samytichadou/images/qconvert/qconvert.png)

I wrote it because in my motion design work, i have a lot of "masters files" (meaning full quality videos) which i can't send to client because of the size, and i need a quick and reliable way to convert them. I never found a ffmpeg GUI which has the right-clicking option, so i thought, why not give it a try !

I don't know a lot about unix command line, so for now, QConvert is windows only.

Here's a little walkthrough : 
- Download the latest build
- extract it somewhere convenient
- double click on the SETUP.bat file to install QConvert
- follow the steps of the setup utility and that's it !

Now you have a qconvert menu when you right click on a file anyway on your windows environment !
This menu allows you to transcode, uninstall and setup the conversion parameters again (like in the qconvert setup process)

IMPORTANT : a ffmpeg path has to be set (by right click menu, or through the setup process) for qconvert to work, as it relies entirely through the great ffmpeg library ! 
If you doesn't have it on your computer, here's a [link to their download page](https://www.ffmpeg.org/download.html)

I don't know if i'm going to have some extra time to continue working on this one, but here's a little roadmap.
**Roadmap : **
- image sequence : by right clicking on a file, you can tell qconvert via the menu it's part of an image sequence and it will collect them through the conversion
- support for extra encoding : extend abilities to dnxhd hr, prores, and probably quicktime animation
- preset support for these formats (write your own preset, and find them in the right-click menu)

Hoping this could be useful for some people out there ! don't hesitate to report bugs... you can also take a look at my website : [https://samytichadou.tumblr.com](samytichadou.tumblr.com) or [gumroad page](https://gumroad.com/tonton_)