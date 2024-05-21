## Configuring Sketcher: The external viewer

**IMPORTANT: The [standalone](https://github.com/i-plasm/freeplane-scripts/blob/main/src/scripts/sketcher.groovy) Sketcher script is now superseded by the Sketcher service bundle within IntelliFlow - an intelligent service-provider menu for Freeplane -. Any updates and maintainance will go toward the Sketcher IntelliFlow service bundle. Get IntelliFlow here: https://github.com/i-plasm/freeplane-scripts/wiki/IntelliFlow-Updates. These instructions pertain to the Sketcher service bundle.**

You may or may not specify an image editor/viewer. 

> [!IMPORTANT]
> **(draw.io)** if your viewer is **draw.io** please keep in mind these requirements: https://github.com/freeplane/freeplane/discussions/1496#discussioncomment-9479024

If the viewer is not specified or can not be successfully used, then the script will open the
image a suggested viewer.

If you'd like to specify the viewer, follow these steps:

1) Launch IntelliFlow and go to the configuration service (` Sketcher -> Configuration `). This will open the configuration text file ` sketcher-service-config.txt `. 

2) Find the binary/command to your viewer (respecting upper and lower
cases).  **Any viewer should work as long as it understands the syntax `[my_viewer_binary] [image_filepath]` for opening files.**

    For instance, for Microsoft Paint, the command is: `mspaint`. But if your environment
does not have such command for your desired viewer, then you must specify the full path to the binary. For example, the
GIMP 2.10 binary in Windows might look like `C:\Program Files\GIMP 2\bin\gimp-2.10.exe`, and in
MacOS it might look like `/Applications/Gimp-2.10.app/Contents/MacOS/gimp` 

    (**NOTE ON MacOS**: if
GIMP is the desired viewer, it seems it is best to **NOT** specify the binary in the
'sketcher.txt' file, but rather to set the system to open images with GIMP by default. To do so
go to Finder, right click any PNG file (also repeat the process for .JPG, etc, if you'd like
those associated as well), and select "Get info". In the Info window click the arrow next to
"Open with", then click the menu and select GIMP, and finally click the "Change all..." button.
At least on the MacOS I tested, this was the only way to have the sketch images open in a
existing GIMP instance, not having to launch a new GIMP every time).

   (**NOTE ON LINUX:** If your Freeplane installation is a FlatPak, unfortunately you can not configure a custom viewer. In contrast, the 'bin/portable' Freeplane version is able to use the viewer binaries of your choice.)

3) Write the binary/command in your configuration file, making sure it is the first uncommented line (i.e line not prefixed by the symbol '#'). Then save changes to the file.

4) TIP: To indicate that you prefer to use the system-associated application, write ` default ` on the first line of ` sketcher-service-config.txt `. You can keep as many lines as you want, each indicating a viewer binary for easy reference or to switch back and forth. The key is the first uncommented line (i.e line not prefixed by the symbol '#') will be taken as the image editor command. See these examples:

Example of a configuration file for Windows:

~~~
mspaint
C:\Program Files\GIMP 2\bin\gimp-2.10.exe
#default
~~~

Example of a configuration file for Linux:

~~~
drawing
#default
~~~