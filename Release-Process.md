* Update contributor list in `AUTHORS`: `git log --all --pretty="format:%an <%aE>" | sort -u`
* Update version in `configure.ac` and ChangeLog
* Update `configure` script: `./makeconf.sh`
* Build tarball, `./configure && make dist`
* Extract tarball in temporary directory and test build
* Tag release
* Upload to GitHub
* Write announcement to fuse-devel
