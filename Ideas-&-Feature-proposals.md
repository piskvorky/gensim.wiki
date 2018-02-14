A list of ideas for new functionality and projects in [Gensim, topic modelling for humans](https://github.com/piskvorky/gensim/), a scientific Python package for efficient, large-scale topic modeling.

This page contains an initial short description of a project. For longer, more academic descriptions of projects see our [Student Projects](https://github.com/RaRe-Technologies/gensim/wiki/Student-Projects) page. However, any of the projects below is fit for an Incubator project or for Google Summer of Code. We just didn't have the time yet to expand its description into a longer one.

Gensim's design philosophy builds on **data streaming** to process very large datasets (larger than RAM; potentially infinite). Data points are processed one at a time, in constant RAM.

This places stringent requirements on the internal algorithms used (online learning, single pass methods) as well as their implementation, to achieve top performance and robustness.

If you'd like to work on any of the topics below, or have your own ideas, get in touch on the [gensim mailing list](https://groups.google.com/forum/#!forum/gensim).

---

## Sanity checks

**Background**: Gensim newbs sometimes mistakenly pass documents where a whole corpus is assumed. Or pass strings where a list of tokens is assumed etc.

This results in runtime errors, which confuses novices. Even worse, where gensim expects a sequence (~list of tokens) and user passes a string, there is no error (string is also an iterable!) but the individual string letters are silently treated as whole tokens, leading to unexpected results...

**To do**: Collect/survey common newbie errors and then implement sanity checks that catch them early. This could be a method/set of methods that accept an object and check whether it's really a streamed corpus, whether it's empty, contains strange ids, ids in right order, strange feature weights... In case there's anything fishy, log a warning.

**Resources**: `utils.is_corpus()` checks whether the input is a corpus, without destroying the data, in case the content is streamed and non-repeatable. Can serve as a starting point template.


## Documentation Tooling

**Difficulty:**  Medium; requires excellent UX skills and native English

**Background:** We already have a large number of models, therefore, we want to pay more attention to the model quality (documentation and model discovery being the main thing here). If we have a great model users don't know how (or when) to use - they won't use it! For this reason, we want to significantly improve our documentation.

**To do:**
  - [already underway, WIP] Consistent docstrings for all methods and classes in Gensim
  - An updated new "beginner tutorial chain": an API-centric walk through the Gensim terminology, design   choices, ways of doing things the Gensim way, best practices, FAQ
  - Use-case-centric User-guides for major models and use-case pipelines (sphinx-gallery), focusing on how to  solve concrete popular task X
  - A New slick project website: the current website https://radimrehurek.com/gensim/ is very popular in terms of visitors, but looks embarrassingly dated.
  - Improved UX: analysis of visitor flow, minimizing clicks for common documentation patterns, a logical structure for all documentation, intuitive navigation, improving information discovery for the different types of visitor types (newbies, API docs, use-case docs, power users…)


**Resources:**
  - [Numpy docstring style](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt)
  - [Numpy docstring style from sphinx](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html)
  - [Sphinx-Gallery](https://github.com/sphinx-gallery/sphinx-gallery)
  - [Gensim documentation project](https://github.com/RaRe-Technologies/gensim/projects/4)
  - [Daniele Procida: "How documentation works, and how to make it work for your project", video, PyCon 2017](https://www.youtube.com/watch?v=azf6yzuJt54&feature=youtu.be&list=PLBQrpodM6rL-LDUw_gTZKhpYOidQXJNQe)
  - [Daniele Procida: "What nobody tells you about documentation", blogpost](https://www.divio.com/en/blog/documentation/)


## SparseTools package

See https://github.com/scikit-learn/scikit-learn/issues/6186

A package for working with sparse matrices, built on top of scipy, optimized with Cython, memory-efficient and fast. An improvement and replacement on recently deprecated scipy's sparsetools package.

Should also include faster (Cythonized) transformations between the "gensim streamed corpus" and various formats (scipy.sparse, numpy...). Similar to matutils (https://radimrehurek.com/gensim/matutils.html#gensim.matutils.corpus2csc )


# Word sense embedding

A sense embedding is able to learn multiple representations per word capturing different word meanings. 

Integrate one of existing word sense embeddings into gensim. Adagram is the best one currently.

Low priority as rarely appears in production.

Consider:

[Adagram](https://github.com/sbos/AdaGram.jl)

[Sensegram](https://github.com/tudarmstadt-lt/sensegram) 
 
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