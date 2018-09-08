The information below is mostly based on a 'guessed' understanding of how things might work. My assumptions might be proven wrong, but for the time being, this works for me.

# In short

Debugging ExtendScript that is embedded inside of a CEP panel is not straightforward.

There are two issues to resolve:

1) You need a 'debuggable' ExtendScript engine. CEP will try to create a non-debuggable engine, and we need to apply some smoke and mirrors to get a debuggable engine for our scripts.
2) The paths to the .jsx files as 'seen' by the ExtendScript Toolkit are different to the paths as 'seen' by the ExtendScript engine when it is controlled by CEP. 

In order to work around these issues, you need to carefully launch your extension in a very specific step-by-step procedure. 

# Debuggable Engine

To make the procedure below possible, your ExtendScript code needs to be resilient against running multiple times.

In other words: nothing should work differently if you end up running the main script for your panel two or three times.

The trick is to run the ExtendScript code manually from the ExtendScript Toolkit (a.k.a. ESTK) BEFORE the panel launches. 

Once it has been run from ExtendScript Toolkit, the ExtendScript Toolkit (ESTK) will have a 'grasp' on the engine that will be used.

After that, the CEP panel is started. 

It will re-run your ExtendScript code, and if all goes well that should have have no ill effect. 

The difference is that the code will run in a debuggable engine.

# Path issues

A second issue will cause your breakpoints to fail triggering. 

When we run the code from ESTK, the path to the hostscript is some place on your computer, e.g.
```
~/Downloads/CEPSparker-master/jsx/hostscript.jsx
```
or something like that (Windows will have different paths, but you get the idea).

When the CEP panel launches, it will find the hostscript.jsx relative to the extensions folder, so it will load
```
~/Library/Application Support/Adobe/CEP/extensions/CEPSparker/jsx/hostscript.jsx
```
(again, Windows will have different paths).

The key thing here is that the paths to the hostscript.jsx differ. If you put a breakpoint in some of the scripts, they won't trigger when we call the code from CEP, because the paths are different, and the ESTK assumes that these are different files.

To work around that, we need to run the hostscript.jsx a third time. After the CEP panel is launched, you re-run hostscript.jsx from the ESTK.

By running it one more time, we actually re-load the engine with fresh code, using the paths as seen by ESTK.

# Cookbooks

We'll work through the procedure twice: once using InDesign, once using Illustrator.

## InDesign Cookbook

First, we need to set up some extension to play with. Run through the 'whirlwind cookbook' to set up a dummy basic extension first. 

### Launch InDesign without loading the panel

Launch InDesign. 

I am using InDesign CC 2018 for the screenshots.

If the CEPSparker panel shows up (because you left it visible last time you exited InDesign), you need to close the panel, then quit InDesign, then launch InDesign again.

The main thing is: after InDesign finished launching, the CEPSparker panel should _not_ be visible. If the panel runs when InDesign loads, we lose control over the ExtendScript engine and it ends up being non-debuggable.

### Launch ExtendScript Toolkit

Double-click ExtendScript Toolkit. 

#### Set the correct target app

If no script window opens (e.g. 'Source1'), create a new, empty script (File - New JavaScript).

Then pick the proper InDesign target application from the top-left popup menu.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk001.png" width="600">

#### Load the main .jsx file in ESTK

In our default CEPSparker panel, the file is the hostscript.jsx file.

In other panels, it might have a different name.

If unsure, look at your manifest file to determine what ExtendScript file will be run by the panel.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/manif001.png" width="600">

Open this file in ExtendScript Toolkit.

#### Make sure the file loads in the panel engine

Notice that at the top of the file there is a line
```
#targetengine com.rorohiko.cepsparker.samplepanel_Engine_Id
```
This is a crucial line. 

It was auto-created by the CEPSparkerConfig application.

If you want to debug a panel that was not created by CEPSparkerConfig, you will have to add a very similar line to your main .jsx file.

As noted before, when the CEP panel will be launched, it will create an ExtendScript engine.

This ExtendScript engine will be named with a name that is composed of the extension ID, suffixed with the string "_Engine_Id".

For other panels, you'll need to consult the manifest. Find the extension ID (e.g. `MyPanelID`), and append "_Engine_Id" to it (e.g. `MyPanelID_Engine_Id`).

Add a #targetengine line to the top of your main script (e.g. `#targetengine MyPanelID_Engine_Id`)

#### Debuggable vs. non-debuggable engines

InDesign has two types of ExtendScript engines: debuggable and non-debuggable. 

If we let the panel launch by itself, this engine will be created in a 'non-debuggable' state. Once that happens, we cannot use the ExtendScript Toolkit debugger on that engine.

On the other hand, when ExtendScript toolkit runs a script, any engines it creates are 'debuggable'.

By running a script from ExtendScript Toolkit _before_ the CEP panel runs it, we 'pre-create' an engine in a 'debuggable' state. 

The engine carries the same name as the engine that is used by the CEP panel, and hence we'll end up with a debuggable engine being used by the panel.

#### Set up a debuggable engine for the panel

Run the main jsx file from the ExtendScript toolkit. 

Nothing much will seem to happen, but after you run, an engine with the correct name should be shown in the popup menu.

Before running:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk002.png" width="600">

After running:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk003.png" width="600">

### Launch the panel

Now that the ExtendScript engine has been created, you can switch back to InDesign and launch the panel via the _Window - Extensions - Rorohiko CEP Sparker_ menu item.

### Re-run the code from ESTK

As noted before, the CEP panel has now run the ExtendScript code in our debuggable engine, but it has accessed the main script via a different path. 

As a result, ESTK will not 'map' the breakpoints we might want to add to the source code we see in ESTK.

To correct that we need to re-run the main jsx file from ESTK.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk006.png" width="600">

In this whole process, the main jsx file will be run three times.

### Launch the CEP debugger

To show that it all works, we'll now launch the CEP debugger. Depending on the version of InDesign you're using this might be cefclient, Chrome, Chromium, or Chrome Canary.

In my sample setup, I am using InDesign CC 2018, which works OK with standard Chrome as of this writing.

I launch Chrome, and visit
```
http://localhost:8888
```
Then click on the index.html link. 

Switch to the console.

To verify all works well, type SPRK&lt;Enter&gt;

You should see the SPRK global and be able to inspect it.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/chr003.png" width="600">

### Add a breakpoint in ExtendScript

Open the file utils.jsx in ESTK and put a breakpoint on the first line of the SPRK.logMessage function:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk004.png" width="600">

### Trigger the breakpoint from CEP/JavaScript

Switch back to your Chrome-based debugger console, and type the following command:
```
SPRK.csInterface.evalScript('SPRK.logMessage("hello")');
```
followed by &lt;Enter&gt;

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/chr004.png" width="600">

This causes the CEP JavaScript environment to make a call into the ExtendScript environment.

The breakpoint in ESTK should be triggered.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk005.png" width="600">

## Conclusion

By jumping through a few hoops, we can use a chrome-based debugger side by side with ESTK and debug both ends of a CEP-based panel.

