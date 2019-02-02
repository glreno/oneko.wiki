Configuration file
==================

The kitty can be controlled by a config file, which overrides the internal settings.

The config file is ~/neko.properties (On Windows, that would be C:\Users\username\neko.properties) The internal settings are in src/main/resources/neko.properties; you can copy that file to your home directory and modify it.

The properties are read on startup and when you click on the kitty.
If you run the jar from the command line, you can verify that 'your' file is being used by setting the "hello" property.

Lines that start with # are comments. The settings are listed below, along with their default values.
(If you edit the internal file, please update this wiki!)

## Text
* Message to print when the settings are loaded. This is commented out in the default file.
<br>hello=Hello, world!
* Window title (Default is the kanji "neko", &#x732b;)
<br>windowTitle=\u732b

## Distances
* Distance that the mouse must be from the sleeping kitten to wake it
<br>triggerDistance=64
* How fast the kitty runs
<br>runDistancePerFrame=16
* offset from the mouse (pixels) that the kitty will be chasing.
<br>offsetx=-2
<br>offsety=-3
* how close the kitty needs to get to the mouse
<br>catchDistance=2

The difference between catchDistance and offset is that the
catchDistance lets the kitty miss the goal by a bit.
The offset actually moves the goal. As long as offset>catchDistance,
the kitty shouldn't interfere with the mouse too much.

## Animation
* Framerates for various animations (frames per second)
Keep in mind there are only two frames per animation!
<br>maxFramerate=10
<br>runFramerate=8
<br>sitFramerate=3
<br>sharpenFramerate=3
<br>scratchFramerate=10
<br>loadFramerate=20
* Delays for various animations (microseconds)
<br>sleepDelay=1200
<br>yawnDelay=1500
<br>surpriseDelay=1000

