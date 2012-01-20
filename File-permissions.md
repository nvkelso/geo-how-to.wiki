**When I can’t write to anyone else’s folder on studio:**

Make sure the files are owned by group of “users” not someone’s username.

`sudo chgrp -Rv users foldername`

note: can use . instead of foldername if already cd’d into that folder.

Then:

`sudo chmod -vR g+w foldername`

**Shell’s setup script needs to be **

`umask 002`

**Set to read-write-execute for TileStache preview permissions:**

`chmod a+x tile.cgi`