Welcome to the Unix-and-Shell-Programming-16CS33 wiki!
command name- ntfs-3g.secaudit
command description-   displays the ownership and permissions  of  a  set  of
       files  on  an NTFS file system, and checks their consistency. It can be
       started in terminal mode only (no graphical user  interface  is  avail‐
       able.)

       When  a volume is required, it has to be unmounted, and the command has
       to be issued as root. The volume can be either a block device  (i.e.  a
       disk partition) or an image file.

       When  acting on a directory or volume, the command may produce a lot of
       information. It is therefore advisable to redirect the output to a file
       or pipe it to a text editor for examination.
Explanation of output-  ntfs-3g.secaudit [options] args

       Where options is a combination of :
              -a full auditing of security data (Linux only)
              -b backup ACLs
              -e setting extra backed-up parameters (in conjunction with -s)
              -h displaying hexadecimal security descriptors saved in a file
              -r recursing in a directory
              -s setting backed-up ACLs
              -u getting a user mapping proposal
              -v verbose (very verbose if set twice)

       and args define the parameters and the set of files acted upon.

       Typing secaudit with no args will display a summary of available options.

