# Setup

For this cookbook, you need to have InDesign CC 20xx installed.

You also need to complete the 'whirlwind tour' cookbook on Mac or Windows, so we have a sample panel to debug.

[Whirlwind Tour on Mac](https://github.com/zwettemaan/CEPSparker/wiki/A-Whirlwind-Tour-on-Mac)    
[Whirlwind Tour on Windows](https://github.com/zwettemaan/CEPSparker/wiki/A-Whirlwind-Tour-on-Windows)    

Once you've gone through one of these two cookbooks, you will have a debuggable version of the CEPSparker dummy extension installed in Adobe InDesign CC 20xx

This debugger cookbook continues on after the whirlwind tour cookbook.

# Debugger

The JavaScript code in the CEP panel can be debugged using a Chrome-based browser.

Sadly enough, there is not a single Chrome-based browser app which will debug all versions of CEP. There are a number of bugs, incompatibilities and other shortcomings that make certain versions of CEP incompatible with certain versions of Chrome-based browsers.

Depending on the target app and the version of the target app, you need to use one 
of multiple Chrome-derivatives.

The standard Google Chrome often does not work, and I find myself trying multiple 
Chrome-based browsers, until I find one that works.

The 'Adobe-CEP' area on GitHub contains versions of *cefclient*, and the 
cookbooks provided with various CEP versions sometimes also contain some tips and tricks
to handle debugger issues.

Typical issue are blank windows, or garbled windows, when trying to start
a debug session.

I tend to build a collection of Chrome-based browsers, and try one after the other until I find one that works.

Some links to other Chrome-based browsers to try:

https://www.chromium.org/getting-involved/download-chromium    
https://www.google.com/intl/en/chrome/browser/canary.html    

For cefclient: look for .zip files in:

https://github.com/Adobe-CEP/CEP-Resources/tree/master/CEP_6.x    
https://github.com/Adobe-CEP/CEP-Resources/tree/master/CEP_7.x    
https://github.com/Adobe-CEP/CEP-Resources/tree/master/CEP_8.x    

# Debugging

Start InDesign (any version from CC 2014 onwards should work). 

With InDesign running, select the _Window - Extensions - Rorohiko CEP Sparker_ menu item to activate the extension.

The panel should become visible, and the extension is up and running now.

Point your Chrome browser or cefclient to http://localhost:8888

(note: oftentimes, the http: prefix cannot be omitted. And it is _http_, not _https_).

If you changed the number from 8888 into something else during the whirlwind tour cookbook, you would replace the 8888 value with whatever value you picked.

## Debugger gone bad

Below what it looks like when I use Chrome and InDesign CC 2015. 

At first it looks OK:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/chr002.png" width="400">

but when I click 'index.html' the screen gets all jumbled up and nothing works properly when clicked.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/chr001.png" width="400">

## Debugger working properly

Switching to cefclient works:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/cefc001.png" width="400">

and when I click 'index.html':

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/cefc002.png" width="400">

which shows the console tab. 

If you did not end up on the Console tab, click 'Console' in the top bar.

## Viewing the source code

To view the source code, click 'Sources' at the top.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/cefc003.png" width="400">

If the left-hand sidebar is not disclosed, you might need to click a little disclosure element near the top.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/cefc004.png" width="400">

Explore the JavaScript source code under `js` and under `shared_js_jsx`.

Notice that the CEPSparker setup has used a 4-letter variable SPRK for a global 'container'.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/cefc005.png" width="400">

Nearly all functions, global constants and settings will be stored in this container.

Doing this reduces the chances of inadvertent name clashes with any other libraries that might be used.

## Exploring the console

Switch back to the console by clicking 'Console' near the top.

In the console, you can type JavaScript expressions and commands, and they will be executed. 

This is a powerful tool for inspecting and tweaking things during a debug session.

Type
```
SPRK
```
followed by the &lt;Enter&gt; key. This evaluates the global variable SPRK:

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/cefc006.png" width="400">

By clicking the disclosure triangles, you can inspect the contents of SPRK.

<img src="https://github.com/zwettemaan/CEPSparker/wiki/images/cefc007.png" width="400">


