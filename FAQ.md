[TOC]

## General

#### How can I umount a filesystem?

FUSE filesystems can be unmounted either with: 
    
      umount mountpoint
    

or 
    
      fusermount -u mountpoint
    

The later does not need root privileges if the filesystem was mounted by the user doing the unmounting. 

#### What's the difference between FUSE and LUFS?

The main difference between them is that in LUFS the filesystem is a shared object (.so) which is loaded by lufsmount, and in FUSE the filesystem is a separate executable, which uses the fuse library. The actual API is very similar, and there's a translator, that can load LUFS modules and run them using the FUSE kernel module (see the lufis package on the FUSE page). 

Another difference is that LUFS does some caching of directories and file attributes. FUSE does not do this, so it provides a 'thinner' interface. 

By now LUFS development seems to have completely ceased. 

#### Why is it called FUSE? There's a ZX Spectrum emulator called Fuse too.

At the time of christening it, the author of FUSE (the filesystem) hadn't heard of [Fuse (the Speccy emulator)](http://fuse-emulator.sourceforge.net/). Which is ironic, since he knew Philip Kendall, the author of that other Fuse from earlier times. Btw. the author of FUSE (the filesystem) also created a Speccy emulator called [Spectemu](http://www.inf.bme.hu/~mszeredi/spectemu/spectemu.html). 

The name wanted to be a clever acronym for _"**F**ilesystem in **USE**rspace"_, but it turned out to be an unfortunate choice. The author has since vowed never to name a project after a common term, not even anything found more than a handful of times on Google. 

#### Is it possible to mount a fuse filesystem from fstab?

Yes, from version 2.4.0 this is possible. The filesystem must adhere to some rules about command line options to be able to work this way. Here's an example of mounting an sshfs filesystem: 
    
    sshfs#user@host:/    /mnt/host    fuse    defaults    0 0
    

The mounting is performed by the _/sbin/mount.fuse_ helper script. In this example the FUSE-linked binary must be called _sshfs_ and must reside somewhere in $PATH. 

#### Why don't other users have access to the mounted filesystem?

FUSE imposes this restriction in order to protect other users' processes from wandering into a FUSE filesystem that does nasty things to them such as stalling their system calls forever. (See [this comment](http://fuse.cvs.sourceforge.net/fuse/fuse/kernel/dir.c?revision=1.118&view=markup#l_714).) 

To lift this restriction for all users or for just root, mount the filesystem with the _"-oallow_other"_ or _"-oallow_root"_ mount option, respectively. Non-root users can only use these mount options if _"user_allow_other"_ is specified in _/etc/fuse.conf_. 

[It has been argued](https://bugzilla.gnome.org/show_bug.cgi?id=534284#c4) that allowing users to mount removable media readable by others (as many popular Linux distributions do) presents the same risks and hence there is no point for this FUSE restriction, at least in such distributions. 

### Licensing issues

#### Under what license is FUSE released?

The kernel part is released under the GNU GPL. 

Libfuse is released under the GNU LGPL. 

All other parts (examples, fusermount, etc) are released under the GNU GPL. 

#### Under what conditions may I modify or distribute FUSE?

See the files COPYING and COPYING.LIB in the distribution. 

More information can be found at &lt;http://www.gnu.org/licenses/&gt;

#### Under what conditions may I distribute a filesystem which uses libfuse?

See COPYING.LIB in the distribution. 

In simple terms as long as you are linking dynamically (the default) there are no limitations on linking with libfuse. For example you may distribute the filesystem itself in binary form, without source code, under any propriatery license. 

#### Under what conditions may I distribute a filesystem that uses the raw kernel interface of FUSE?

There are no restrictions whatsoever for using the raw kernel interface. 

## API

#### Which method is called on the close() system call?

flush() and possibly release(). For details see the documentation of these methods in &lt;[fuse.h&gt;](http://fuse.cvs.sourceforge.net/fuse/fuse/include/fuse.h?view=markup)

  


#### Wouldn't it be simpler if there were a single close() method?

No, because the relationship between the close() system call and the release of the file (the opposite of open) is not as simple as people tend to imagine. UNIX allows open files to acquire multiple references 

  * after fork() two processes refer to the same open file 
  * dup() and dup2() make another file descriptor refer to the same file 
  * mmap() makes a memory mapping refer to an open file 

This means, that for a single open() system call, there could be more than one close() and possibly munmap() calls until the open file is finally released. 

#### Can I return an error from release()?

No, it's not possible. 

If you need to return errors on close, you must do that from flush(). 

#### How do I know which is the last flush() before release()?

You can't. All flush() calls should be treated equally. Anyway it wouldn't be worth optimizing away non-final flushes, since it's fairly rare to have multiple write-flush sequences on an open file. The general exception is when a pipe is involved. During pipe construction a pipe a flush() will occur right after the file open(). This flush() may be followed by writes to the file, if any, and then by another flush() before the release(). 

#### Why doesn't FUSE forward ioctl() calls to the filesystem?

Because it's not possible: data passed to ioctl() doesn't have a well defined length and structure like read() and write(). Consider using getxattr() and setxattr() instead. 

#### Is there a way to know the uid, gid or pid of the process performing the operation?

Yes: fuse_get_context()-&gt;uid, etc. 

#### Why does my filesystem receive getattr() requests if there is no client issuing any getattr() syscalls?

FUSE automatically calls 
    
    getattr()

whenever a new filesystem object has been created (i.e. after 
    
    open()

, 
    
    create()

, 
    
    link()

, 
    
    symlink()

and 
    
    mkdir()

requests). It does so to immediately cache the attributes (ownership, 

timestamps, etc.). This is basically an optimization that can not (yet) be turned off. 

It may also be that the 
    
    getattr()

calls are due to syscalls generated during path resolution (see 
    
    man 7 path_resolution

on linux systems). Basically your system will do a 
    
    getattr()

call for every path component, so when you 
    
    chdir()

into 
    
    /usr/share/man

, you will get 
    
    getattr()

calls for 
    
    /usr

, 
    
    /usr/share

and 
    
    /usr/share/man

. 

#### How should threads be started?

Miscellaneous threads should be started from the _init()_ method. Threads started before _fuse_main()_ will exit when the process goes into the background. 

  


#### Is it possible to store a pointer to private data in the fuse_file_info structure?

Yes, the 'fh' field is for this purpose. This field may be set in the open() and create() methods, and is available in all other methods having a _struct fuse_file_info_ parameter. Note, that changing the value of 'fh' in any other method as open(), opendir() or create() will have no affect. 

Since the type of 'fh' is _unsigned long_, you need to use casts when storing and retrieving a pointer. Under Linux (and most other architectures) an _unsigned long_ will be able to hold a pointer. 

This could have been done with a union of 'void *' and 'unsigned long' but that would not have been any more type safe as having to use explicit casts. The recommended type safe solution is to write a small inline function that retrieves the pointer from the fuse_file_info structure. 

## Problems

### Version problems

#### Why do I get Connection Refused after mounting?

Library is too old