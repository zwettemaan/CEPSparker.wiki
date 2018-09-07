There are a few notice-worthy traits to CEPSparker:

1) Care is taken to avoid code duplication for debugging: there is only ONE copy of the source code. When debugging, there is no second copy floating around. 

The standard approach is to make a copy of the extension for debugging into a special folder on the computer. 

I've found that eventually leads to problems, when I inadvertently start making changes in the 'live' copy being debugged, rather than in the 'original' source code.

2) Care is taken to encourage code sharing between ExtendScript and JavaScript. Because the two languages are so close, it is feasible to use the same code in both environments. By moving any environment-dependent stuff behind some API, you can write code that is oblivious to whether it is running in ExtendScript or JavaScript.

For example: look at the function 'logError' in the shared_js_jsx/utils.js script. This code is exactly the same for ExtendScript and for JavaScript. 'logError' calls upon another function, 'logMessage'. 

Because logging a message is handled differently in JavaScript and ExtendScript, you'll find _two_ versions of logMessage: one for JavaScript, another for ExtendScript.

The idea is to minimize the amount such 'context-specific' functions, and try to write code that can be shared between both environments. Only low-level functions should exist in two versions, higher-level functions should use shared code.

3) The .debug file is exposed as 'debug'. I personally hate these invisible (on Mac) .debug files. So, the same trick that I use to avoid duplicating the extension for debugging is also used to make 'debug' a visible file.

The 'debug version' of the extension is a symbolic link called .debug, which links to the actual file called debug. That way, the Creative Cloud target app 'sees' what it wants to see (.debug) and the developer can also see what they want to see (debug) and both files are the same.
