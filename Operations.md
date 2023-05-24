# Manage versions
## Update plugin version

The version of a plugin should be changed in 
* `iris_httpsend_module/__init__.py`
* the changelog

Then commit and push:
```
VERSION=$(python setup.py --version) && echo $VERSION
git commit -m "Bump $VERSION"
git push
```

## Publish a new version

Check the CHANGELOG.md content.

Then, tag with the version number and push:
```
VERSION=$(python setup.py --version) && echo $VERSION
git tag -s $VERSION -m "Release $VERSION"
git push origin --tags
```
If everything goes well, the release will be automatically built and released in github.

# Manage dependencies
## Update DFIR-IRIS version
* change the version in .github/workflows/ci.yml
* update the CHANGELOG
* review and remove or update patches if any
* apply the remaining patches and build the application
* launch the application and log in
* execute tests locally and update them if necessary