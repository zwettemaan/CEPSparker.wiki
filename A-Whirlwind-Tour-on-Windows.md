# Download 

Download and decompress the .zip file from GitHub:

https://github.com/zwettemaan/CEPSparker/archive/release.zip

or (if you want the absolutely latest, possibly unstable):

https://github.com/zwettemaan/CEPSparker/archive/master.zip

# Security issues

Some .bat scripts will need to be performed from a command line shell with
administrative permissions.

To make it easier to get such a shell, there is a double-clickable file
called
```
Windows\sudo.bat
```
in the CEPSparker project folder.

# Generate the project from the templates

Double-click the
``` 
Windows\SparkerConfig.exe
```
icon. You will now be presented with a table where you can configure some important values. 

If you're only trying things out, you can leave all options unchanged and click 'Generate' 
immediately. The default sample will target InDesign.

If you're getting ready to build a 'real' CEP panel, you will need to change the dummy 
default values into 'real' values. Check the cookbook further down, where I'll discuss 
all the options in detail.

Two important values to pay attention to are the port number and the target app. 

The default target is InDesign; you need to pick another target app from the popup 
menu if you want to use another Creative Cloud app.

The port number is used for debugging.

You might have multiple CEP panels installed, and in order to debug all of them, each 
panel needs to be assigned a unique network port number.

The default port number presented is 8888. If you are dealing with multiple panels, 
make sure to use a different port number (e.g. 8889, 8890, 8891...) for each panel.

# Install the extension

From Windows Explorer, double-click the 
```
Windows\sudo.bat
```    
script to start a shell with administrative permissions.

The current directory should be set to the Windows CEPSparker Windows subdirectory.

In this shell, type 
```
localDebugInstall
```  
followed by the &lt;Enter&gt; key, which will launch the Windows\localDebugInstall.bat script. 

First, this script will set the CEP debug flag on your computer, which allows you to run 
the extension without having a proper code signature.

Then the script will create a subdirectory for the extension inside

    %APPDATA%\Adobe\CEP\extensions

In this subdirectory, a number of symbolic links will be created that lead back to
the source folders for the panel.

There is only one copy of the source code files in existence, and it is 
'hot-linked' into the above Adobe extensions directory, so the target app will load 
the extension directly from your source code directory when it is restarted.

Launch your target application and check under 'Window - Extensions'. 

The extension should be listed as 'Rorohiko CEPSparker', and the panel should appear 
when you select the menu item.