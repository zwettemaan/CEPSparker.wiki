# Stuff you need to understand

## ExtendScript vs JavaScript

When automating a Creative Cloud app, you need to navigate two superficially similar environments. 

One one hand, there is an ExtendScript interpreter which is deeply embedded into the Creative Cloud app (InDesign, Illustrator, Photoshop...)

One the other hand, there is a JavaScript interpreter which also running in conjunction with the Creative Cloud app.

The languages used by both these interpreters are very similar; ExtendScript is a dialect of JavaScript.

ExtendScript has features that JavaScript lacks (e.g. E4X)
JavaScript has features that ExtendScript lacks

### ExtendScript

The ExtendScript engine is deeply integrated into the Creative Cloud app. It has access to a DOM (Document Object Model) that represents the documents managed by the app. 

Each Creative Cloud app has a slightly different ExtendScript engine with a slightly different feature set. 

Each Creative Cloud app has a very different ExtendScript DOM. For example, an InDesign document is very different than an Illustrator document. One has 'spreads', 'pages', 'paragraphs',... the other has 'artboards', 'layers',...

All of these engines are quite similar in many respects, but each has its own idiosyncrasies.

ExtendScript is 'inward facing': its main purpose in life is to manipulate the Creative Cloud document. 

ExtendScript has some UI (User Interface) features, but they are very limited. 

