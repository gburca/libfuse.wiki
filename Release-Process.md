* Check that all issues targeted for release have been fixed (look at Milestones)
* Update contributor list in `AUTHORS`: `git log --all --pretty="format:%an <%aE>" | sort -u`
* Update version in `configure.ac`, ChangeLog and `lib/Makefile.am`
* Update `configure` script: `./makeconf.sh`
* Generate API documentation, `(cd doc; doxygen Doxyfile)`
* Upload API docs:
  * `rm -r ../libfuse.github.io/doxygen && cp -a doc/html ../libfuse.github.io/doxygen`
  * `pushd ../libfuse.github.io`
  * `git add doxygen/`
  * `git commit --all -m "Re-generated doxygen documentation"`
  * `git push`
  * `popd`
* Build tarball, `./configure && make dist`
* Extract tarball in temporary directory and test build:
  * `make clean && make -j4 test`
  * `make clean && make -j4 CC=clang CFLAGS="-fsanitize=address -g -O1" test`
  * `make clean && make -j4 CC=clang CFLAGS="-fsanitize=thread,undefined -g -O1" test`
* Tag release, `git commit --all -m "Released x.y.z" && git tag -s fuse-x.y.z -m "Tagged release"` (**Note new tag format**, chosen to match tarball name, cf. issue #21)
* Sign tarball, `gpg -sb --armor fuse-x.y.z.tar.gz`
* Push to GitHub (don't forget tags!) and create release
* Write announcement to fuse-devel
