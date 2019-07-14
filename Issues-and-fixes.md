I try my best to make this as easy and simple to use as possible but sometimes there are issues out of my hands. This page documents issues and fixes wherever they are found only if they cannot be avoided.

# Windows
* Compiling for win doesn't work
  * Please don't compile for win-x86 or win-x64, please use win7-x64 (Framework limitation)

# Mac OS
None so far!

# Linux
* (Possibly Solus only) Program stops loading suddenly with the only output being 'aborted'
  * I don't know why the program suddenly will stop working or how it worked at all but the solution is to install the gtk3 libraries (for Solus 4, this is is the libgtk-3 package)
* I compiled the program using Visual Studio on Windows but whenever I load a video, it crashes
  * Please use either the dotnet SDK command or [Avalonia Studio](https://github.com/VitalElement/AvalonStudio) to compile this for Linux