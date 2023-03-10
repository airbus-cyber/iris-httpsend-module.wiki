# Publish a new version

Check the CHANGELOG.md content.

Then, tag with the version number and push:
```
VERSION=$(python setup.py --version) && echo $VERSION
git tag -s $VERSION -m "Release $VERSION"
git push origin --tags
```
If everything goes well, the release will be automatically built and released in github.
