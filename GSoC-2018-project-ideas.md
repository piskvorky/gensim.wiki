# Intro

A list of ideas for [Google Summer of Code 2018](https://summerofcode.withgoogle.com/) of new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/).

Potential mentors: 
- [Ivan Menshikh](https://github.com/menshikh-iv)
- [Jayant Jain](https://github.com/jayantj)
- [Shiva Manne](https://github.com/manneshiva)

First of all, please have a look to [gensim road-map 2018](https://github.com/RaRe-Technologies/gensim/wiki/Roadmap-(2018)), this demonstrates our main ideas target for this year. 

You can suggest **any project** related to NLP, which, in your opinion, will be a successful addition to gensim, but please consider our wishes. 

Below you will find the directions that we would be very happy to see in gensim

# Documentation

**Difficulty:**  Medium

**Background:** We already have a large number of models, therefore, we want to pay more attention to quality (documentation is main thing here), because if we have a great model and lack of documentation - nobody will use it! For this reason, we want to significantly improve our documentation.

**To do:**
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

# Performance
## SparseTools package

**Difficulty**: Medium

**Background**: A package for working with sparse matrices, built on top of scipy, optimized with Cython, memory-efficient, and fast. An improvement and replacement on recently deprecated scipy's sparsetools package.

Should also include faster (Cythonized) transformations between the "gensim streamed corpus" and various formats (scipy.sparse, numpy...). Similar to matutils. **Must** allows making multiplication (and other) operation with sparse matrices fastly.

**To do**: Need to develop new package (or any alternative way) that will replace `scipy` in gensim. Should significantly increase the performance of sparse multiplication.

**Resources**:
- [Cython-Blis](https://github.com/explosion/cython-blis)
- [Sklearn old issue](https://github.com/scikit-learn/scikit-learn/issues/6186)
- [Thread from maillist](https://groups.google.com/forum/#!topic/gensim/BVEtU6m-QVI)

## Multiple-stream API

**Difficulty**: medium/hard

**Background**: On powerful machines (>10 cores) we lose ~linear-scalability of performance, the reason is "IO-bottleneck", i.e. we read corpus really slow, for this reason, if we increase the number of workers, we didn't receive any performance boost, good example described [here](https://github.com/RaRe-Technologies/gensim/issues/336) To fix this situation, our corpus should be read with multiple threads and this should be supported by all gensim models (word2vec, LDA, LSI, etc). This task is very engineering, need serious programming skill.

**To do**:
  - Analyze bottleneck, how it happens and why
  - Develop multi-threaded corpus
  - Integrate it with all models


**Resources**:
  - [w2v issue](https://github.com/RaRe-Technologies/gensim/issues/336)
  - [w2v benchmark](https://rare-technologies.com/machine-learning-hardware-benchmarks/)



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


## Neural networks (similarity learning, state-of-the-art language models)

**Difficulty**: Medium

**Background**: Gensim is **gen**eral **sim**ilarity, all the previous time we work with vector representation for words, sentences, texts, etc. But our general target is **well-defined similarity function**. In fact, it is not so important for us to **present the document**, it is important for us to **distance** them. This problem looks like [similarity learning](https://en.wikipedia.org/wiki/Similarity_learning), and we think that neural networks will help us.

**To do**: Need to develop a universal neural network for this task (full process: from collecting data to publishing benchmark results). Idea - pass 2 documents (as a list of tokens) and receive one number as an output of network - a distance between this documents.
**Must** support streaming & multicore + gensim-like API. 

**Resources**: 
- [Similarity learning](https://en.wikipedia.org/wiki/Similarity_learning)
- [Keras](https://keras.io/)
- [PyTorch](http://pytorch.org/)




If you'd like to **work on any of the topics below**, or **have your own ideas**, get in touch at student-projects@rare-technologies.com.

