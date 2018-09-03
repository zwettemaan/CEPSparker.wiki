_CEPSparkerConfig_ is an app written in Xojo.

Xojo can be found here:

https://xojo.com

For reference, all source code is provided, but the ready-to-run application is included
in the .zip file; there is no need to build this app yourself.

I used Xojo so I could provide WYSIWYG apps for Mac and Windows. 

Furthermore, _CEPSparkerConfig_ does not contain any 'secret sauce'. You can easily perform the same
tasks manually.

_CEPSparkerConfig_ will:

    - search the text files under _Templates_ for placeholder 
      patterns `$$PLACEHOLDER$$`
    - read the ProjectConfig.txt file to determine what default 
      values to use for placeholders.
    - show the placeholders with their default values to the user
    - allow the user to tweak various settings and values
    - when the user clicks 'Generate', do a search-and-replace 
      with the user-provided placeholder replacements 
    - depending on the user selection, it will also select 
      between multiple variants of some key files. For example, 
      there are multiple manifest.xml files in the Templates folder, 
      and depending on the CEPVERSION selected, one of them will 
      be picked.
    - process conditional expressions, very similar to how a C 
      preprocessor works, but using '$include/$if' (with a dollar 
      sign) instead of '#include/#if'. I am using a '$' instead 
      of a '#' prefix to avoid clashes with the use of #include 
      in ExtendScript.
    
After this, the project is ready to install and/or tweak.