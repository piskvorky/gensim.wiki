A list of ideas for [Google Summer of Code 2017](https://summerofcode.withgoogle.com/) of new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/), a scientific Python package for efficient, large-scale topic modeling.

The ideas are listed in the order of descending importance to the project.

Potential mentors: Radim Rehurek, Stephen Kwan-Yuet Ho and Lev Konstantinovskiy. More mentors coming soon.

**If you'd like to work on any of the topics below, or have your own ideas, get in touch at student-projects@rare-technologies.com.**

# Visualizations

## Training and Topic Visualization

**Difficulty**:Intermediate.

**Background**: Gensim's motto is "topic modelling for humans". Humans like visualizations, topic modelling and word embeddings lend themselves to multi-dimensional diagrams, pie charts and document graphs very naturally.

**To do**: 

Part 1. Feed stats to TensorBoard during training.

Google's [Tensorflow](https://www.tensorflow.org/) has a very nice web UI called [Tensorboard](https://www.tensorflow.org/get_started/summaries_and_tensorboard). Show gensim's on-going training statistics in it. Perplexity and coherence for LDA. Loss for word2vec/doc2vec.

Part 2. Drill-down view of topics/document clusters. 

LDA produces topics, doc2vec and word2vec give document clusters. Vizualization is a very efficient ways to explore them.

Example plots: display how topics are composed of words. How documents are composed of topics. How corpus is composed of topics. Make the visualization interactive -- go from words to topics, explore the model.

Technologies to use:  [d3.js](http://d3js.org/), or Continuum's [Bokeh](http://bokeh.pydata.org/).



**Resources**: [Survey of LDA visualisations(in Russian)](http://www.machinelearning.ru/wiki/images/2/27/Aysina-2015-visptm.pdf) by  Aysina R.M., Jason Chuang's [Termite](https://github.com/uwdata/termite-data-server) package. Allison Chaney's [TMVE, Topic Model Visualization Engine](https://code.google.com/p/tmve/). [pyLDAvis](https://pypi.python.org/pypi/pyLDAvis/1.0.0) which has been ported from the R package of the same name. 

[pca vizualization showing linear substructure in glove](https://nlp.stanford.edu/projects/glove/). Here is a link to how it is [made](https://twitter.com/stanfordnlp/status/839333232071991297)

[text viz collection](http://textvis.lnu.se/)

# Performance

## Performance improvements in Gensim and FastText


**Difficulty**:Intermediate.

**Background**: Facebook AI Research has released a new word embedding [FastText](https://github.com/facebookresearch/fastText/). It performs better than old popular Word2vec on syntactic tasks and supports out-of-vocabulary words. The initial implementation was in C++, later @giacbrd produced a Python implementation building on top of Gensim code.

Python performance can be greatly improved by re-writing frequently used and time consuming part in a Cython format that compiles to C. For example, that is how the Gensim word2vec algorithm in Python became [faster than in C](https://rare-technologies.com/word2vec-in-python-part-two-optimizing/)


**To do**:

Refactoring, performance improvement and evaluation of FastText in Python(aka Labeled word2vec). Distributed, multicore and GPU versions. Some parts will need to be re-written in Cython and Tensorflow.

Cythonize gensim [phrases](https://github.com/RaRe-Technologies/gensim/issues/1141#issuecomment-285646650) module and other easy bottlenecks. Also cythonize [FastText in Python](https://github.com/giacbrd/ShallowLearn) code to match FastText’s C++ performance.

**Resources**:

Labeled Word2vec [PR](https://github.com/RaRe-Technologies/gensim/pull/1153) by @giacbrd in gensim

Official FastText discussion group on [Facebook](https://www.facebook.com/groups/1174547215919768/)


# Integrations

## Gensim integration with scikit-learn and Keras. Joint project with ShortText package.

**Difficulty**:Intermediate.

**Background**: Gensim is a package for unsupervised learning. That means that in order to apply it to a business problem it's output must go to a supervised classifier. Most popular supervised learning packages are scikit-learn and Keras for neural networks. [ShortText](https://github.com/stephenhky/PyShortTextCategorization) package already provides some integration but it is a 3 month old project with a lot of room for contributions. This will be a joint project with ShortText author Stephen Kwan-Yuet Ho.

**To do**: 
Create a scikit-learn wrapper around all Gensim models to allow their use in a scikit-learn pipeline similar to the wrapper for [LDAModel](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/sklearn_integration/sklearn_wrapper_gensim_ldamodel.py)

Also see the [TODO](https://github.com/stephenhky/PyShortTextCategorization/blob/master/UPCOMING.md) page of ShorText for the tasks.

**Resources**: 
[ShortText](https://github.com/stephenhky/PyShortTextCategorization),[Keras](https://keras.io/), [scikit-learn](https://github.com/scikit-learn/scikit-learn/), [Gensim for movie plot classification tutorial](https://github.com/RaRe-Technologies/movie-plots-by-genre)

## Distributed Word2vec on CPUs on multiple machines

**Difficulty**:Intermediate.

**Background**: 
Gensim contains distributed implementations of several algorithms. The implementations use [Pyro4](http://pythonhosted.org/Pyro4/) for network communication and are fairly low-level.

**To do**: 
Re-implement gensim word2vec algorithm in [Tensorflow](https://www.tensorflow.org/) or Spark in order to enable distributed computation. During log model's log in a way that can be displayed in Tensorboard UI.

**Resources**: 
[TensorFlow word2vec implementation](https://www.tensorflow.org/tutorials/word2vec), [Gensim word2vec implementation](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/models/word2vec.py)


## Word2vec on single/multiple GPUs on the same machine

**Difficulty**:Hard.

**Background**: Many frameworks have tried to make word2vec run faster by using the GPU but most of the time it runs slower on GPU than on CPU due to the large memory requirements and not all operations being placed on GPU. There are implementations in [DL4J](https://deeplearning4j.org/word2vec.html), [Tensorflow](https://www.tensorflow.org/tutorials/word2vec) and Keras but only [BIDmach](https://github.com/BIDData/BIDMach) implementation runs [faster than on CPU](http://people.eecs.berkeley.edu/~jfc/papers/15/PID3922265.pdf).

**To do**: 
Use Tensorflow framework to utilise a single/multiple GPUs on a single machine.

Make sure that all operations are being placed on gpu to avoid expensive I/O between CPU and GPU. Make sure that batch size is optimal to use all of the GPU memory and minimize number of times that GPU memory is being written into.

If Tensorflow performance is not satisfactory than use a lower level GPU framework, 

Optionally make it support multiple nodes i.e. distributed.

**Resources**: 

Paper benchmarking BIDMach on GPU http://people.eecs.berkeley.edu/~jfc/papers/15/PID3922265.pdf, [blog](https://www.tensorflow.org/tutorials/word2vec) showing that word2vec on Keras is slower on GPU than on CPU, 







# New algorithms

## Online NNMF

**Difficulty**:Hard.

**Background**: Non-negative matrix factorization is an algorithm similar to Latent Semantic Analysis/Latent Dirichlet Allocation. It falls into matrix factorization methods and can be phrased as an online learning algorithm.

**To do**: 
Based on existing online parallel implemenation in [libmf](http://www.csie.ntu.edu.tw/~cjlin/libmf/), implement NNMF in Pytohn/Cython in gensim and evaluate. Must support multiple cores on the same machine. Optionally also implement a distributed cluster version using Tensorflow.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

Evaluation can use the Lee corpus of human similarity judgements included in gensim, or evaluate in some other way.

**Resources**: [Online NMF](http://en.wikipedia.org/wiki/Online_NMF). [Gensim github issue #132](https://github.com/piskvorky/gensim/issues/132). [NMF in scikit-learn(not online, not out-of-core)](http://scikit-learn.org/stable/auto_examples/applications/topics_extraction_with_nmf_lda.html), [Libmf paper](http://www.csie.ntu.edu.tw/~cjlin/papers/libmf/libmf_journal.pdf)



##  Supervised LDA

**Difficulty**:Easy.

**Background**: Many users have requested "supervised Latent Dirichlet Allocation, LDA" in gensim.

**To do**: Implement sLDA in a scalable manner in gensim and evaluate. Also implement a distributed cluster version on Tensorflow, and a version that can use multiple cores on the same machine.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

Evaluation can use the Lee corpus of human similarity judgements included in gensim, or evaluate in some other way.

**Resources**: Wang&Blei&Fei's [sLDA paper](http://www.cs.cmu.edu/~chongw/slda/).

Ramage &al's [Labeled LDA](http://aclweb.org/anthology//D/D09/D09-1026.pdf).

Jagarlamundi's [Seeded LDA](http://www.umiacs.umd.edu/~jags/index.html) 

Implementation of sLDA on [David Blei's page](https://www.cs.princeton.edu/~blei/topicmodeling.html).

Implementation of SLDA in [Python with Cython](https://github.com/Savvysherpa/slda)

[Gensim github issue #121](https://github.com/piskvorky/gensim/issues/121).

## Word2Vec/Doc2Vec: Implement 'Translation Matrix' of 'Exploiting similarities among languages for machine translation'

**Difficulty**:Easy.

**Background**:
Section 4 of Mikolov, Le, & Sutskever's paper on [word2vec for machine translation](http://arxiv.org/pdf/1309.4168.pdf) describes a way to map words between two separate vector models, as in the example of word vectors induced for two different natural languages. 

Section 2.2 of '[Skip-Thought Vectors](http://arxiv.org/abs/1506.06726)' uses a similar technique to bootstrap a larger vocabulary in their model, from a pre-existing larger word2vec model. 

The same technique could be valuable for adapting to drifting word representations, when training over large datasets over long timeframes. Specifically: as new information introduces extra words, and newer examples of word usage, older words may (and probably should) relocate for the model to continue to perform optimally on the training task, on more-recent text. (In a sense, words should rearrange to 'make room' for the new words and examples.) As these changes accumulate, older representations (or cached byproducts) may not be directly comparable to the latest representations – unless a translation-matrix-like adjustment is made. (The specifics of the translation may also indicate areas of interest, where usage or meanings are changing rapidly.)

[Implementation work by Georgiana Dinu](http://clic.cimec.unitn.it/~georgiana.dinu/down/), linked from the word2vec homepage, may be relevant if license-compatible. (*Update:* In correspondence, Dinu has given approval to re-use that code in gensim, if it's helpful.)

[Implementation with normal equations](https://www.academia.edu/24535763/Clustering_Comparable_Corpora_of_Russian_and_Ukrainian_Academic_Texts_Word_Embeddings_and_Semantic_Fingerprints). In paper by [Andrey Kutuzov](https://github.com/akutuzov) this was successfully used with Gensim to `translate' between Ukrainian and Russian. [Code](https://cloud.mail.ru/public/Eune/tN7ssqtWj). Can be easily integrated into Gensim.


[Jason of jxieeducation.com blog](http://jxieeducation.com/2016-06-06/Translation-Between-Word-Embeddings/) has also run an experiment suggesting the usefulness of this approach, in this case using sklearn's Linear Regression to learn the projection.

The [Procrustes matrix alignment example code](https://gist.github.com/quadrismegistus/09a93e219a6ffc4f216fb85235535faf) by [Ryan Heuser](https://github.com/quadrismegistus) based on [HistWords by William Hamilton](https://github.com/williamleif/histwords) does something similar and may be of direct use, or use as a model.
