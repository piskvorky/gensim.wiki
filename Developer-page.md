The code for `gensim` is hosted here, on github. Contributions in the form of [pull requests](https://help.github.com/articles/about-pull-requests/) are welcome, be it for code or documentation. You may also report an issue or bug [here](https://github.com/piskvorky/gensim/issues).

If you don't feel confident in your git and/or Python, you can get up-to-speed with [these tutorials](http://matthew-brett.github.com/pydagogue/). If your contribution is more in the idea department rather than code, use the [gensim mailing list](http://groups.google.com/group/gensim).

Documentation
-------------

Python docstrings are for an overview of the functionality, to anchor a class or method conceptually and check their parameters, **not** to describe how things work internally in detail. For all other cases, the code ought to be its own documentation. Any non-obvious tricks and coding patterns that may confuse an otherwise literate Python programmer need a source code comment.

**Gensim is in permanent need of better tutorials, usage examples, as well as clearer docstrings. Contributions are most welcome.**

When adding a new file to the repo please add corresponding `rst` file in `docs/src`.

API documentation that appears on the web is automatically generated from docstrings, via [Sphinx](http://sphinx.pocoo.org):

    virtualenv -p python3 gensim_env # Create virtual environment.
    source gensim_env/bin/activate
    pip3 install sphinx sphinxcontrib-napoleon
    python3 setup.py install # so that autodoc can access newly added files
    cd docs/src
    make clean html 
    make upload # upload to web: need write access to radimrehurek.com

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

Docstrings
-----------

All docstrings should follow google style format. The docstrings are used for generating documentation so
we really care about the quality of the doc strings. See the example of google style docstring below:
```
"""One line header explaining what the functions does.

Longer description of the function on more lines.

Args:
    path (str): The path of the file to wrap
    field_storage (FileStorage): The :class:`FileStorage` instance to wrap
    temporary (bool): Whether or not to delete the file when the File
       instance is destructed

Returns:
    BufferedFileStorage: A buffered writable file descriptor

Raises:
    IOError: If `path` is invalid.
"""
```
For a more detailed explanation of google docstrings see the official [google code style guide](https://google.github.io/styleguide/pyguide.html?showone=Comments#Comments). For more examples of google
docstrings see [this document](https://sphinxcontribnapoleon.readthedocs.io/en/latest/example_google.html#example-google).

Code style
-----------

No trailing whitespace in source code. Whitespace on empty Python lines (lines separating blocks of code/methods etc.) is fine and even desirable, but not supported in git natively and therefore more difficult to work around.

To make sure you didn't introduce any trailing whitespace in your commit, enable the pre-commit hook (=move file `.git/hooks/pre-commit.sample` to `.git/hooks/pre-commit`). In this file, there should be a line:

    exec git diff-index --check --cached $against --

Change it to:

    exec git diff-index --check --cached $against gensim

Now every commit inside the `gensim` directory will be first checked by this hook. If there is trailing whitespace, the hook will refuse the commit and give you the offending line(s), which you must fix first. Fix either manually or en-masse with:

```sh
    $ # for MacOS and other BSD's
    $ find gensim -name '*.py' | xargs sed -i '' 's/[[:space:]]*$//'
    $ # for GNU sed (i.e. GNU/Linux distros)
    $ find gensim -name '*.py' | xargs sed -i 's/\s*$//'
```

I you are not sure if something is a good coding practice we encourage you to consult it with [google code style](https://google.github.io/styleguide/pyguide.html). 

Making a new release
----------------------

Check OSX and Win builds that track develop are passing:
 [MacPython PR](https://github.com/MacPython/gensim-wheels/pull/1) anad [Appveyor](https://ci.appveyor.com/project/tmylk/gensim-ahs80)

To start a new release, first branch off `develop`:

    $ export RELEASE=0.7.8
    $ git checkout -b release-${RELEASE} develop

**Bump up version in `setup.py` and in `docs/src/conf.py` and [init.py](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/__init__.py#L9)**.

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

and then merge the branch into `master` and `develop`, tagging `master`:

    git checkout master
    git merge --no-ff release-${RELEASE}
    git tag -a ${RELEASE} -m "${RELEASE}"
    git push --tags origin master
    git checkout develop
    git merge --no-ff release-${RELEASE}
    git branch -d release-${RELEASE}
    git push origin develop


Add text description in https://github.com/piskvorky/gensim/tags

Update MacPython repo to build and upload to Rackspace OSX wheel:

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
    Wait for build and upload to finish in https://travis-ci.org/MacPython/gensim-wheels

Check [Appveyor build](https://ci.appveyor.com/project/piskvorky/gensim/) has finished and uploaded new wheel to [storag](http://17a25141cb7f75c18ee4-676a79255544e7711e0dd8bccdcdd1cb.r23.cf2.rackcdn.com)

Create clean folder for upload and run tests:

    git clone https://github.com/piskvorky/gensim.git --branch master /tmp/gensim
    cd /tmp/gensim
    DTM_PATH=~/dtm/dtm_binary MALLET_HOME=~/Downloads/mallet-2.0.7 python ./setup.py test # run tests
Download Windows and OSX wheels(Note: Designed for upload in twine):

    rm -rf dist && python setup.py sdist fetch_artifacts

Upload to [PyPI](https://pypi.python.org/pypi/gensim):
    
    twine upload dist/*

If you don't have twine, then use this instead: python ./setup.py register sdist upload
(Please don't create a local UNIX wheel as PyPi doesn't accept UNIX wheels.)
(Please don't create a universal wheel as pip prefers it over C-extensions.)

Ping [Anaconda](https://github.com/ContinuumIO/anaconda-recipes/issues/73) to update Gensim to latest. 

And update documentation at http://radimrehurek.com/gensim. Make sure to use *Sphinx 1.4.6*:

    $ cd docs/src && make clean html upload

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