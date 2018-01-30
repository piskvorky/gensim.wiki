A list of ideas for new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/), a scientific Python package for efficient, large-scale topic modeling.

This page contains an initial short description of a project. For longer, more academic descriptions of projects see our [Student Projects](https://github.com/RaRe-Technologies/gensim/wiki/Student-Projects) page. However, any of the projects below is fit for an Incubator project or for Google Summer of Code. We just didn't have the time yet to expand its description into a longer one.

Gensim's design philosophy builds on **data streaming** to process very large datasets (larger than RAM; potentially infinite). Data points are processed one at a time, in constant RAM.

This places stringent requirements on the internal algorithms used (online learning, single pass methods) as well as their implementation, to achieve top performance and robustness.

If you'd like to work on any of the topics below, or have your own ideas, get in touch on the [gensim mailing list](https://groups.google.com/forum/#!forum/gensim).

---

## Visualizations

**Background**: Gensim's motto is "topic modelling for humans". Humans like visualizations, and topic modelling lends itself to pie charts and document graphs very naturally.

**To do**: survey the ways people visualize topic models. Integrate a visualization package, or implement own. Build on top of modern technologies like [d3.js](http://d3js.org/), or Continuum's [Bokeh](http://bokeh.pydata.org/).

The scope of this project can range from a few visualization routines to a full HTTP client/server framework, ala [Termite](https://github.com/uwdata/termite-data-server).

Example plots: display how topics are composed of words. How documents are composed of topics. How corpus is composed of topics. Make the visualization interactive -- go from words to topics, explore the model.

**Resources**: Jason Chuang's [Termite](https://github.com/uwdata/termite-data-server) package. Allison Chaney's [TMVE, Topic Model Visualization Engine](https://code.google.com/p/tmve/). [pyLDAvis](https://pypi.python.org/pypi/pyLDAvis/1.0.0) which has been ported from the R package of the same name.


## Sanity checks

**Background**: Gensim newbs sometimes mistakenly pass documents where a whole corpus is assumed. Or pass strings where a list of tokens is assumed etc.

This results in runtime errors, which confuses novices. Even worse, where gensim expects a sequence (~list of tokens) and user passes a string, there is no error (string is also an iterable!) but the individual string letters are silently treated as whole tokens, leading to unexpected results...

**To do**: Collect/survey common newbie errors and then implement sanity checks that catch them early. This could be a method/set of methods that accept an object and check whether it's really a streamed corpus, whether it's empty, contains strange ids, ids in right order, strange feature weights... In case there's anything fishy, log a warning.

**Resources**: `utils.is_corpus()` checks whether the input is a corpus, without destroying the data, in case the content is streamed and non-repeatable. Can serve as a starting point template.


##  Model selection

**Background**: Gensim strives for reasonable defaults/automatically tuned parameters, but there are usually a few knobs that can be turned for each model (such as the number of topics). Currently there is no support for automatically evaluating model quality, trying different values for these parameters. Users must write an explicit for-loop, going through desired values and recording the best performing combination.

**To do**: Design an API that automates going through desired parameter values and records the best combination. Ideally, the evaluation happens in parallel, to speed things up and make better use of multicore/cluster setups.

The API must support streamed input (iterables) and piping several transformations one after another, each with different set of available parameters (e.g. Dictionary's `filter_extremes` followed by TF-IDF's `normalization` followed by LSI's `num_topics`).

**Resources**: Scikit-learn has a good [API for parameter grid search](http://scikit-learn.org/stable/modules/grid_search.html), including parallelization. Maybe integrate the scikit-learn search methods directly if they're powerful enough to do accept streamed data; otherwise reimplement the loops directly.

Parallelization resources: [multiprocessing](https://docs.python.org/2/library/multiprocessing.html), [joblib](https://pythonhosted.org/joblib/), [celery](http://www.celeryproject.org/).


## Distributed computing

**Background**: Gensim contains distributed implementations of several algorithms. The implementations use [Pyro4](http://pythonhosted.org/Pyro4/) for network communication and are fairly low-level.

**To do**: Investigate + integrate one of the higher level frameworks for distributed computation, so that gensim can plug into them without reinventing the wheel. Implement one of the algorithms in gensim in this framework: for example, adapt the distributed [online Latent Semantic Analysis](http://radimrehurek.com/gensim/models/lsimodel.html) or [online LDA](http://radimrehurek.com/gensim/models/ldamodel.html) that are already in gensim.

The solution **must support online computation** (data coming as a non-repeatable stream of documents); batch processing is not enough.

Integration with a framework that plays well with Python (i.e. avoids [Spark's serialisation](http://www.slideshare.net/wesm/pydata-the-next-generation) ) to disk would be better, so [Ibis](http://www.ibis-project.org/) is a good candidate.

**Resources**: [Ibis](http://www.ibis-project.org/) [Celery](http://www.celeryproject.org/), [Spark](http://spark.apache.org/), [Disco](http://discoproject.org/), [Storm, Samza](http://samza.incubator.apache.org/learn/documentation/0.7.0/comparisons/storm.html). Get in touch on the [mailing list](https://groups.google.com/forum/#!forum/gensim)/[@radimrehurek](https://twitter.com/radimrehurek)/[@ogrisel](https://twitter.com/ogrisel).


## Distributed similarity queries

**Background**: gensim implements fast routines for similarity retrieval ("give me documents similar to this one, using Latent Semantic Analysis"). The routines can make use of multiple cores (using BLAS), but not multiple machines. For large datasets, it is desirable to store shards in a distributed manner, across a cluster of computers. During querying, collect and merge results from all shards.

**To do**: Extend the sharding already present in gensim, so that different shards can reside on different computers. Design an API to make the concept of "shards" flexible, so that similarity classes that use different implementations (see k-NN above) can plug into it easily.

The network communication must use a fast protocol (Pyro? ØMQ?), so as to not increase query latency too much.

**Resources**: gensim mailing list.


## Online NNMF

**Background**: Non-negative matrix factorization is an algorithm similar to Latent Semantic Analysis/Latent Dirichlet Allocation. It falls into matrix factorization methods and can be phrased as an online learning algorithm.

**To do**: Implement NNMF in gensim and evaluate. Optionally also implement a distributed cluster version, or a version that can use multiple cores on the same machine.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

Evaluation can use the Lee corpus of human similarity judgements included in gensim, or evaluate in some other way.

**Resources**: [Online NMF](http://en.wikipedia.org/wiki/Online_NMF). [Gensim github issue #132](https://github.com/piskvorky/gensim/issues/132).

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


##  Supervised LDA

**Background**: Users have requested "supervised Latent Dirichlet Allocation, LDA" in gensim.

**To do**: Implement sLDA in a scalable manner in gensim and evaluate. Optionally also implement a distributed cluster version, or a version that can use multiple cores on the same machine.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

Evaluation can use the Lee corpus of human similarity judgements included in gensim, or evaluate in some other way.

**Resources**: Wang&Blei&Fei's [sLDA paper](http://www.cs.cmu.edu/~chongw/slda/).

Ramage &al's [Labeled LDA](http://aclweb.org/anthology//D/D09/D09-1026.pdf).

Jagarlamundi's [Seeded LDA](http://www.umiacs.umd.edu/~jags/index.html) 

Implementation of sLDA on [David Blei's page](https://www.cs.princeton.edu/~blei/topicmodeling.html).

[Gensim github issue #121](https://github.com/piskvorky/gensim/issues/121).

##  Explicit Semantic Analysis, ESA

**Background**: ESA is a different method of unsupervised document analysis, using Wikipedia as a resource. It uses a different type of analysis to the [Bayesian/linear algebra/numerical] models already in gensim, making for a refreshing addition.

**To do**: Implement ESA in gensim and evaluate. Optionally also implement a distributed cluster version, or a version that can use multiple cores on the same machine.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

Evaluation can use the Lee corpus of human similarity judgements included in gensim, or evaluate in some other way.

**Resources**: [Explicit Semantic Analysis](http://en.wikipedia.org/wiki/Explicit_semantic_analysis).

There's a tentative pull request on [github #107](https://github.com/piskvorky/gensim/pull/107), which is not up to gensim standards and needs further polishing/engineering.


##  Dynamic Topic Models improvements

**Background**: Dynamic topic models are generative models that can be used to analyze the evolution of (unobserved) topics of a collection of documents over time. This family of models was proposed by David Blei and John Lafferty and is an extension to Latent Dirichlet Allocation (LDA) that can handle sequential documents. DTM  has already been implemented in Gensim by Google Summer of Code student @bhargavvader

**To do**: Implement a distributed cluster version of DTM, and a version that can use multiple cores on the same machine. Implement DIM in gensim and evaluate.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

Gensim doesn't include any support for "timed streams", or time tags, at the moment. So part of this project will be engineering a clean API for this new functionality.

**Resources**: [Dynamic Topic Models](http://en.wikipedia.org/wiki/Dynamic_topic_model).

Original Blei&Lafferty article [PDF](http://www.cs.cmu.edu/~lafferty/pub/dtm.pdf).

Wang&Blei&Heckerman article on Continuous Time Dynamic Topic Model [PDF](http://arxiv.org/pdf/1206.3298.pdf).

Wang&McCallum: "Topics over time" [PDF](https://people.cs.umass.edu/~mccallum/papers/tot-kdd06.pdf).

Academic implementation of DTM on [David Blei's page](https://www.cs.princeton.edu/~blei/topicmodeling.html).

Gensim implementation of [DTM](https://github.com/RaRe-Technologies/gensim/blob/develop/gensim/models/ldaseqmodel.py).

##  Author-Topic Models

**Already [being worked on](https://github.com/RaRe-Technologies/gensim/pull/893) by @olavurmortensen**

**Background:** A generative model for documents that extends LDA to include authorship information. Each author is associated with a multinomial distribution over topics and each topic is associated with a multinomial distribution over words. 

Applications to computing similarity between authors and entropy of author output.

**To do**: Implement the author-topic model in gensim and evaluate. Optionally also implement a distributed cluster version, or a version that can use multiple cores on the same machine.

Implementation must accept data in stream format (sequence of document vectors). It can use NumPy/SciPy as building blocks, pushing as much number crunching in low-level (ideally, BLAS) routines as possible.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

**Resources**: "The Author-Topic Model for Authors and Documents" by Rosen-Zvi&al [PDF](http://www.datalab.uci.edu/author-topic/398.pdf).

Christopher Grainger [offered help](https://groups.google.com/d/msg/gensim/as9dE38r_B0/XOxVCm5yVIwJ).


##  Nested Hierarchical Dirichlet Processes

**Background**: Paisley, Wang, Blei, Jordan recently developed a [stochastic variational version of nested HDP](http://arxiv.org/pdf/1210.6738v4.pdf). It reportedly preforms better than HDP etc. (of course!).

**To do**: Implement this model (probably extending / replacing the existing online HDP implementation in gensim) and evaluate it. Optionally also implement a distributed cluster version, or a version that can use multiple cores on the same machine.

Implementation must accept data in stream format (sequence of document vectors), to allow large inputs.

We aim for robust, industry-strength implementations in gensim, not flimsy academic code. Check corner 
cases, summarize insights into documentation tips and examples.

**Resources**: "Nested Hierarchical Dirichlet Processes" by John Paisley, Chong Wang, David M. Blei and Michael I. Jordan [PDF](http://arxiv.org/pdf/1210.6738v4.pdf).

## Pachinko Allocation Model

**Background** Li, McCallum developed a hierarchical LDA-like model for document classification. They report 2-5% accuracy improvements over an LDA model on a test corpus. (http://people.cs.umass.edu/~mccallum/papers/pam-icml06.pdf)

An implementation of this model may provide additional alternatives in choice of model, which in some cases may be helpful.

An implementation must be heavily unit tested and and production-ready. It would use many of the same classes and methods as the LDA, which is a bonus in terms of a first pass at implementation.

**Resources**
Blei, D., Griffiths, T., Jordan, M., & Tenenbaum, J. (2004).
Hierarchical topic models and the nested Chinese restaurant
process. NIPS.

Blei, D., Ng, A., & Jordan, M. (2003). Latent Dirichlet
allocation. Journal of Machine Learning Research, 3,
993–1022.

Diggle, P. J., & Gratton, R. J. (1984). Monte Carlo methods
of inference for implicit statistical models. Journal
of the Royal Statistical Society B, 46, 193–227.

Li, W., Blei, D., & McCallum, A. (2007). Nonparametric
Bayes pachinko allocation.

Li, W., & McCallum, A. (2006). Pachinko allocation:
DAG-structured mixture models of topic correlations.
ICML.

Minka, T. (2000). Estimating a Dirichlet distribution.
Rosen-Zvi, M., Griffiths, T., Steyvers, M., & Smyth, P.
(2004). The author-topic model for authors and documents.
UAI.

Wallach, H. M. (2006). Topic modeling: beyond bag-ofwords.
ICML.



## SparseTools package

See https://github.com/scikit-learn/scikit-learn/issues/6186

A package for working with sparse matrices, built on top of scipy, optimized with Cython, memory-efficient and fast. An improvement and replacement on recently deprecated scipy's sparsetools package.

Should also include faster (Cythonized) transformations between the "gensim streamed corpus" and various formats (scipy.sparse, numpy...). Similar to matutils (https://radimrehurek.com/gensim/matutils.html#gensim.matutils.corpus2csc )

## Glove word-embedding integration

Integrate or re-write in an optimized way the glove word-embedding code by Maciej Kula (https://github.com/maciejkula/glove-python). Next step would be adding Swivel algorithm support


## WordRank 

WordRank is a new word embedding algorithm.

Investigate how it compares to word2vec by expanding on the approach in this [blog](http://deliprao.com/archives/124).

## Wrapper for BigARTM Topic Modeling package

See [BigARTM github page](https://github.com/bigartm/bigartm)

## Add Montemurro and Zanette algorithm

See https://github.com/RaRe-Technologies/gensim/issues/665


##LargeVis

A technique for Visualizing Large-scale and High-dimensional Data. Faster than t-SNE!

Code in https://github.com/lferry007/LargeVis

https://arxiv.org/abs/1602.00370


# Implement VarEmbed: Use morphology for word-embeddings

Very useful in non-English languages.

The paper mentions some Recurrent Neural Network code using `blocks` package.

http://arxiv.org/pdf/1608.01056.pdf

# Spectral LDA in Python

Much better performance than current variational inference way to fit LDA.

Either implement in Python or find a way to load the model trained on Spark.

[Code and paper references](https://github.com/FurongHuang/SpectralLDA-TensorSpark)

# Intrinsic evaluation of word2vec models with QVec

Shows how good your word2vec model is on specific syntactic and semantic tasks.
Wrapper around this code https://github.com/ytsvetko/qvec

# Word sense embedding

A sense embedding is able to learn multiple representations per word capturing different word meanings. 

Integrate one of existing word sense embeddings into gensim. Adagram is the best one currently.

Low priority as rarely appears in production.

Consider:

[Adagram](https://github.com/sbos/AdaGram.jl)

[Sensegram](https://github.com/tudarmstadt-lt/sensegram) 
 
# Compare tensorflow and gensim summarizations

https://research.googleblog.com/2016/08/text-summarization-with-tensorflow.html

# Implement Wordspace in Python

Translate from R into Python using existing Gensim code. Medium difficulty.

From [gensim issue suggestion](https://github.com/RaRe-Technologies/gensim/issues/855):
"Hi, it seems that wordspace model is very useful (http://infomap-nlp.sourceforge.net/doc/algorithm.html and https://cran.r-project.org/web/packages/wordspace/index.html). It is similar to the lsa model except that wordspace decomposes a co-occurrence matrix instead of term-document matrix."

# Add cuckoo hashing to dictionary to avoid collisions

Change [HashDictionary](https://github.com/RaRe-Technologies/gensim/master/gensim/corpora/hashdictionary.py) to use [cuckoo hashing](http://alex.smola.org/data/kdd2015/Cuckoo.pdf). 

Hat-tip to A. Mueller

# Add word embedding from "Learning Distributed Word Representations For
Bidirectional LSTM Recurrent Neural Network" paper

See [paper](https://www.aclweb.org/anthology/N/N16/N16-1064.pdf)

## Automatic topic labeling

Implement algorithm from the paper [Automatic Labeling of Multinomial Topic Models
Qiaozhu Mei et al](http://sifaka.cs.uiuc.edu/czhai/pub/kdd07-label.pdf)
Suggestion from [Jason Liu](http://jxnl.co/)

## Joint embedding

Slight modification of word2vec for the purpose of sponsored advertising. See this paper ["Joint Embedding of Query and Ad by Leveraging Implicit Feedback"](https://www.semanticscholar.org/paper/Joint-Embedding-of-Query-and-Ad-by-Leveraging-Lee-Hu/52266935a77e840ffb506b9da08becb4ced16fcd)


## Implement OHDOCLUS – Online and Hierarchical Document Clustering

See https://github.com/ruiEnca/ohDoclus

## Integrate with PhraseMachine - phrase detection based on part of speech tagging

See code and paper at https://github.com/slanglab/phrasemachine

## Factor analysis algorithms and code

See how it works, compare to existing techniques, maybe get in touch for inclusion / robust reimplementation in gensim.

Code from 2014: https://github.com/cangermueller/vbmfa

## Pivoted normalization for tfidf model

See https://github.com/RaRe-Technologies/gensim/issues/220

## Word2Vec/Doc2Vec: Implement 'Translation Matrix' of 'Exploiting similarities among languages for machine translation'

Section 4 of Mikolov, Le, & Sutskever's paper on [word2vec for machine translation](http://arxiv.org/pdf/1309.4168.pdf) describes a way to map words between two separate vector models, as in the example of word vectors induced for two different natural languages. 

Section 2.2 of '[Skip-Thought Vectors](http://arxiv.org/abs/1506.06726)' uses a similar technique to bootstrap a larger vocabulary in their model, from a pre-existing larger word2vec model. 

The same technique could be valuable for adapting to drifting word representations, when training over large datasets over long timeframes. Specifically: as new information introduces extra words, and newer examples of word usage, older words may (and probably should) relocate for the model to continue to perform optimally on the training task, on more-recent text. (In a sense, words should rearrange to 'make room' for the new words and examples.) As these changes accumulate, older representations (or cached byproducts) may not be directly comparable to the latest representations – unless a translation-matrix-like adjustment is made. (The specifics of the translation may also indicate areas of interest, where usage or meanings are changing rapidly.)

[Implementation work by Georgiana Dinu](http://clic.cimec.unitn.it/~georgiana.dinu/down/), linked from the word2vec homepage, may be relevant if license-compatible. (*Update:* In correspondence, Dinu has given approval to re-use that code in gensim, if it's helpful.)

[Implementation with normal equations](https://www.academia.edu/24535763/Clustering_Comparable_Corpora_of_Russian_and_Ukrainian_Academic_Texts_Word_Embeddings_and_Semantic_Fingerprints). In paper by [Andrey Kutuzov](https://github.com/akutuzov) this was successfully used with Gensim to `translate' between Ukrainian and Russian. [Code](https://cloud.mail.ru/public/Eune/tN7ssqtWj). Can be easily integrated into Gensim.


[Jason of jxieeducation.com blog](http://jxieeducation.com/2016-06-06/Translation-Between-Word-Embeddings/) has also run an experiment suggesting the usefulness of this approach, in this case using sklearn's Linear Regression to learn the projection.

The [Procrustes matrix alignment example code](https://gist.github.com/quadrismegistus/09a93e219a6ffc4f216fb85235535faf) by [Ryan Heuser](https://github.com/quadrismegistus) based on [HistWords by William Hamilton](https://github.com/williamleif/histwords) does something similar and may be of direct use, or use as a model.

---

### Word2Vec/Doc2Vec: Add 'Adagrad' Gradient-Descent Option

Some Word2Vec/Doc2Vec papers or projects suggest they've used 'Adagrad' to speed gradient-descent. Having it as an option (for comparative evaluation) and then possibly the default (if it's a clear speed win) would be nice for Word2Vec/Doc2Vec. 

### Test Online Word2vec better
 
From the [mailing list comment](https://groups.google.com/d/msg/gensim/sQcc9TFqhhQ/uozprWPtAQAJ)

The testing that's occurred with this new feature has really only verified that new tokens are available with at-a-glance somewhat-meaningful vectors. The effect on existing tokens, or relations with tokens that don't appear in later training batches, hasn't been evaluated. (I'm also not sure it's doing the best thing with respect to features like frequent-word downsampling.)

### Unsupervised Seq2seq

Implement in tensorflow.
Reproduce this [paper](https://arxiv.org/abs/1506.05869) or try another GAN model

### Decompose dense embeddings into sparse interpretable components

Similar to this [blog](http://gabgoh.github.io/ThoughtVectors/) on images of faces

### Structural Topic Models

See https://github.com/RaRe-Technologies/gensim/issues/1038

### LazySVD

Fast SVD algorithm. Requires knowledge of C and algorithmic optimizations.

https://arxiv.org/abs/1607.03463

### Unsupervised segmentation into blocks/sentences/words

See discussion in
https://github.com/RaRe-Technologies/gensim/issues/1135#issuecomment-277529491

### Integration with shorttext supervised learning package

This integration with sklearn and keras should be a part of gensim: https://github.com/stephenhky/PyShortTextCategorization

### SentencePiece: Unsupervised language-agnostic tokenization

Google has recently released [Code](https://github.com/google/sentencepiece) for SentencePiece algorithm.

Implement a gensim wrapper if it produces a good benchmark against supervised tokenization 

It fits in the same space as existing Gensim module Phrases. This module is useful to a lot of people even though it is simple and general.

### Port ldatuning metrics to gensim

Very useful metrics for selecting the number of topics in LDA
http://rpubs.com/siri/ldatuning


### Anchored CorEx: Hierarchical Topic Modeling with Minimal Domain Knowledge

Implement a gensim version of this algorithm. Main features: topic seeding through "anchor words" and hierarchical TM.

Paper: [Anchored Correlation Explanation: Topic Modeling with Minimal Domain Knowledge](https://arxiv.org/pdf/1611.10277.pdf)
Implementation: [/gregversteeg/corex_topic](https://github.com/gregversteeg/corex_topic)