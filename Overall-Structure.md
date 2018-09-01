CEP Extensions are a collation of different 'chunks' of code and data.

The CEPSparker project uses separate subfolders to store each kind of 'chunk'.

- *html*. The html code can be found in the `html` folder.

- *CSS*. The CSS code can be found in the `css` folder.

- *JavaScript* code. This code is used exclusively by the JavaScript engine in the CEP panel. 
  It can be found in the `js` folder.

- *ExtendScript* code. This code is used exclusively by the ExtendScript engine in the targeted Creative Cloud application. It can be found in the `jsx` folder.

- *Shared ExtendScript/JavaScript* code. This code is used both by the JavaScript engine and the ExtendScript engine. If written carefully, the same code can be reused between these two very distinct environments. This code can be found in the `shared_js_jsx` folder.

- *Manifest*. The *manifest.xml* file can be found in the `CSXS` subfolder.

- *Debug Info*. There is a debug settings file named `debug`. This file defines the port number used for debugging JavaScript from a Chrome-derived browser. 

The 'live' version of this file in the extensions folder is actually called `.debug` (with a leading period in the name) which makes it invisible in the Mac Finder.

To avoid hard-to-understand issues, the CEPSparker project uses the name `debug` for this file (no leading period), and then uses a symbolic link/junction to make the file appear as `.debug` to the target application, while at the same time being accessible as `debug` in the project folder.

Because the files are linked, you can simply edit the `debug` file in the project folder if you want to change the port number - the `.debug` file is just a symbolic link back to the `debug` file, so any changes you make will be picked up on restart of the target app.


