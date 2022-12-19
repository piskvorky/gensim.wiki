Making a new release
--------------------

#### Prepare

For any major dependencies that have clear version-support/end-of-life policies, ensure that we specify a version that will not reach end-of-life within 6 months of our date-of-release. (For now, this is only NumPy, via [NEP29's guidance](https://numpy.org/neps/nep-0029-deprecation_policy.html).)

Check that all CI checks are passing.

To prepare a new release, first checkout a fresh copy of Gensim:

```bash
cd /tmp
git clone git@github.com:RaRe-Technologies/gensim.git && cd /tmp/gensim
git remote add upstream git@github.com:RaRe-Technologies/gensim.git  # expected by prepare.sh
pip install -e .
pip install requests  # expected by update_changelog.py
```

And then run:

```bash
$ export RELEASE=1.2.3  # The version you'll be releasing
$ bash release/prepare.sh $RELEASE
```

The above command will do the following for you:

- Check out a release branch
- Bump versions
- Update the [change log](https://github.com/RaRe-Technologies/gensim/blob/develop/CHANGELOG.md)

Once the script completes, you'll have the chance to make other changes manually if anything isn't 100% correct.

For example, if updating `README.md`, then update `LONG_DESCRIPTION` in `setup.py`

Some things to check:

- [ ] Does CHANGELOG.md contain a section for the new release?
- [ ] Does CHANGELOG.md contain a complete list of merged PRs?
- [ ] Does CHANGELOG.md contain a full list of deprecated features?
- [ ] Do setup.py, docs/src/conf.py and `gensim/__init__.py` list the new release as the version?

#### Merge

Run:


```bash
bash release/merge.sh
```

The above command will:

- merge the release branch into develop
- merge develop into master
- tag master with the appropriate release tag

#### Push

First, double check that everything is in order.
This your last chance to make a mistake without anybody noticing.

Run:

```bash
bash release/push.sh
```

The above command will push your changes to github, including the new tag.

Add text description in https://github.com/piskvorky/gensim/tags (typically, copy-paste head of changelog).

#### Build wheels for all platforms

Our CI will build wheels for the release.
We use Github Actions ([example](https://github.com/RaRe-Technologies/gensim/actions/runs/2218905000)) for the majority of the builds, and Travis CI for aarch64 ([example](https://app.travis-ci.com/github/RaRe-Technologies/gensim/builds/258992319)).
Once the build is successful, these wheels will end up on our [S3 bucket](http://gensim-wheels.s3-website-us-east-1.amazonaws.com/).
We'll use the wheelhouse project to download these wheels to your local dev machine and then publish them to PyPI.
Before you do that:

1. Confirm the CI workers are done at https://github.com/RaRe-Technologies/gensim/actions, and that all wheels built successfully:
    ![Screenshot (14)](https://user-images.githubusercontent.com/610412/166137429-6e5e7785-b502-4e4a-99fb-9e585d19a6e2.png)

2. Confirm the wheels made it to http://gensim-wheels.s3-website-us-east-1.amazonaws.com/ - look for the particular release in the filenames.


Then, to download all wheels + generate sdist:

```sh
pip install wheelhouse_uploader twine
python setup.py sdist fetch_artifacts
```

Upload all wheels to [PyPI](https://pypi.python.org/pypi/gensim).

⚠️ **The following command will make this release "public". From then on, `pip install -U gensim` will install this release!**

```sh
twine upload dist/gensim-"$RELEASE"*
```

Check that the wheels have been uploaded properly to https://pypi.org/project/gensim/#files.
You can then delete them from S3 to save on AWS costs:

```sh
aws --profile smart_open s3 rm --recursive s3://gensim-wheels/
```

The AWS bucket automatically deletes older releases, so the above step is not strictly necessary.

#### Build for `conda-forge`

Update [coda-forge repository](https://github.com/conda-forge/gensim-feedstock), see [commit example](https://github.com/conda-forge/gensim-feedstock/commit/fee2ff7f74dc5986a1aa8ed3d047458f6dd11d89).

More information about `conda-forge` is available in [conda-forge/gensim-feedstock/](https://github.com/conda-forge/gensim-feedstock/blob/master/README.md#updating-gensim-feedstock).

#### Update public documentation

Update the documentation at http://radimrehurek.com/gensim:

```sh
python setup.py build_ext --inplace
make -C docs/src html upload
```

#### Update Gensim version to report the next release

Us as developers, as well as people installing the "bleeding edge" from Github, shouldn't see the last released version in `gensim.__version__`. It's misleading. Instead, change the Gensim version to report the **next expected release**, e.g. `4.1.1.dev0` if the last released version above was `4.1.0`.

Use the [bump_version.py](https://github.com/RaRe-Technologies/gensim/blob/develop/release/bump_version.py) script to update the version consistently in all places, and commit the result to `develop`.

#### Let the world know!

Tweet about the successful release :+1: 