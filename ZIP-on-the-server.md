Better zip on server

1. To ZIP up a deploy folder and send to a client (without the .svn dirs in it):

`svn export svn+ssh://sub.domain.com/var/svn/projectname/trunk/subdirs/ destination_folder_name`

2. then Zip that up...

`zip -r out.zip out`

(where -r is recursive, actually getting the files and dirs in that dir)

See how much filesize you saved

`du -h out.zip`

then use Transmit to copy ZIP to local machine