This is Miklos TODO list. Some of the things are obsolete, and the motivation/meaning of some of them has been lost, but I'm preserving it here for now.

caching issues:


- ctime flush with writeback caching
- allow kernel ctime to be bundled with ops modifying it
- entry invalidation tweaks (possibility to cache negative entry after unlink)
- optional time modification in kernel
- eof caching problem
- page revalidation on read
- I want really low priority for my cached pages.  Can they start out
  'old' so they will be thrown out on the first oportunity?
- cache directory contents
- cache symlinks
- allow lookup to return no attributes (attr_valid = 0)
- in change_attributes() check mtime and if changed -> invalidate pages
- does order of attribute setting/invalidate pages matter?
- read should check attributes after cache timeout
- File size change could cause some strange behavior WRT the page cache.
- collect/free stale dentries
- xattr caching (cap_inode_need_killpriv() calls ->getxattr() on every write)
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/7833/focus=7852
- write caching (pre-reservation, mtime caching)
- revalidate should be more forceful when encountering a stale entry
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12796




doc:


- document serializations on fuse interface
- write developer documentation


kernel mount:


- disassociate sync unmount from blkdev
- unprivileged sync umount (configurable)
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12738/focus=12751
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12945
- auto umount on death of fuse daemon
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12341/focus=12726
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12756
- remount operation
- fuseblk should return ENOTCONN on mount if sb is not connected


interfaces:


- pass "fatal signal" flag to filesystem
- inotify support
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/11539
- foreign operations on nodes (readlink a regular file, etc...)
- "copy" operation (via splice for example)
- pass string length in lowlevel ->lookup() in libfuse-3.0
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/7855
- splice read optimization
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/10856
- parallel writes with direct IO
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12241
- align buffers for read and write
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12363/focus=12378




kernel misc:


- bad freezer interaction
- pass current group list to userspace
- increase max read/write size
- allow mknod of device for unprivileged user
- allow mmap when file size isn't known in advance
- fix too deep directories
- fix unlimited dentry use
- check ACLs with default permissions
- do something with trusted xattrs for unprivileged mounts
        http://thread.gmane.org/gmane.linux.kernel.lsm/17474
- concurrent writes to the same file


misc:


- 'struct timespec' not being defined without '#define _POSIX_C_SOURCE 199309'
- ulockmgr protocol cleanup (make it 64/32bit compatible)
- message logging interface
- don't kill filesystem processes on shutdown, wait until umount
- fix hard linked sockets/pipes in high level lib
- add -n option to not write mtab
- install in lib64 on x86_64
- fuse_main() returns an error even on success (???)
- duplicate kernel locking in library and document locking rules
- fix "user" option handling in /etc/fstab
- initialize the generation variable in 'struct fuse' with the time-of-day instead of with 0
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/11645
- "hard_remove" and "nopath" options should perhaps not be user configurable 
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/12984/focus=13035
- maybe change working directory for the inital  process when backgrounding...


maybe not:


- pass refcount in flush (???) (dshaw needs this) rather pass "final" flag


In -mm:


done:


- implement readdirplus for the high level API
        http://thread.gmane.org/gmane.comp.file-systems.fuse.devel/11941/focus=12735
- write caching (mtime caching)
- 64 bit fuse_ino_t in libfuse-3.0
- readdirplus interface
- utimens interface cleanup
- add separate timeout for nodes in libfuse cache (for NFS ESTALE problem)
- batch forget requests
- dynamic hash tables in libfuse
- load module if needed, but only if started with privileges (udev now
  does module autoloading)
- option to turn off path generation in read/write/etc
- zero copy read and write
- get rid of (or make configurable) max background requests
- comma escaping in option parsing
- add cache invalidation operations (patch from muirj)
- data, attr, entry invalidation operations
- allow filesystem to return -EPIPE for lseek
- lseek(SEEK_END) correctness
- select/poll on regular files (or directories)
- append mode write
- get rid of out-of-tree fuse module
- move knfsd support to mainline
- ilookup operation for knfsd get_dentry() (muirj has patch)
- use device number instead of connection counter in control filesystem
- change file size on short/long read
- fix symbol version for uCLinux
- use st_blksize from getattr
- get rid of ENOENT error on interrupt
- atomic open+truncate
- update README with all fuse options (attr_timeout, etc)
- fix sticky bit handling in sshfs
- update  root inode attrs before ops (e.g. mkdir, rmdir) are performed on it
- umount by "id" not by mountpoint: if filesystem is lazy unmounted
  and the same mountpoint is used again the old mount will take down
  the new one with it.
- per-node locking in library to protect interrupted calls
- allow successful negative lookup (with entry timeout)
- file locking operations
- in open don't invalidate pages if mtime/size are unchanged (left to
  userspace)
- write should return new attributes (write invalidates the attributes)
- handle changed filetype more intelligently
- disallow shared writable mapping for non-root
- secure mount using "cd mountpoint; mount ."
- clean up option passing
- ordering of requests (fsync, and sync writepage)
- separate timeouts for inode attributes and dentry revalidation
- silly renaming of deleted but open files (in userspace if possible)
- change statfs library interface
- statfs counters should be 64bit
- generation number in addition to ino
- nanosec time precision
- configurable cache timeout
- better interface version checking
- fusermount should have a lazy flag (and lazy should not be the default)
- non-binary mount option
- remove #define _FILE_OFFSET_BITS 64 from fuse.h and add a #if blabla != 64 #error
- shared library
- go into background after mount is succesful (?)
- when exiting due to actual unmount, don't try to unmount (doesn't metter,
  now it's done quietly)
- if filesystem returns EOPNOTSUPP for *xattr then kernel should not try again
   for this filesystem, same goes for ENOSYS probably
- optimization: don't need to get directory contents on open (find
  uses directory file handle without getting contents)
- common mount flags
- allow different filesystem types (not just fuse) in /proc/mounts

