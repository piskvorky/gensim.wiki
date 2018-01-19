# Intro

A list of ideas for [Google Summer of Code 2018](https://summerofcode.withgoogle.com/) of new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/).

Potential mentors: 
- [Ivan Menshikh](https://github.com/menshikh-iv)
- [Jayant Jain](https://github.com/jayantj)
- [Shiva Manne](https://github.com/manneshiva)

First of all, please have a look to [gensim roadmap 2018](https://github.com/RaRe-Technologies/gensim/wiki/Roadmap-(2018)), this demonstrates our main ideas target for this year. 

You can suggest **any project** related to NLP, which, in your opinion, will be a successful addition to gensim, but please consider our wishes. 

Below you will find the directions that we would be very happy to see in gensim

# Documentation

**Difficulty:**  Medium

**Background:** We already have a large number of models, therefore, we want to pay more attention to quality (documentation is main thing here), because if we have a great model and lack of documentation - nobody will use it! For this reason, we want to significantly improve our documentation.

**ToDo:**
  - [WIP] Docstrings for all stuff in gensim
  - New "beginner tutorial chain" (persistent on site and in repository)
  - User-guides for all stuff (sphinx-gallery)
  - New documentation website
  - New structure of documentation

**Resources:**
  - [Numpy docstring style](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)
  - [Numpy docstring style from sphinx](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html)
  - [Sphinx-Gallery](https://github.com/sphinx-gallery/sphinx-gallery)
  - [Gensim documentation project](https://github.com/RaRe-Technologies/gensim/projects/4)
  - [Daniele Procida: "How documentation works, and how to make it work for your project", video, PyCon 2017](https://www.youtube.com/watch?v=azf6yzuJt54&feature=youtu.be&list=PLBQrpodM6rL-LDUw_gTZKhpYOidQXJNQe)
  - [Daniele Procida: "What nobody tells you about documentation", blogpost](https://www.divio.com/en/blog/documentation/)


# Models
## Online NNMF

**Difficulty**: Hard

**Background**: Non-negative matrix factorization is an algorithm similar to Latent Semantic Analysis/Latent Dirichlet Allocation. It falls into matrix factorization methods and can be phrased as an online learning algorithm.

**To do**: 
Based on existing online parallel implementation in [libmf](http://www.csie.ntu.edu.tw/~cjlin/libmf/), implement NNMF in Python/Cython in gensim and evaluate. **Must** support multiple cores on the same machine.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

Evaluation can use the Lee corpus of human similarity judgments included in gensim or evaluate in some other way.

**Resources**: 
- [Online NMF](http://en.wikipedia.org/wiki/Online_NMF). 
- [Gensim github issue #132](https://github.com/piskvorky/gensim/issues/132). 
- [NMF in scikit-learn(not online, not out-of-core)](http://scikit-learn.org/stable/auto_examples/applications/topics_extraction_with_nmf_lda.html)
- [Libmf paper](http://www.csie.ntu.edu.tw/~cjlin/papers/libmf/libmf_journal.pdf)


If you'd like to work on any of the topics below, or have your own ideas, get in touch at student-projects@rare-technologies.com.

