## Release Checklist
* [ ] branch `develop` into `pre-release`
* [ ] on `pre-release` cherry-pick/merge only bug fixes or translations
  * [ ] change [pre-release/src/version.h](https://github.com/OpenRCT2/OpenRCT2/blob/pre-release/src/version.h)
  * [ ] change [pre-release/distribution/readme.txt](https://github.com/OpenRCT2/OpenRCT2/blob/pre-release/distribution/readme.txt#L2)
  * [ ] change [pre-release/distribution/changelog.txt](https://github.com/OpenRCT2/OpenRCT2/blob/pre-release/distribution/changelog.txt#L1)
  * [ ] update [pre-release/distribution/known_issues.txt](https://github.com/OpenRCT2/OpenRCT2/blob/pre-release/distribution/known_issues.txt)
  * [ ] change [pre-release/debian/changelog](https://github.com/OpenRCT2/OpenRCT2/blob/pre-release/debian/changelog#L1) (including branch name)
* [ ] tag `pre-release` with `v{version}-rc1`
* [ ] release first release candidate
* [ ] commit major bugs fixes to `pre-release`
* [ ] tag `pre-release` with `v{version}-rc2`
* [ ] release second release candidate
* [ ] merge `pre-release` to `master`
  * [ ] update the table in [master/readme.md](https://github.com/OpenRCT2/OpenRCT2/blob/master/readme.md) with link to new GitHub Actions (as part of merge)
* [ ] tag `master` with `v{version}`
* [ ] merge `master` back to `develop`. Note: Ensure we don't overwrite the changes made in the following files.
* on `develop`:
  * [ ] change [develop/src/version.h](https://github.com/OpenRCT2/OpenRCT2/blob/develop/src/version.h)
  * [ ] change [develop/debian/changelog](https://github.com/OpenRCT2/OpenRCT2/blob/develop/debian/changelog#L1) (including branch name)
  * [ ] change [develop/distribution/readme.txt](https://github.com/OpenRCT2/OpenRCT2/blob/develop/distribution/readme.txt#2L)
  * [ ] change [develop/distribution/changelog.txt](https://github.com/OpenRCT2/OpenRCT2/blob/develop/distribution/changelog.txt#L1)
  * [ ] change [develop/distribution/macos/Info.plist](https://github.com/OpenRCT2/OpenRCT2/blob/develop/distribution/macos/Info.plist#L16)
  * [ ] change [develop/src/openrct2-android/app/build.gradle](https://github.com/OpenRCT2/OpenRCT2/blob/develop/src/openrct2-android/app/build.gradle#L13)
  * [ ] change [develop/.github/workflows/ci.yml](.github/workflows/ci.yml)
  * [ ] change [develop/CMakeLists.txt](https://github.com/OpenRCT2/OpenRCT2/blob/develop/CMakeLists.txt#L249)
* post release:
  * [ ] update stickied thread on reddit https://www.reddit.com/r/openrct2/
  * [ ] podcast
  * [ ] announce on /r/rct
  * [ ] post files to https://github.com/OpenRCT2/OpenRCT2/releases
  * [ ] update https://github.com/OpenRCT2/openrct2.github.io
  * [ ] update https://github.com/OpenRCT2/openrct2-docker and push new docker image.
