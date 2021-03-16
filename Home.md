Welcome to the template.inc wiki!

Store Template File Structure 

D = directory 
F = file

---root<br>
------(F) main.js (server)
------(D) rest of back end (modules, etc.)
------(D) public (ejs view & homepage) 
---------(D) css (homepage & utilities)
---------(D) js (general js modules, functions, constants, etc.)
---------(D) partials (ejs templates: headers, footers, etc.)
---------(D) page1 
------------(F) index.ejs
------------(D) css
---------(D) page2
------------(F) index.ejs
------------(D) css
                . 
                . 
---------(F) index.ejs (homepage) 

*view in landscape mode to avoid line wrapping if on mobile*
