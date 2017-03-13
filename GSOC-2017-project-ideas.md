A list of ideas for [Google Summer of Code 2017](https://summerofcode.withgoogle.com/) of new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/), a scientific Python package for efficient, large-scale topic modeling.

**If you'd like to work on any of the topics below, or have your own ideas, get in touch at student-projects@rare-technologies.com.**

# Visualisations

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

**To do**: 

**Resources**: 


Tensorflow integration. Loss logged in Tensorboard while training

##Word2vec on GPU/multiple gpus on the same machine

Tensorflow or lower-level library integration.

Has to be faster than on gpu. All existing python frameworks are slower on gpu than on cpu due to the algorithm being memory-intensive and not all operations being placed on gpu. Use tensorflow or lower level framework.




**Background**: 

**To do**: 

**Resources**: 


Performance improvements in Gensim and ShallowLearn

Cythonize phrases and other easy bottlenecks. Also cythonize FastText Python code to match FastText’s C++ performance.
New algos

Online NMF

Base on libMF.
SLDA

https://github.com/Savvysherpa/slda

Labeled word2vec

Refactoring, performance improvement and evaluation of Labeled Word2vec, an implementation of FastText algorithm by giacbrd


https://github.com/RaRe-Technologies/gensim/pull/1153
