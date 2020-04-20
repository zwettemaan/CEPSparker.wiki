# Download

Download and decompress the .zip file from GitHub:

https://github.com/zwettemaan/CEPSparker/archive/release.zip

or (if you want the absolutely latest, possibly unstable):

https://github.com/zwettemaan/CEPSparker/archive/master.zip

# Security issues

More recent versions of Mac OS X are very security-conscious, and the tools in the starter 
project will trigger a few security measures. 

The initialSetupConfigApp.command script needs to be run first to avoid these issues.

## De-quarantaine _SparkerConfig_ and the \*.command scripts

Look in the _Mac_ subfolder.

Right-click the command-line script

    Mac/initialSetupConfigApp.command

and select 'Open' from the context menu. 

Allow the script to run. Be careful - the buttons on the dialog that follows are 
positioned in unexpected places and it is easy to get confused and inadvertently 
click the 'Cancel' button without noticing. Close the Terminal window afterwards.

This script will 'de-quarantaine' _SparkerConfig_ and the \*.command scripts, 
telling Mac OS X it is OK to run them without setting up a protective sandbox. 
If you forget to do this, _SparkerConfig_ will end up running in a 'sandbox' 
where it does not have access to the rest of the unzipped information, and nothing 
will work.

# Generate the project from the templates

Double-click the
 
    SparkerConfig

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

Double-click the

    Mac/localDebugInstall.command

Allow the script to run, and close the Terminal window afterwards.

First, this script will set the CEP debug flag on your computer, which allows you to run 
the extension without having a proper code signature.

Then the script will create a subfolder for the extension in

    ~/Library/Application Support/Adobe/CEP/extensions

In this subfolder, a number of symbolic links will be created that lead back to
the source folders for the panel.

There is only one copy of the source code files in existence, and it is 
'hot-linked' into the Adobe extensions folder, so the target app will load 
the extension directly from your source code folder when it is restarted.

Launch your target application and check under 'Window - Extensions'. 

The extension should be listed as 'Rorohiko CEPSparker', and the panel should appear 
when you select the menu item.