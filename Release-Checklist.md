1. Update version number in `protoc-gen-doc.pro` and `pkg/*`.
2. Add change entries to `pkg/debian.changelog` and `pkg/protoc-gen-doc.spec`.
3. `git commit`
4. `git tag -a vX.Y`
5. `git push origin master vX.Y`
6. Upload `pkg/_service` to [Open Build Service](https://build.opensuse.org/package/show/home:estan:protoc-gen-doc/protoc-gen-doc).
7. Build CentOS 7 x64 `.rpm` in Docker container and update repo:
    1. `git checkout gh-pages`
    2. `make VERSION=X.Y`
    3. `git commit`
    4. `git push origin gh-pages`
8. Update description of [GitHub Release](https://github.com/estan/protoc-gen-doc/releases) and publish.

And for a gold star:

1. Test all package repositories in Docker
2. Test `.zip` in Windows XP VirtualBox guest