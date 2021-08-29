Making a new release
--------------------

#### Prepare

For any major dependencies that have clear version-support/end-of-life policies, ensure that we specify a version that will not reach end-of-life within 6 months of our date-of-release. (For now, this is only NumPy, via [NEP29's guidance](https://numpy.org/neps/nep-0029-deprecation_policy.html).)

Check that all CI checks are passing.

To prepare a new release, first run:

```bash
$ export RELEASE=1.2.3  # The version you'll be releasing
$ bash release/prepare.sh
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

Next important step - build wheels for all platforms, using the [RaRe-Technologies/gensim-wheels](https://github.com/RaRe-Technologies/gensim-wheels) repo.
Clone this repo and cd to it if you haven't already.

If your gensim-wheels is a fresh clone, you'll need to initialize the gensim submodule with the following command:

    git submodule update --init --recursive

Update the CI config to point to the new release:

    python bump.py

This takes the tag from the `RELEASE` environment variable and bumps the versions in the relevant files.
The result should look something like [this](https://github.com/RaRe-Technologies/gensim-wheels/commit/db196de8de3c8c1115d014b3d0bfa66803b47ec5).

You can then update the submodule to point to the appropriate commit:

    bash update_submodule.sh

Now, you must battle to get the CI of gensim-wheels to complete on every build.

This is a relatively fragile process: gensim-wheel builds can fail for unknown reasons, especially when run in parallel.
In case of any failures, restart them one by one.

Make sure you wait for the previous build to complete before starting a new one: they seem to crash consistently when running in parallel.

A single build takes around 30 min, and there are currently 15 builds for each commit, so expect the CI wrangling to occupy most of your day, as a background task.

Once the CI workers are done, your wheels will show up at http://gensim-wheels.s3-website-us-east-1.amazonaws.com/
.
Download all wheels + generate sdist:

```sh
tox -e download-wheels
```
<!---
Test gensim with [test PyPI](https://testpypi.python.org/pypi), check that all looks good after loading [on the Gensim page](https://testpypi.python.org/pypi?:action=display&name=gensim)
```sh
tox -e test-pypi
```
-->

Upload all wheels to [PyPI](https://pypi.python.org/pypi/gensim).

⚠️ **The following command will make this release "public". From then on, `pip install -U gensim` will install this release!**

```sh
tox -e upload-wheels
```

Check that the wheels have been uploaded properly to https://pypi.org/project/gensim/#files.
You can them delete them from S3 to save on AWS costs:

```sh
aws --profile smart_open s3 rm --recursive s3://gensim-wheels/
```

#### Build for `conda-forge`

Update [coda-forge repository](https://github.com/conda-forge/gensim-feedstock), see [commit example](https://github.com/conda-forge/gensim-feedstock/commit/fee2ff7f74dc5986a1aa8ed3d047458f6dd11d89).

More information about `conda-forge` is available in [conda-forge/gensim-feedstock/](https://github.com/conda-forge/gensim-feedstock/blob/master/README.md#updating-gensim-feedstock).

#### Update public documentation

Update the documentation at http://radimrehurek.com/gensim:

```sh
tox -e compile,docs
cd docs/src
make upload
```

#### Update Gensim version to report the next release

Us as developers, as well as people installing the "bleeding edge" from Github, shouldn't see the last released version in `gensim.__version__`. It's misleading. Instead, change the Gensim version to report the **next expected release**, e.g. `4.1.1.dev0` if the last released version above was `4.1.0`.

Use the [bump_version.py](https://github.com/RaRe-Technologies/gensim/blob/develop/release/bump_version.py) script to update the version consistently in all places, and commit the result to `develop`.

#### Let the world know!

Tweet about the successful release :+1: 