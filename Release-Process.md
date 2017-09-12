* Check that all issues targeted for release have been fixed (look at Milestones)
* Update contributor list in `AUTHORS`: `git log --all --pretty="format:%an <%aE>" | sort -u`
* Update version in `ChangeLog.rst` and `meson.build`
* Tag release, `git commit --all -m "Released x.y.z" && git tag -s fuse-x.y.z -m "Tagged release"`
* Build tarball, `./make_release_tarball.sh`
* Test build:
  * `md build && (cd build && meson .. && ninja)`
  * `sudo sudo chown root:root build/util/fusermount3`
  * `sudo chmod 4755 build/util/fusermount3`
  * `(cd build; python3 -m pytest test/)`
* Upload API docs:
  * `rm -r ../libfuse.github.io/doxygen && cp -a doc/html ../libfuse.github.io/doxygen`
  * `(cd ../libfuse.github.io; git add doxygen/; git commit --all -m "Re-generated doxygen documentation"; git push)`
* Push to GitHub (don't forget tags!) and create release
* Write announcement to fuse-devel. Mention contributors (find with eg. `git log --pretty="format:%an <%aE>" fuse-3.0.1..fuse-3.0.2 | sort -u`)
