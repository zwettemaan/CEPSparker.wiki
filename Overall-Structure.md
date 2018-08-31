CEP Extensions are a collation of different 'chunks' of code and data.

The CEPSparker project uses separate subfolders to store each kind of 'chunk'.

The most important ones:

- *html*. The html code can be found in the `html` folder.
- *CSS*. The CSS code can be found in the `css` folder.
- *JavaScript* code. This code is used exclusively by the JavaScript engine in the CEP panel. 
  It can be found in the `js` folder.
- *ExtendScript* code. This code is used exclusively by the ExtendScript engine in the targeted Creative Cloud application.
- *Shared ExtendScript/JavaScript* code. This code is used both by the JavaScript engine and the ExtendScript engine. If written carefully, the same code can be reused between these two very distinct environments. This code can be found in the `shared_js_jsx` folder.