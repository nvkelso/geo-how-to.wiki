[View sample Makefile »](https://github.com/migurski/HighRoad/blob/master/Makefile)

[Tutorial for Makefile syntax »](http://www.opussoftware.com/tutorial/TutMakefile.htm)

[Advanced make syntax »](http://www.gnu.org/software/make/manual/make.html)

**Render all the images using the stylesheets:**

`make`

Note: use the -j4 flag to use four processes (geo only has 4 cores)

`make -j4`

**View the results:**

`http://localhost/~me/projectname/index.html`


**IBM has a good [manual of basic unix commands](http://publib.boulder.ibm.com/infocenter/pseries/v5r3/index.jsp?topic=/com.ibm.aix.cmds/doc/aixcmds1/basename.htm)** in plain English with examples that can be called from Makefiles (like `basename` for referencing file objects).