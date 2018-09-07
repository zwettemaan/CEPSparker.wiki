# In short

Debugging ExtendScript that is embedded inside of a CEP panel is not straightforward.

You need to carefully launch your extension in a very specific manner. 

Also, your ExtendScript code needs to be resilient against running twice - i.e. it should not act weird when the same code is run a second time.

The trick is to run the ExtendScript code manually from the ExtendScript Toolkit BEFORE the panel launches. 

Once it's run from ExtendScript Toolkit, the toolkit will have a firm 'grasp' on the code.

Then the CEP panel is started. It will re-run your ExtendScript code, and if all goes well that will have no ill effect. 

We'll work through the procedure twice: once using InDesign, once using Illustrator.

# InDesign Cookbook

First, we need to set up some extension to play with. Run through the 'whirlwind cookbook' to set up a dummy basic extension first. 

## Launch InDesign without loading the panel

Launch InDesign. I am using InDesign CC 2018 for the screenshots.

If the CEPSparker panel shows up (because you left it visible last time you exited InDesign), you need to close the panel, then quit InDesign, then launch InDesign again.

The main thing is: after InDesign finished launching, the CEPSparker panel should _not_ be visible.

## Launch ExtendScript Toolkit

Double-click ExtendScript Toolkit. 

### Set the correct target app

If no script window opens (e.g. 'Source1'), create a new, empty script (File - New JavaScript).

Then pick the proper InDesign target application from the top-left popup menu.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk001.png" width="400">

### Load the main .jsx file in ESTK

If unsure, look at your manifest file to determine what ExtendScript file will be run by the panel.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/manif001.png" width="400">

With the default CEPSparker panel, the file is called `jsx/hostscript.jsx`, but for other panels, the name of the file might be different.

Open this file in ExtendScript Toolkit.

### Make sure the file loads in the panel engine

Notice that the file has a line
```
#targetengine com.rorohiko.cepsparker.samplepanel_Engine_Id
```
This is a crucial line. 

It was auto-created by the CEPSparkerConfig application.

If you want to debug a panel that was not created by CEPSparkerConfig, you will have to add a very similar line to your main .jsx file.

When the CEP panel will be launched, it will create an ExtendScript engine.

This ExtendScript engine will be named with a name that is composed of the extension ID, suffixed with the string "_Engine_Id".

### Debuggable vs. non-debuggable engines

InDesign has two types of ExtendScript engines: debuggable and non-debuggable. 

If we let the panel launch by itself, this engine will be created in a 'non-debuggable' state. Once that happens, we cannot use the ExtendScript Toolkit debugger on that engine.

On the other hand, when ExtendScript toolkit runs a script, any engines it creates are 'debuggable'.

By running a script from ExtendScript Toolkit before the panel runs it, we 'pre-create' an engine in a 'debuggable' state. 

The engine carries the same name as the engine that is used by the CEP panel, and hence we'll end up with a debuggable engine being used by the panel.

### Set up a debuggable engine for the panel

Run the main jsx file from the ExtendScript toolkit. Nothing much will seem to happen, but after you run, an engine with the correct name should be shown in the popup menu.

Before running:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk002.png" width="400">

After running:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk003.png" width="400">

### Launch the panel

Now that the ExtendScript engine has been created, you can switch back to InDesign and launch the panel via the _Window - Extensions - Rorohiko CEP Sparker_ menu item.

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

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/chr003.png" width="400">


