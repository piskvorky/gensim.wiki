The code for `gensim` is hosted here, on github. Contributions in the form of [pull requests](https://help.github.com/articles/about-pull-requests/) are welcome, be it for code or documentation. You may also report an issue or bug [here](https://github.com/piskvorky/gensim/issues).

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

Making a new release
----------------------
#### Make an release on github

Check that all CI in gensim repository passed correctly for last commit in `develop`

To start a new release, first, branch off `develop`:
```sh
export RELEASE=X.Y.Z
git checkout -b release-${RELEASE} develop
```

Bump up version in `setup.py`, `docs/src/conf.py` and `gensim/__init__.py`, [commit example](https://github.com/RaRe-Technologies/gensim/commit/9600638587c03785fd18559d03b85e7d45ab341f).

```sh
git add docs/src/conf.py gensim/__init__.py  setup.py
git commit -m "bump version to ${RELEASE}"
```

If updating `README.md`, then update `LONG_DESCRIPTION` in `setup.py`

Also, **don't forget to update `CHANGELOG.md`**, you can use script for semi-automatic changelog generation
```python
import requests

"""
Extract commit information from DEFAULT repository branch (`develop` in current case)
and generate lines from changelog (as well-formatted markdown)
"""

commits = []
num_pages = 3
page_size = 30

for page in range(1, num_pages + 1):
    r = requests.get(
        "https://api.github.com/repos/RaRe-Technologies/gensim/commits?since=2018-07-10&page={}".format(page))
    commits.extend(r.json())
    
for _ in commits:
    message = _["commit"]["message"].split("\n")[0].strip()
    try:
        pr = int(message[-7:].replace("(", "").replace(")", "").replace("#", ""))
    except:
        pr = None
    message = message[:-7].strip()
    
    
    author = "__[@{nick}]({url})__".format(nick=_["author"]["login"], url=_["author"]["html_url"])
    print(
        "* {msg} ({author}, [#{pr}](https://github.com/RaRe-Technologies/gensim/pull/{pr}))"
        .format(msg=message, author=author, pr=pr))
```
```sh
git add CHANGELOG.md
git commit -m "bump CHANGELOG to ${RELEASE}"
```

To finalize the release, re-generate Cython files (if changed): 

```sh
cython -2 gensim/corpora/_mmreader.pyx
cython -2 gensim/_matutils.pyx
cython -2 gensim/models/nmf_pgd.pyx
cython -2 gensim/models/fasttext_inner.pyx
cython -2 gensim/models/doc2vec_inner.pyx
cython -2 gensim/models/word2vec_inner.pyx
cython -2 gensim/models/_utils_any2vec.pyx
cython -2 --cplus gensim/models/word2vec_corpusfile.pyx
cython -2 --cplus gensim/models/doc2vec_corpusfile.pyx
cython -2 --cplus gensim/models/fasttext_corpusfile.pyx

git add gensim/corpora/_mmreader.c gensim/_matutils.c gensim/models/nmf_pgd.c gensim/models/fasttext_inner.c gensim/models/doc2vec_inner.c gensim/models/word2vec_inner.c gensim/models/_utils_any2vec.c gensim/models/word2vec_corpusfile.cpp gensim/models/doc2vec_corpusfile.cpp gensim/models/fasttext_corpusfile.cpp
git commit -m "regenerated C/CPP files with Cython"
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
Add text description in https://github.com/piskvorky/gensim/tags (typically, copy-paste head of changelog).

#### Build wheels for all platforms

Next important step - build wheels for all platforms, for this, you should use [MacPython/gensim-wheels](https://github.com/MacPython/gensim-wheels) repo.

Update https://github.com/MacPython/gensim-wheels (`BUILD_COMMIT` in [Travis](https://github.com/MacPython/gensim-wheels/blob/master/.travis.yml#L4)/[AppVeyor](https://github.com/MacPython/gensim-wheels/blob/master/appveyor.yml#L3) config + update gensim subrepository (if needed) [commit example](https://github.com/MacPython/gensim-wheels/commit/db196de8de3c8c1115d014b3d0bfa66803b47ec5))

After CI in gensim-wheels repo will finish, download all wheels + generate sdist:
```sh
tox -e download-wheels
```
<!---
Test gensim with [test PyPI](https://testpypi.python.org/pypi), check that all looks good after loading [on gensim page](https://testpypi.python.org/pypi?:action=display&name=gensim)
```sh
tox -e test-pypi
```
-->

Load all wheels to "wild" [PyPI](https://pypi.python.org/pypi/gensim):
    
```sh
tox -e upload-wheels
```

#### Build for `conda-forge`


Update [coda-forge repository](https://github.com/conda-forge/gensim-feedstock), see [commit example](https://github.com/conda-forge/gensim-feedstock/commit/fee2ff7f74dc5986a1aa8ed3d047458f6dd11d89).

More information about `conda-forge` available in [conda-forge/gensim-feedstock/](https://github.com/conda-forge/gensim-feedstock/blob/master/README.md#updating-gensim-feedstock).

#### Update an actual documentation

Last step - update documentation at http://radimrehurek.com/gensim:
```sh
tox -e compile,docs
cd docs/src
make upload
```

Tweet about the successfull release :+1: 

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