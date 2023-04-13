# Creating Pre-releases for kuksa-client

For testing purposes [kuksa.val.feeders](https://github.com/eclipse/kuksa.val.feeders) may need pre-releases of the [kuksa-client](https://github.com/eclipse/kuksa.val/tree/master/kuksa-client) Python package. This can be done as follows.

[Pep 0440](https://peps.python.org/pep-0440/) describes Python versioning scheme. An alpha-release can be uploaded as a pre-release to pypi.

To create a pre-release a clean tagged repository is needed. Note that the whole repository needs to be clean even if you are to only create a kuksa-client pre-release.

```console
git clean -fdx
git tag -a 0.4.0a1
```
You can check that you get the wanted version like below. If you get something saying `post` or `dirty` your repository is likely not clean or you have not tagged the latest commit. The warning comes from [pyproject.toml](https://github.com/eclipse/kuksa.val/blob/master/kuksa-client/pyproject.toml) but does not have any effect.

```console
user@debian:~/kuksa.val/kuksa-client$ python3 -m setuptools_git_versioning
[2023-04-13 10:51:37,352]  WARNING: tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
[2023-04-13 10:51:37,481]  WARNING: tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
0.4.0a1
```
Then you can build the distribution like this. Make sure that the end-result will have names similar to this.

```console
user@debian3:~/kuksa.val/kuksa-client$ python3 -m build
tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
* Creating virtualenv isolated environment...
* Installing packages in isolated environment... (grpcio-tools>=1.46.0, setuptools-git-versioning, setuptools>=42, wheel)
* Getting build dependencies for sdist...
tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
Matched 0.4.0a1
Matched 0.3.1
Matched 0.3.0

< lot of lines removed >

removing build/bdist.linux-x86_64/wheel
Successfully built kuksa_client-0.4.0a1.tar.gz and kuksa_client-0.4.0a1-py3-none-any.whl
erik@debian3:~/kuksa.val/kuksa-client$ 
```
The result can be uploaded to pypi or to the pypi test repository, if you have the rights to do so. Uploading to testpypi may have limited values for released packages.

```console
python3 -m twine upload --repository testpypi dist/*
python3 -m twine upload --repository pypi dist/*
```

To be able to upload you need a config file, similar to this one:
```console
user@debian:~/kuksa.val/kuksa-client$ more ~/.pypirc
[distutils]
  index-servers =
    pypi
    testpypi

[testpypi]
  username = __token__
  password = pypi-<token content>
  
  
[pypi]
  username = __token__
  password = pypi-<token content>
```


pip3 install --pre --index-url https://test.pypi.org/simple/  --extra-index-url https://pypi.org/simple/ kuksa-client==0.4.0a1