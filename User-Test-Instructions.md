* First, open a file manager to home and create a folder called syncd, then inside that create a folder called "Documents".

* Now, in a terminal, do:

          syncd-add -h
          syncd-add file:///home/user/syncd/Documents dropbox:///Documents
          syncd

* You should get a browser prompt for access; allow it. You will at this point get an authentication string; copy-paste it into the terminal window and hit <Enter>.

* Now open or switch to ~/syncd/Documents. Try to create a folder, then make a text file in that folder (names don't matter).                                                      

* Now try to add another rule to sync it back to another dir.
