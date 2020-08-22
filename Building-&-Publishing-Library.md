# Building & Publishing Library

This page outlines the steps for building and publishing the `spotify-client` package. See the [Python packaging documentation](https://packaging.python.org/tutorials/packaging-projects/) for reference. 

## 1. Bump the version number

Increment the version number defined in the setup.py module here: https://github.com/Moody-Tunes/spotify-client/blob/master/setup.py#L9. We follow semantic versioning with MAJOR.MINOR.PATCH numbers indicating the significance of the release. Patch is for small tweaks, minor is for added/deprecated functionality, and major is for breaking changes. Once the version in setup.py has been incremented, push the change to the master branch.

## 2. Tag the release

Create a new tag in the Github repository for the release version number. The name of the tag should be `vX.X.X` corresponding to the version number of the package and should be targeted from the master branch. Once the tag has been created, the Github Action to publish the package to PyPi should be automatically kicked off. This action automates the process of building and uploading the package to the PyPi repository.