## Configuring Sketcher: The external viewer

(Standalone Sketcher script : https://github.com/i-plasm/freeplane-scripts/blob/main/src/scripts/sketcher.groovy)

You may or may not specify an image editor/viewer

If the viewer is not specified or can not be successfully used, then the script will open the
image in the default image viewer.

If you'd like to specify the viewer, follow these steps:

1) (Skip this if you launched sketcher from the Intelligent Popup Menu utility) In your Freeplane 'scripts' directory, Create a file named "sketcher.txt" (lowercase)

2) inside the "sketcher.txt" write the binary/command to your viewer (respecting upper and lower
cases). For instance, for Microsoft Paint, the command is: `mspaint`. But if your environment
does not have such command for your desired viewer, then you must specify the full path to the binary. For instance, the
GIMP 2.10 binary in Windows might look like `C:\Program Files\GIMP 2\bin\gimp-2.10.exe`, and in
MacOS it might look like `/Applications/Gimp-2.10.app/Contents/MacOS/gimp` 

    (NOTE ON MacOS: if
GIMP is the desired viewer, it seems it is best to **NOT** specify the binary in the
'sketcher.txt' file, but rather to set the system to open images with GIMP by default. To do so
go to Finder, right click any PNG file (also repeat the process for .JPG, etc, if you'd like
those associated as well), and select "Get info". In the Info window click the arrow next to
"Open with", then click the menu and select GIMP, and finally click the "Change all..." button.
At least on the MacOS I tested, this was the only way to have the sketch images open in a
existing GIMP instance, not having to launch a new GIMP every time).

3) Save changes in the 'sketcher.txt' file.

4) TIP: TO INDICATE THAT YOU PREFER TO USE THE SYSTEM-ASSOCIATED APPLICATION, WRITE 'system' ON
THE FIRST LINE OF 'sketcher.txt'. ANOTHER FEATURE IS YOU CAN KEEP AS MANY LINES AS YOU WANT IN
THE 'sketcher.txt' FILE, EACH INDICATING A VIEWER BINARY. THE KEY IS THE FIRST UNCOMMENTED LINE (I.E LINE NOT PREFIXED BY THE SYMBOL '#') WILL BE TAKEN AS THE IMAGE EDITOR COMMAND". YOU CAN KEEP THE REST OF LINES FOR EASY REFERENCE IN CASE YOU SWITCH BACK AND FORTH.