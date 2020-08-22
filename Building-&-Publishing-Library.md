# Building & Publishing Library

This page outlines the steps for building and publishing the `spotify-client` package. See the [Python packaging documentation](https://packaging.python.org/tutorials/packaging-projects/) for reference. 

TODO: Automate this using Github Actions

## 1. Bump the version number

Increment the version number defined in the setup.py module here: https://github.com/Moody-Tunes/spotify-client/blob/master/setup.py#L9. We follow semantic versioning with MAJOR.MINOR.PATCH numbers indicating the significance of the release. Patch is for small tweaks, minor is for added/deprecated functionality, and major is for breaking changes.

## 2. Build the package and publish package

Run `make build` from the project root. This will build the Python archives that will be uploaded to PyPi.

## 3. Upload the package to PyPi

Run `make upload` to upload the package archives to PyPi. Make sure you have [twine](https://pypi.org/project/twine/) installed before running this command. You will be prompted for a username and password for PyPi. Once done, the newest version of the package should be available from PyPi and can be installed with `pip install spotify-client`.

## 4. Tag the release

Create a new tag in the Github repository for release version. The name of the tag should be `vX.X.X` corresponding to the version number of the package.