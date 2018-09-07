# In Short

Debugging ExtendScript that is embedded inside of a CEP panel is not straightforward.

You need to carefully launch your extension in a very specific manner. 

Also, your ExtendScript code needs to be resilient against running twice - i.e. it should not act weird when the same code is run a second time.

The trick is to run the ExtendScript code manually from the ExtendScript Toolkit BEFORE the panel launches. 

Once it's run from ExtendScript Toolkit, the toolkit will have a firm 'grasp' on the code.

Then the CEP panel is started. It will re-run your ExtendScript code, and if all goes well that will have no ill effect. 

We'll work through the procedure twice: once using InDesign, once using Illustrator.

# InDesign Cookbook

First, we need to set up some extension to play with. Run through the 'whirlwind cookbook' to set up a dummy basic extension first. 

## Launch InDesign Without Loading the Panel

Launch InDesign. I am using InDesign CC 2018 for the screenshots.

If the CEPSparker panel shows up (because you left it visible last time you exited InDesign), you need to close the panel, then quit InDesign, then launch InDesign again.

The main thing is: after InDesign finished launching, the CEPSparker panel should _not_ be visible.

## Launch ExtendScript Toolkit

Double-click ExtendScript Toolkit. 

If no script window opens (e.g. 'Source1'), create a new, empty script (File - New JavaScript).

Then pick the proper InDesign target application from the top-left popup menu.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk001.png" width="400">

If unsure, look at your manifest file to determine what ExtendScript file will be run by the panel.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/manif001.png" width="400">

With the default CEPSparker panel, the file is called `jsx/hostscript.jsx`, but for other panels, the name of the file might be different.

Open this file in ExtendScript Toolkit.

Notice that the file has a line
```
#targetengine com.rorohiko.cepsparker.samplepanel_Engine_Id
```
This is a crucial line. 

When the CEP panel will be launched, when it comes to run the ExtendScript that is named in the manifest file, it will create an ExtendScript engine. 

This ExtendScript engine will be named with a name composed of the extension ID, suffixed with the string "_Engine_Id".

InDesign has two types of ExtendScript engines: debuggable and non-debuggable. 

If we let the panel launch by itself, this engine will be created in a 'non-debuggable' state. Once that happens, we cannot use the ExtendScript Toolkit debugger on that engine.

When ExtendScript toolkit runs a script, any engines it creates are 'debuggable'.

By running a script from ExtendScript Toolkit, we 'pre-create' an engine in a 'debuggable' state. Because it carries the same name as the engine that is used by the CEP panel, we'll end up with a debuggable engine being used by the panel.

So, run the hostscript.jsx from the ExtendScript toolkit. Nothing much will seem to happen, but after you run, the engine should be shown in the popup menu.

Before running:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk002.png" width="400">

After running:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/estk003.png" width="400">

