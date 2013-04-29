[Big list of basic UNIX commands »](http://www.tutorialspoint.com/unix/unix-useful-commands.htm) 

[Another list over there »](http://mmb.pcb.ub.es/~carlesfe/unix/tricks.txt) - Unix tricks

**map ports, useful for MapBox, PostGIS on other machines, etc**

    ssh -gvN -L 5433:localhost:5432 geo.stamen

**Trouble shooting ssh tunnel, gunicorn process, etc:**

    $ ps auxwww | grep ssh

    nvkelso  40396   0.0  0.0  2436228   2080 s001  T     4:04PM   0:03.13 ssh -gvN -L 5433:localhost:5432 geo.stamen

    nvkelso    279   0.0  0.0  2486800    388   ??  S     1Jul11   0:00.61 /usr/bin/ssh-agent -l

    nvkelso  41310   0.0  0.0  2425524    172 s001  U+    5:25PM   0:00.00 grep ssh

    nvkelso  40600   0.0  0.0  2435168   1080 s004  S+    4:24PM   0:00.02 ssh geo.stamen

    nvkelso  40473   0.0  0.0  2435168   1156 s002  S+    4:11PM   0:00.04 ssh geo.stamen

    $ kill -9 40396

    $ ps auxwww | grep ssh

    nvkelso    279   0.0  0.0  2486276    376   ??  S     1Jul11   0:00.61 /usr/bin/ssh-agent -l

    nvkelso  41315   0.0  0.0  2435120    560 s001  R+    5:25PM   0:00.00 grep ssh

    nvkelso  40600   0.0  0.0  2435168   1080 s004  S+    4:24PM   0:00.02 ssh geo.stamen

    nvkelso  40473   0.0  0.0  2435168   1156 s002  S+    4:11PM   0:00.04 ssh geo.stamen

    [1]+  Killed                  ssh -gvN -L 5433:localhost:5432 geo.stamen

    $ ssh -gvN -L 5433:localhost:5432 geo.stamen

**Kill all active python processes**

sudo killall -9 python

**Kill all active postgres processes**

sudo killall -9 postgres


**Screen**

* [Manage Terminal sessions, between restarts](http://www.slac.stanford.edu/grp/cd/soft/epics/extensions/iocConsole/screen.1.html) - Better defaults for Screen [https://gist.github.com/nvkelso/5485267](gist) from @mojodna.

**Shell Scripts**

* [Unix Scripting](https://supportweb.cs.bham.ac.uk/documentation/tutorials/docsystem/build/tutorials/unixscripting/unixscripting.html) - Automate repetitive tasks.

**Less is more**

* http://en.wikipedia.org/wiki/Less_(Unix)

**Auto-complete in Bash sheell**

* http://embraceubuntu.com/2006/01/28/turn-on-bash-smart-completion/

**How to make a file executable (chmod 755):**

`chmod 755 filename`

**Make this directory writeable**

`sudo chgrp -R admin .` << to make sure it's in the right group, not always nec.

`sudo chmod -R g+w .`

**IBM has a good [manual of basic unix commands](http://publib.boulder.ibm.com/infocenter/pseries/v5r3/index.jsp?topic=/com.ibm.aix.cmds/doc/aixcmds1/basename.htm)** in plain English with examples.