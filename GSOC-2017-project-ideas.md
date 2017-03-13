A list of ideas for [Google Summer of Code 2017](https://summerofcode.withgoogle.com/) of new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/), a scientific Python package for efficient, large-scale topic modeling.

**If you'd like to work on any of the topics below, or have your own ideas, get in touch at student-projects@rare-technologies.com.**

# Visualizations

## Training and Topic Visualization

**Background**: Gensim's motto is "topic modelling for humans". Humans like visualizations, topic modelling and word embeddings lend themselves to multi-dimensional diagrams, pie charts and document graphs very naturally.

**To do**: 

Part 1. Feed stats to TensorBoard during training.

Google's [Tensorflow](https://www.tensorflow.org/) has a very nice web UI called [Tensorboard](https://www.tensorflow.org/get_started/summaries_and_tensorboard). Show gensim's on-going training statistics in it. Perplexity and coherence for LDA. Loss for word2vec/doc2vec.

Part 2. Drill-down view of topics/document clusters. 

LDA produces topics, doc2vec and word2vec give document clusters. Vizualization is a very efficient ways to explore them.

Example plots: display how topics are composed of words. How documents are composed of topics. How corpus is composed of topics. Make the visualization interactive -- go from words to topics, explore the model.

Technologies to use:  [d3.js](http://d3js.org/), or Continuum's [Bokeh](http://bokeh.pydata.org/).



**Resources**: [Survey of LDA visualisations(in Russian)](http://www.machinelearning.ru/wiki/images/2/27/Aysina-2015-visptm.pdf) by  Aysina R.M., Jason Chuang's [Termite](https://github.com/uwdata/termite-data-server) package. Allison Chaney's [TMVE, Topic Model Visualization Engine](https://code.google.com/p/tmve/). [pyLDAvis](https://pypi.python.org/pypi/pyLDAvis/1.0.0) which has been ported from the R package of the same name. 


# Integrations

## Gensim integration with scikit-learn and Keras. Joint project with ShortText package.

**Background**: Gensim is a package for unsupervised learning. That means that in order to apply it to a business problem it's output must go to a supervised classifier. Most popular supervised learning packages are scikit-learn and Keras for neural networks. [ShortText](https://github.com/stephenhky/PyShortTextCategorization) package already provides some integration but it is a 3 month old project with a lot of room for contributions. This will be a joint project with ShortText author Stephen Kwan-Yuet Ho.

**To do**: 
Create a scikit-learn wrapper around all Gensim models to allow their use in a scikit-learn pipeline similar to the wrapper for [LDAModel](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/sklearn_integration/sklearn_wrapper_gensim_ldamodel.py)

Also see the [TODO](https://github.com/stephenhky/PyShortTextCategorization/blob/master/UPCOMING.md) page of ShorText for the tasks.

**Resources**: 
[ShortText](https://github.com/stephenhky/PyShortTextCategorization),[Keras](https://keras.io/), [scikit-learn](https://github.com/scikit-learn/scikit-learn/), [Gensim for movie plot classification tutorial](https://github.com/RaRe-Technologies/movie-plots-by-genre)

## Distributed Word2vec on CPUs on multiple machines


**Background**: 
Gensim contains distributed implementations of several algorithms. The implementations use [Pyro4](http://pythonhosted.org/Pyro4/) for network communication and are fairly low-level.

**To do**: 
Re-implement gensim word2vec algorithm in [Tensorflow](https://www.tensorflow.org/) in order to enable distributed computation. During log model's log in a way that can be displayed in Tensorboard UI.

**Resources**: 
[TensorFlow word2vec implementation](https://www.tensorflow.org/tutorials/word2vec), [Gensim word2vec implementation](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/models/word2vec.py)


##Word2vec on single/multiple GPUs on the same machine



**Background**: Many frameworks have tried to make word2vec run faster by using the GPU but most of the time it runs slower on GPU than on CPU due to the large memory requirements and not all operations being placed on GPU. There are implementations in [DL4J](https://deeplearning4j.org/word2vec.html), [Tensorflow](https://www.tensorflow.org/tutorials/word2vec) and Keras but only [BIDmach](https://github.com/BIDData/BIDMach) implementation runs [faster than on CPU](http://people.eecs.berkeley.edu/~jfc/papers/15/PID3922265.pdf).

**To do**: 
Use Tensorflow framework to utilise a single/multiple GPUs on a single machine.

Make sure that all operations are being placed on gpu to avoid expensive I/O between CPU and GPU. Make sure that batch size is optimal to use all of the GPU memory and minimize number of times that GPU memory is being written into.

If Tensorflow performance is not satisfactory than use a lower level GPU framework, 

Optionally make it support multiple nodes i.e. distributed.

**Resources**: 

Paper benchmarking BIDMach on GPU http://people.eecs.berkeley.edu/~jfc/papers/15/PID3922265.pdf, [blog](https://www.tensorflow.org/tutorials/word2vec) showing that word2vec on Keras is slower on GPU than on CPU, 

# Performance

## Performance improvements in Gensim and ShallowLearn

Cythonize phrases and other easy bottlenecks. Also cythonize FastText Python code to match FastText’s C++ performance.
New algos

Online NMF

Base on libMF.
SLDA

https://github.com/Savvysherpa/slda

Labeled word2vec

Refactoring, performance improvement and evaluation of Labeled Word2vec, an implementation of FastText algorithm by giacbrd


https://github.com/RaRe-Technologies/gensim/pull/1153
