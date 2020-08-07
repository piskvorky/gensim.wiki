The code for `gensim` is hosted here, on github. Contributions in the form of [pull requests](https://help.github.com/articles/about-pull-requests/) are welcome, be it for code or documentation. You may also report an issue or bug [here](https://github.com/piskvorky/gensim/issues).

How Can I Contribute?
---------------------

Gensim is a fairly mature package that has been used successfully by many individuals and companies, both for rapid prototyping and in production.
That doesn't mean it's perfect though:

* there are parts that could be implemented more efficiently (in C, for example), or make better use of parallelism (multiple machines cores)
* new algorithms are published all the time; help gensim keep up by `discussing them <http://groups.google.com/group/gensim>`_ and `contributing code <https://github.com/piskvorky/gensim/wiki/Developer-page>`_
* your **feedback is most welcome** and appreciated (and it's not just the code!):
  `idea contributions <https://github.com/piskvorky/gensim/wiki/Ideas-&-Features-proposals>`_,
  `bug reports <https://github.com/piskvorky/gensim/issues>`_ or just consider contributing
  `user stories and general questions <http://groups.google.com/group/gensim/topics>`_.

Gensim has no ambition to become an all-encompassing framework, across all NLP (or even Machine Learning) subfields.
Its mission is to help NLP practitioners try out popular topic modelling algorithms
on large datasets easily, and to facilitate prototyping of new algorithms for researchers.

If you don't feel confident in your git and/or Python, you can get up-to-speed with [these tutorials](http://matthew-brett.github.com/pydagogue/). If your contribution is more in the idea department rather than code, use the [gensim mailing list](http://groups.google.com/group/gensim).

Documentation
-------------

Python docstrings are for an overview of the functionality, to anchor a class or method conceptually and check their parameters, **not** to describe how things work internally in detail. For all other cases, the code ought to be its own documentation. Any non-obvious tricks and coding patterns that may confuse an otherwise literate Python programmer need a source code comment.

**Gensim is in permanent need of better tutorials, usage examples, as well as clearer docstrings. Contributions are most welcome.**

When adding a new file to the repo please add corresponding `rst` file in `docs/src` and update `apiref.rst`

API documentation that appears on the web is automatically generated from docstrings, via [Sphinx](http://sphinx.pocoo.org):

    tox -e compile,docs  # generate new docs version, will be available in docs/src/_build/html
    cd docs/src
    make upload  # upload new docs to site (need ssh permissions)

Gensim tutorials and how-tos live in our Gallery; see https://radimrehurek.com/gensim/auto_examples/howtos/run_doc.html#sphx-glr-auto-examples-howtos-run-doc-py
 for how to update the Gallery.

Docstrings
-----------

All docstrings should follow [numpy-style format](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html). The docstrings are used for generating documentation so
we really care about the quality of the doc strings. See the example of numpy-style docstring on [sphinx page](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html) and [numpy docstrings detailed guide](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)

Git flow
---------

Branching model follows [[http://nvie.com/posts/a-successful-git-branching-model/]]: 

* `master` branch is stable, HEAD is always the latest release
* `develop` branch contains the latest code for the next release.
* various feature branches, to be merged into `develop` upon completion
* include the issue number in the name of the branch

For a new feature, branch off `develop`:

    $ git checkout -b myfeature develop

To merge a feature back into `develop`:

    $ git checkout develop
    $ git merge --no-ff myfeature
    $ git branch -d myfeature
    $ git push --tags origin develop

Code style
-----------

[PEP8](https://www.python.org/dev/peps/pep-0008/) in common: no trailing whitespace in the source code, whitespace on empty Python lines (lines separating blocks of code/methods etc.) and so on. No vertical indents (only hanging indents).
For automating checking your code style (except indents), please run
```sh
tox -e flake8,flake8-docs
```

Unresolved problems
-------------------

> I personally use FIXME to denote sections that must be resolved before a release (like critical bugs, stubs) & grep for FIXME before a release, to verify none are left. And use TODO for things that can be released later, incrementally, more "wish list".

If in doubt, make a new github ticket and describe it sufficiently well for another person to pick up the problem and deal with it.

Making a new release
--------------------

#### Prepare

Check that all CI in gensim repository passed correctly for last commit in `develop`

To prepare a new release, first run:

    $ export RELEASE=1.2.3  # The version you'll be releasing
    $ bash release/prepare.sh $RELEASE

The above command will do the following for you:

- Check out a release branch
- Bump versions
- Rebuild Cython extensions
- Update the change log

Once the script completes, you'll have the chance to make other changes manually if anything isn't 100% correct.

For example, if updating `README.md`, then update `LONG_DESCRIPTION` in `setup.py`

Some things to check:

- [ ] Does CHANGELOG.md contain a section for the new release?
- [ ] Does CHANGELOG.md contain a complete list of merged PRs?
- [ ] Does CHANGELOG.md contain a full list of deprecated features?
- [ ] Do setup.py, docs/src/conf.py and `gensim/__init__.py` list the new release as the version?

#### Merge

Run:

    bash release/merge.sh $RELEASE

The above command will:

- merge the release branch into develop
- merge develop into master
- tag master with the appropriate release tag

#### Push

First, double check that everything is in order.
This your last chance to make a mistake without anybody noticing.

Run:

    bash release/push.sh

The above command will push your changes to github, including the new tag.

Add text description in https://github.com/piskvorky/gensim/tags (typically, copy-paste head of changelog).

#### Build wheels for all platforms

Next important step - build wheels for all platforms, for this, you should use [RaRe-Technologies/gensim-wheels](https://github.com/RaRe-Technologies/gensim-wheels) repo.

Update https://github.com/RaRe-Technologies/gensim-wheels (`BUILD_COMMIT` in [Travis](https://github.com/RaRe-Technologies/gensim-wheels/blob/master/.travis.yml#L4)/[AppVeyor](https://github.com/RaRe-Technologies/gensim-wheels/blob/master/appveyor.yml#L3) config + update gensim subrepository (if needed) [commit example](https://github.com/RaRe-Technologies/gensim-wheels/commit/db196de8de3c8c1115d014b3d0bfa66803b47ec5))

If your gensim-wheels is a fresh clone, you'll need to initialize the gensim submodule with the following command:

    git submodule update --init --recursive

You can then update the submodule to point to the appropriate commit:

    cd gensim; git fetch origin; git checkout "$RELEASE"; git pull
    cd ..
    git commit -m "update gensim submodule to point to tag $RELEASE"

Now, you must battle to get the CI of gensim-wheels to complete on every build.

This is a relatively fragile process: builds can fail for unknown reasons, especially when run in parallel.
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
Test gensim with [test PyPI](https://testpypi.python.org/pypi), check that all looks good after loading [on gensim page](https://testpypi.python.org/pypi?:action=display&name=gensim)
```sh
tox -e test-pypi
```
-->

Upload all wheels to [PyPI](https://pypi.python.org/pypi/gensim):
    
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

More information about `conda-forge` available in [conda-forge/gensim-feedstock/](https://github.com/conda-forge/gensim-feedstock/blob/master/README.md#updating-gensim-feedstock).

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

Legal
------

By submitting your contribution to be included in the `gensim` project, you **agree to assign joint ownership** of your changes (your code patch, documentation fix, whatever) to me, Radim Řehůřek.

This means I will have the full rights to incorporate, distribute and/or further modify your changes, without any fees or restrictions from you.

This is needed in open-source projects because you are automatically the copyright owner of your contribution by law, and I couldn't do anything with it without your permission.

An example file header:
```python
# Copyright (C) 2016 Radim Rehurek <radim@rare-technologies.com>
# Copyright (C) 2016 Your Name <me@gmail.com>
```