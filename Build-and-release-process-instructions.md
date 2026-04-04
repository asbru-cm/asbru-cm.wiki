# Automated builds

All commits on any published branch on the [Ásbrú CM repository](https://github.com/asbru-cm/asbru-cm) will create a new build job on Github Actions

Tagged commits will be deployed to our [main repository](https://packagecloud.io/asbru-cm/asbru-cm).

Commits on the master branch will be deployed to our [snapshot repository](https://packagecloud.io/asbru-cm/snapshots).  Snapshot version is built on the current Ásbrú CM version plus the build timestamp (example: 5.0.1~1514541696).

All builds are post-fixed with a build number (-1, -2, ...).

# Release instructions

- Close all issue tickets which have been taken care of in this release cycle.
- Update change logs & news in the following files:
  - [dist/deb/debian/changelog](https://github.com/asbru-cm/asbru-cm/blob/master/dist/deb/debian/changelog)
  - [dist/rpm/asbru.spec](https://github.com/asbru-cm/asbru-cm/blob/master/dist/rpm/asbru.spec)
  - [NEWS.md](https://github.com/asbru-cm/asbru-cm/blob/master/NEWS.md)
- (If not yet done) Update $APPVERSION in the following file:
  - [lib/PACUtils.pm](https://github.com/asbru-cm/asbru-cm/blob/master/lib/PACUtils.pm)
- Check copyright years in all files but especially in the following file (for the "about" message):
  - [lib/PACMain.pm](https://github.com/asbru-cm/asbru-cm/blob/master/lib/PACMain.pm)
- Tag the commit to be used for the release and push it to main repository
- Create new release notes for the new release on https://github.com/asbru-cm/asbru-cm/releases
- Update $APPVERSION (to the next release) in the following file:
  - [lib/PACUtils.pm](https://github.com/asbru-cm/asbru-cm/blob/master/lib/PACUtils.pm)

# Generate CHANGELOG.md

The Changelog is generated automatically upon each push to master.

## Old Instructions

After releasing a new version don't forget to generate a new CHANGELOG.md

- Get the github_changelog_generator from here: https://github.com/github-changelog-generator/github-changelog-generator
- Get a personal access token for GitHub: https://github.com/settings/tokens
- Run the generator: github_changelog_generator --token <yourtoken> --release-branch master

Don't forget to push the new CHANGELOG.md
