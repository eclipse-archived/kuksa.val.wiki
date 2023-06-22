See also content of previous releases

# Checking links

The commands below can be used to verify that links in markdown files works as expected

`npm install -g markdown-link-check`

`find . -name \*.md -print0 | xargs -0 -n1 markdown-link-check`

Or stricter:

`markdown-link-check -q -a 403,200 *.md`


# Creating Pre-releases for kuksa-client

For testing purposes [kuksa.val.feeders](https://github.com/eclipse/kuksa.val.feeders) may need pre-releases of the [kuksa-client](https://github.com/eclipse/kuksa.val/tree/master/kuksa-client) Python package. This can be done as follows.

[Pep 0440](https://peps.python.org/pep-0440/) describes Python versioning scheme. An alpha-release can be uploaded as a pre-release to pypi.

To create a pre-release a clean tagged repository is needed. Note that the whole repository needs to be clean even if you are to only create a kuksa-client pre-release.

```console
cd ~/kuksa.val
git clean -fdx
git tag -a 0.4.0a1
```
You can check that you get the wanted version like below. If you get something saying `post` or `dirty` your repository is likely not clean or you have not tagged the latest commit. The warning comes from [pyproject.toml](https://github.com/eclipse/kuksa.val/blob/master/kuksa-client/pyproject.toml) but does not have any effect.

```console
user@debian:~/kuksa.val/kuksa-client$ python -m setuptools_git_versioning
[2023-04-13 10:51:37,352]  WARNING: tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
[2023-04-13 10:51:37,481]  WARNING: tag_filter is not a valid function reference: Wrong reference name: [0-9]+.[0-9]+.[0-9]+
0.4.0a1
```
Then you can build the distribution like this. Make sure that the end-result will have names similar to this.

```console
user@debian:~/kuksa.val/kuksa-client$ python -m build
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
```
The result can be uploaded to pypi or to the pypi test repository, if you have the rights to do so. Uploading to testpypi may have limited values for released packages.

```console
python -m twine upload --repository testpypi dist/*
python -m twine upload --repository pypi dist/*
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

If successful it will be shown as a pre-release at pypi

![image](https://user-images.githubusercontent.com/30996601/231711020-2f0f1263-68f9-4f58-8231-18b2abe64483.png)


By default pip does not install pre-releases, so you need to specify that with `--pre`. Just requesting kuksa-client to be installed will result in the latest stable release will be used:

```console
user@debian:~/kuksa.val/kuksa-client$ pip install kuksa-client
Defaulting to user installation because normal site-packages is not writeable
Collecting kuksa-client
...
Successfully installed kuksa-client-0.3.1
```

```console
user@debian:~/kuksa.val/kuksa-client$ pip install --pre kuksa-client
Defaulting to user installation because normal site-packages is not writeable
Collecting kuksa-client
...
Successfully installed kuksa-client-0.4.0a1
```
pip supports specifying multiple repositories, but if a package name exists in both only the official pypi repository will be checked.

```console
# This will only check for kuksa-client in https://pypi.org/simple/
pip3 install --pre --index-url https://test.pypi.org/simple/  --extra-index-url https://pypi.org/simple/ kuksa-client==0.4.0a1

# This will use kuksa-client from test.pypi
pip3 install --pre --index-url https://test.pypi.org/simple/  kuksa-client==0.4.0a1
```

# Using pre-releases in kuksa.val.feeder

To be able to use a pre-release two things must be modifed. The first version dependency like in [requirements.in](https://github.com/eclipse/kuksa.val.feeders/blob/main/dbc2val/requirements.in). There the dependency must be changed so it includes or possibly even require a newer version. For the `0.4.0a1` example the version requirement `kuksa-client ~= 0.3.0` must be changed, for example to `kuksa-client > 0.3`. That will accept any 0.4.* release, including pre-releases. Specifying `kuksa-client ~= 0.4.0` does not work.

The [requirements.txt](https://github.com/eclipse/kuksa.val.feeders/blob/main/dbc2val/requirements.txt) file must be regenerated considering pre-releases.

```console
pip-compile --upgrade --pre requirements.in
```

Finally any file using `pip install` must be updated to also include pre-releases, like [Dockerfile](https://github.com/eclipse/kuksa.val.feeders/blob/main/dbc2val/Dockerfile)

```
RUN /opt/venv/bin/python3 -m pip install --upgrade pip \
    && pip3 install --pre --no-cache-dir -r requirements.txt
```

# How to create kuksa.val.feeder releases.

A suggested approach when it is time to release a kuksa.val.feeder component is to:

* Make sure that a stable new `kuksa-client`exists in [pypi](https://pypi.org/project/kuksa-client/#history).
* Adapt all `requirements.in`, `requirements.txt` so they use the official version, for example `kuksa-client ~= 0.4.0` to assure that only `0.4` version can be used. Alternativetely we can keep `> 0.3` if we like to allow also even newer kuksa-clients, like `0.5`, but then we should anyway regenerate `requirements.txt` to include an official version.
* Remove all `--pre` statements from e.g. Dockerfile to make sure that we by mistake get pre-releases. 