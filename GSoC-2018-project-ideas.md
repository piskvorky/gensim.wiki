# Intro

A list of ideas for [Google Summer of Code 2018](https://summerofcode.withgoogle.com/) of new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/).

Potential mentors: 
- [Ivan Menshikh](https://github.com/menshikh-iv)
- [Jayant Jain](https://github.com/jayantj)
- [Shiva Manne](https://github.com/manneshiva)

First of all, please have a look at [Gensim's road-map 2018](https://github.com/RaRe-Technologies/gensim/wiki/Roadmap-(2018)), which describes our main targets for this year, also, check [GSoC 2018 Guide](https://github.com/RaRe-Technologies/gensim/wiki/GSOC-2018-Guide).

You can suggest **any project** related to NLP and machine learning, which, in your opinion, will be a successful addition to Gensim, but considering our wishes will improve your chances of being accepted.

Below you will find the directions that we would be very happy to see in Gensim.


# Performance and API Improvements
## SparseTools package

**Difficulty**: Medium; requires excellent C and optimization skills

**Background**: A package for working with sparse matrices, optimized with Cython, memory-efficient, and **fast**. An improvement or replacement over the recently deprecated scipy's `sparsetools` package, which is only single-threaded, memory-hungry with unnecessary copies, and too slow.

Should also include fast (Cythonized) transformations between the "Gensim streamed corpus" and various formats (scipy.sparse, numpy...). Similar to our existing [matutils](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/matutils.py) module. **Must** support fast operations with sparse matrices, such as multiplying a sparse CSC matrix with a dense matrix, multiplying CSC by a random matrix etc.

**To do**: Need to develop a new package to replace `scipy.sparse` in Gensim. Should significantly increase the performance of sparse multiplications, making use of multiple cores.

**Resources**:
- [Cython-Blis](https://github.com/explosion/cython-blis)
- [Sklearn old issue](https://github.com/scikit-learn/scikit-learn/issues/6186)
- [Excellent thread from maillist, with a partial solution](https://groups.google.com/forum/#!topic/gensim/BVEtU6m-QVI)

## Multiple-stream API

**Difficulty**: Medium; requires good API design skills

**Background**: On powerful machines (>10 cores) we lose ~linear-scalability of our parallelized models. The reason is "worker starvation": on-the-fly reading of the input corpus from its persistent storage (disk, database, generated) and chunking it into jobs for the parallel workers becomes the bottle neck. The master worker is overwhelmed managing the data reading, chunking and data distribution to workers. An example is described [here](https://github.com/RaRe-Technologies/gensim/issues/336). To fix this, we want to allow our users to **supply their input in multiple streams**, as opposed to the single stream right now. This new multi-stream API should be supported by all Gensim models (word2vec, LDA, LSI, etc).

**To do**:
  - Understand the current bottlenecks, how it happens and why
  - Develop the API for a "multi-threaded corpus"
  - Integrate the new API into all models; e.g. by introducing a new parameter `input_streams` (of which the current parameter `corpus` stream is a special case, `input_streams = [corpus]`)

**Resources**:
  - [w2v issue](https://github.com/RaRe-Technologies/gensim/issues/336)
  - [w2v benchmark](https://rare-technologies.com/machine-learning-hardware-benchmarks/)

## Documentation Tooling

**Difficulty:**  Medium; requires excellent UX skills and native English

**Background:** We already have a large number of models, therefore, we want to pay more attention to the model quality (documentation and model discovery being the main thing here). If we have a great model users don't know how (or when) to use - they won't use it! For this reason, we want to significantly improve our documentation.

**To do:**
  - [already under way, WIP] Consistent docstrings for all methods and classes in Gensim
  - An updated new "beginner tutorial chain": an API-centric walk through the Gensim terminology, design   choices, ways of doing things the Gensim way, best practices, FAQ
  - Use-case-centric User-guides for majorall models and use-case pipelines (sphinx-gallery), focusing on how to  solve concrete popular task X
  - A modernnNew slick project website: the current website https://radimrehurek.com/gensim/ is very popular in terms of visitors, but looks embarrassingly dated.
  - Improved UX: analysis of visitor flow, minimizing clicks for common documentation patterns, a logical structure for all documentation, intuitive navigation, improving information discovery for the different types of visitor types (newbies, API docs, use-case docs, power users…)


**Resources:**
  - [Numpy docstring style](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)
  - [Numpy docstring style from sphinx](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html)
  - [Sphinx-Gallery](https://github.com/sphinx-gallery/sphinx-gallery)
  - [Gensim documentation project](https://github.com/RaRe-Technologies/gensim/projects/4)
  - [Daniele Procida: "How documentation works, and how to make it work for your project", video, PyCon 2017](https://www.youtube.com/watch?v=azf6yzuJt54&feature=youtu.be&list=PLBQrpodM6rL-LDUw_gTZKhpYOidQXJNQe)
  - [Daniele Procida: "What nobody tells you about documentation", blogpost](https://www.divio.com/en/blog/documentation/)


# New Machine Learning Models
## Online NNMF

**Difficulty**: Hard

**Background**: Non-negative matrix factorization is an algorithm similar to Latent Semantic Analysis/Latent Dirichlet Allocation. It belongs among *matrix factorization methods* and can be phrased as an *online learning algorithm*, where the model is updated on-the-fly, without the entire training corpus residing in main memory or requiring random access to individual documents. We want a streamed, on-the-fly, efficient implementation.

**To do**: 
Based on an existing online parallel implementation in [libmf](http://www.csie.ntu.edu.tw/~cjlin/libmf/), implement NNMF in Python/Cython in Gensim and evaluate its quality and performance. **Must** support multiple cores on the same machine (multi-threading or multi-processing) and online training.

Implementation must accept input data in a streamed format (a sequence of document vectors). It can use NumPy/SciPy as its building blocks, pushing as much number crunching in the low-level (ideally, BLAS) routines as possible.

We aim for a robust, industry-strength implementations in Gensim, not flimsy academic code. Check corner cases, summarize performance insights into documentation tips and usage examples.

Evaluation can use the Lee corpus of human similarity judgments included with Gensim or evaluate in some other way.

**Resources**: 
- [Online NMF](http://en.wikipedia.org/wiki/Online_NMF). 
- [Gensim github issue #132](https://github.com/piskvorky/gensim/issues/132). 
- [NMF in scikit-learn(not online, not out-of-core)](http://scikit-learn.org/stable/auto_examples/applications/topics_extraction_with_nmf_lda.html)
- [Libmf paper](http://www.csie.ntu.edu.tw/~cjlin/papers/libmf/libmf_journal.pdf)


## Neural networks (similarity learning, state-of-the-art language models)

**Difficulty**: Medium

**Background**: Gensim stands for **gen**erate **sim**ilar, and has traditionally focused on working with vector representations for words, sentences and documents, followed by e.g. cosine similarity to assess the similarity between these word/sentence/document vectors: `sim = cossim(vector1, vector2)`. But in fact, it is not so important for us to represent the texts as vectors as a required intermediate step; it is only important to **assess the similarity**: `sim = blackbox(text1, text2). Methods that don't use vectors, or methods that use vectors only internally as an ancillary step, are fine too. This problem is also called [similarity learning](https://en.wikipedia.org/wiki/Similarity_learning), and neural networks lends themselves naturally.

**To do**: Develop a neural network for this task, from collecting data to publishing benchmark results.

**Resources**: 
- [Similarity learning](https://en.wikipedia.org/wiki/Similarity_learning)
- [Keras](https://keras.io/)
- [PyTorch](http://pytorch.org/)

-------

If you'd like to **work on any of the topics above**, or **have your own ideas for a project**, get in touch at student-projects@rare-technologies.com.