The code for `gensim` is hosted here, on github. Contributions in the form of [pull requests](https://help.github.com/articles/about-pull-requests/) are welcome, be it for code or documentation. You may also report an issue or bug [here](https://github.com/piskvorky/gensim/issues).

If you don't feel confident in your git and/or Python, you can get up-to-speed with [these tutorials](http://matthew-brett.github.com/pydagogue/). If your contribution is more in the idea department rather than code, use the [gensim mailing list](http://groups.google.com/group/gensim).

Documentation
-------------

Python docstrings are for an overview of the functionality, to anchor a class or method conceptually and check their parameters, **not** to describe how things work internally in detail. For all other cases, the code ought to be its own documentation. Any non-obvious tricks and coding patterns that may confuse an otherwise literate Python programmer need a source code comment.

**Gensim is in permanent need of better tutorials, usage examples, as well as clearer docstrings. Contributions are most welcome.**

When adding a new file to the repo please add corresponding `rst` file in `docs/src` and update `apiref.rst`

API documentation that appears on the web is automatically generated from docstrings, via [Sphinx](http://sphinx.pocoo.org):

    tox -e docs  # generate new docs version, will be available in docs/src/_build/html
    tox -e docs-upload  # generate new docs version and upload it to site (need ssh permissions)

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
tox -e flake8
```

Making a new release
----------------------

Check OSX and Win builds that track develop are passing:
 [MacPython PR](https://github.com/MacPython/gensim-wheels/pull/1) anad [Appveyor](https://ci.appveyor.com/project/tmylk/gensim-ahs80)

To start a new release, first branch off `develop`:
```sh
export RELEASE=0.7.8
git checkout -b release-${RELEASE} develop
```

**Bump up version in `setup.py`, `docs/src/conf.py` and [init.py](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/__init__.py#L9)**.

If updating README.md, then update LONG_DESCRIPTION in RST format in setup.py

To finalize the release, re-generate Cython files (if changed): 

For MacOS
```sh
# regenerate word2vec C file
cython gensim/models/word2vec_inner.pyx
sed -i '' -e's/[[:space:]]*$//' gensim/models/word2vec_inner.c
# regenerate doc2vec file
cython gensim/models/doc2vec_inner.pyx
sed -i '' -e's/[[:space:]]*$//' gensim/models/doc2vec_inner.c

git commit -a -m "regenerated C files with Cython"
```

For Linux
```sh
# regenerate word2vec C file
cython gensim/models/word2vec_inner.pyx
sed -i -e's/[[:space:]]*$//' gensim/models/word2vec_inner.c
# regenerate doc2vec file
cython gensim/models/doc2vec_inner.pyx
sed -i -e's/[[:space:]]*$//' gensim/models/doc2vec_inner.c

git commit -a -m "regenerated C files with Cython"
```

and then merge the branch into `master`, tag and merge `master` to `develop`:
```sh
git checkout master
git merge --no-ff release-${RELEASE}
git tag -a ${RELEASE} -m "${RELEASE}"
git push --tags origin master
git checkout develop
git merge --no-ff master
git push origin develop
```

Add text description in https://github.com/piskvorky/gensim/tags

Update MacPython repo to build and upload to Rackspace OSX wheel:
```sh
git clone https://github.com/MacPython/gensim-wheels.git /tmp/gensim_wheels
cd /tmp/gensim_wheels
# delete gensim
rm -rf gensim
git submodule init
git submodule update
cd gensim
git checkout master && git pull
cd ..
git add gensim
git commit -m "updating gensim to latest"
git push
# Wait for build and upload to finish in https://travis-ci.org/MacPython/gensim-wheels
```

Check [Appveyor build](https://ci.appveyor.com/project/piskvorky/gensim/) has finished and uploaded new wheel to [storag](http://17a25141cb7f75c18ee4-676a79255544e7711e0dd8bccdcdd1cb.r23.cf2.rackcdn.com)

Run all tests (you need to install all wrappers first):
```sh
FT_HOME=/home/ivan/release/fastText WR_HOME=/home/ivan/release/wordrank  VOWPAL_WABBIT_PATH=/home/ivan/release/vowpal_wabbit/vowpalwabbit/vw DTM_PATH=/home/ivan/release/dtm/dtm/main MALLET_HOME=/home/ivan/release/Mallet tox -e py27
```
    
Download Windows and OSX wheels:
```sh
tox -e download-wheels
```

Load all wheels to [PyPI](https://pypi.python.org/pypi/gensim):
    
```sh
tox -e upload-wheels
```

And update documentation at http://radimrehurek.com/gensim:
```sh
tox -e docs-upload
```

Update [coda-forge repository](https://github.com/conda-forge/gensim-feedstock) and post tweet / maillist message about the release.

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