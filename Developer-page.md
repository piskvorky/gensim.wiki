This document contains guidelines and advice for [Gensim](https://github.com/RaRe-Technologies/gensim) contributors. If you're interested in contributing some functionality, please read this first.

Is my contribution a good fit?
------------------------------

Gensim's mission is to provide NLP practitioners (SW engineers, data scientists) with **unsupervised learning** of **document representation** and **document similarity**, especially on very large datasets. 

This scope includes topic modelling, vector embeddings, fast document retrieval etc.

There are many worthwhile ideas in NLP **not** within Gensim's purview: supervised learning, unproven academic algorithms (not robust), slow algorithms (not practical).

If unsure, let us know at the [Gensim mailing list](https://groups.google.com/g/gensim) first, we can discuss your idea there.

How do I contribute?
--------------------

- **Bug fixes**: leave a comment in its Gensim issue letting us (and others) know you're working on it. If there's no bug issue on Github for it yet, open one first. Please respect the issue template you'll see there: include all the necessary info, versions, HW, etc.
- **New functionality** (new algorithm, module): Get feedback early on the [Gensim mailing list](https://groups.google.com/g/gensim), to avoid putting a lot of effort into something that the core maintainers will ultimately reject. What matters to us the most is clear motivation ("Why is this needed? Who needs it?") and a clean, maintainable implementation ("How"; we can help you with that).
- Implement your contribution using the style guide below, **including documentation and testing**.
- Open a Github PR and accept [legal](#legal).

Please be patient. Gensim is a project run by volunteers – we all have our jobs, Gensim is a hobby. We'll get to your contribution faster if it's articulate and well-motivated.

Code style
----------

Gensim automatically run CI tests, including for code style (`tox -e flake8,flake8-docs`):

1. Strict [PEP8](https://www.python.org/dev/peps/pep-0008/), except we allow line length of up to 120 characters instead of just 80, where this improves readability.

    Use 4 spaces for indents, no tabs.
   
    Use only Python language constructs from [officially supported Python versions](https://github.com/RaRe-Technologies/gensim/wiki/Gensim-And-Compatibility).

2. Hanging indent everywhere:
   ```python
   my_list = [
       1, 2, 3, 4, 5,
       "some", "other", "elements",  # mind the trailing comma!
   ]
   ```

   No vertical indent please!
   ```python
   my_list = [1, 2, 3, 4, 5,                # NO!
              "some", "other", "elements"]  # DISGUSTING!
             
   ```

3. Hanging indent also in overlong function calls and fnc definitions:
   ```python
   result = my_long_function(
       length, width, depth,
       name="hello", age=12.3,  # mind the trailing comma!
   )
 
   def my_super_function(
           person_name, another_parameter, third_parameter,
           default=None, last_param=frozenset([1, 2, 3]),  # mind the trailing comma!
       ):
       """Calculate the gizmo for all things.
 
       Parameters
       ----------
       first_parameter : int
          Integer to be factorized; must be >= 1.
       …
 
       Returns
       -------
       float
           The gizmo of all things.
 
       """
      return 0.0  
   ```

4. Use trailing commas in element enumerations (lists, dicts, function parameters, etc).
   ```python
   my_dict = {
       'a': 1,
       'b': 2,
       'c': 3,  # mind the trailing comma!
   }
   ```

   This and the previous two guidelines improve readability of code diffs, and minimize errors
   when extending the code in the future.

5. Use full sentences in docstrings and code comments, including proper punctuation:
   ```
   # This is a comment. It's properly capitalized and explains the "WHY?" for a block of
   # code, its invariants, design considerations and alternatives.
   # Feel to include links to issues/resources where relevant.
   ```

6. Docstrings follow the [NumPy doc style](https://numpydoc.readthedocs.io/en/latest/format.html#docstring-standard).
   Treat them as an overview of the functionality, to anchor a class or method conceptually,
   and document their parameters. **Not** to describe how things work internally in detail.

   Any non-obvious tricks and coding patterns that may confuse a literate Python programmer need
   a source code comment. Explicit is better than implicit.

7. Mark gotchas and unresolved problems in code comments, using:

   * `FIXME` for sections that **must be resolved** before a release.
     - Internal notes for critical bugs, unfinished stubs, temporary debugging code, logging. Anything internal that shouldn't see the light of day.
     - We `grep` for `FIXME`s before a release, to verify none are left.
   * `TODO` for things that can be finished later, incrementally. "Wish list" for a technical improvement, not blocking a release, yet not fit for a standalone Github issue.
   * `XXX`, `Note`: note to other programmers, or (often) your future self.

   If in doubt, make a new Github ticket and describe it sufficiently well for another person to pick up the problem and deal with it.

Documentation
-------------

The [public API documentation](https://radimrehurek.com/gensim/) is automatically generated from docstrings, via [Sphinx](http://sphinx.pocoo.org):

```bash
tox -e compile,docs  # generate new docs version, will be available in docs/src/_build/html
cd docs/src
make upload  # upload new docs to site (need ssh permissions)
```

Make sure your documentation renders correctly. If you added a new module, add a new corresponding `.rst` file under [docs/src](https://github.com/RaRe-Technologies/gensim/tree/develop/docs/src).

Gensim tutorials and how-tos live in our [gallery](https://radimrehurek.com/gensim/auto_examples/index.html). See [here](https://radimrehurek.com/gensim/auto_examples/howtos/run_doc.html#sphx-glr-auto-examples-howtos-run-doc-py) for how to update the gallery.

Git flow
---------

* `master` branch is stable, HEAD is always the latest release
* `develop` branch contains the latest code for the next release.
* various feature branches and PRs, to be merged into `develop` after review

For a new feature, branch off `develop`:

    $ git checkout -b myfeature develop

We never squash PRs, PRs are merged with their full history, including the merge commit (for easier reverts). Make sure your commit messages are meaningful and clean.


Make a new release (for maintainers)
------------------------------------

#### Prepare

For any major dependencies that have clear version-support/end-of-life policies, ensure that we specify a version that will not reach end-of-life within 6 months of our date-of-release. (For now, this is only NumPy, via [NEP29's guidance](https://numpy.org/neps/nep-0029-deprecation_policy.html).)

Check that all CI checks are passing.

To prepare a new release, first run:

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
bash release/merge.sh $RELEASE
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

    bash update_submodule.sh "$RELEASE"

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

Legal
------

By submitting your contribution to Gensim, you **agree to assign all rights of your changes to me**, Radim Řehůřek. For countries where such assignment is not legally possible (e.g. EU), you agree to **grant a permanent, irrevocable, royalty-free license** to do as I please with your contribution.

This means I will have the full rights to incorporate, distribute and/or further modify your changes, without any fees or restrictions from you. I am not interested in any legalese (Gensim is free, I have no budget for it), so if this doesn't work you, I'm sorry but I cannot accept your code.
