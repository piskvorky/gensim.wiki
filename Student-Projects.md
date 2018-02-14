### A list of student projects for a thesis or Google Summer of Code for [Gensim](https://github.com/piskvorky/gensim/), a scientific Python package for efficient, large-scale topic modeling.

Projects on other topics are also possible - for example see shorter descriptions of the latest project ideas at [Ideas&Features page](https://github.com/RaRe-Technologies/gensim/wiki/Ideas-%26-Feature-proposals/).

We offer financial reward as well as technical and academic assistance for completing these projects. Expectations are high though; read [this general summary before applying](https://wiki.python.org/moin/SummerOfCode/Expectations).

**If you'd like to work on any of the topics below, or have your own ideas, get in touch at student-projects@rare-technologies.com.**

---

## Online NNMF

**Background**: 

Non-negative matrix factorization, NNMF [1], is a popular machine learning algorithm, widely used in collaborative filtering and natural language processing. It can be phrased as an online learning algorithm. [2]

While implementations of NNMF in Python exist [3, 4], they only work on small datasets that fit fully into RAM, which is too restrictive for many real-world applications.
You will contribute a scalable implementation of NNMF to the Python data science world. A quality implementation will be widely used in the industry.

RaRe Technologies offers a financial reward as well as technical and academic assistance for completing this project. Please get in touch at student-projects@rare-technologies.com.

**Goals**: 

1. Demonstrate understanding of matrix factorization theory and practice, by describing, implementing and evaluating a scalable version of the NNMF algorithm.

2. Implement streamed NNMF [5] that is capable of online (incremental) updates. Model training must proceed in mini-batches of training samples, in constant memory independent on the full training set size. The implementation must rely on Python's NumPy and SciPy libraries for high performance computing. Optionally also implement a version that can use multiple cores on the same machine.

3. Learn modern, practical distributed project collaboration and engineering tools (git, mailing lists, continuous build, automated testing).

**Deliverables**:

1. Code: a pull request against gensim [6] on github [7]. Gensim is an open-source Python library for Natural Language Processing.  The pull request is expected to contain robust, well-tested and well-documented industry-strength implementation, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

2. Report: timings and accuracy of your NNMF implementation on English Wikipedia and the Lee corpus [8] of human similarity judgements included in gensim. A summary of insights into parameter selection and tuning of your NNMF implementation. You can also evaluate the NNMF factorization quality against other factorization methods, such as SVD and LDA [9] in collaborative filtering settings (optional).

**Resources**: 


[1] [NNMF on Wikipedia](http://en.wikipedia.org/wiki/Non-negative_matrix_factorization)

[2] [Online algorithm](https://en.wikipedia.org/wiki/Online_algorithm)

[3] [Christian Thurau et al. "Python Matrix Factorisation"](http://code.google.com/p/pymf/)

[4] [Sklearn NMF code](https://github.com/scikit-learn/scikit-learn/blob/master/sklearn/decomposition/nmf.py)

[5] [Online NMF on Wikipedia](http://en.wikipedia.org/wiki/Online_NMF)

[6] [Radim Řehůřek and Petr Sojka (2010). Software framework for topic modelling with large corpora. Proc. LREC Workshop on New Challenges for NLP Frameworks](http://www.fi.muni.cz/usr/sojka/papers/lrec2010-rehurek-sojka.pdf)

[7] [Gensim on github](https://github.com/piskvorky/gensim)

[8] Lee, M., Pincombe, B., & Welsh, M. (2005).
An empirical evaluation of models of text document similarity.
Proceedings of the 27th Annual Conference of the Cognitive Science Society

[9] [Hoffman, Blei, Bach: Online Learning for Latent Dirichlet Allocation, NIPS 2010](http://www.cs.princeton.edu/~mdhoffma)

[10] [Wang, Tan,  König, Li. "Efficient Document Clustering via Online Nonnegative Matrix Factorizations." 2011](http://www.cs.cornell.edu/~chenhao/pub/online-NMF.pdf)
 
[11] [Topics extraction with Non-Negative Matrix Factorization in sklearn](http://scikit-learn.org/stable/auto_examples/applications/topics_extraction_with_nmf.html)


[12] [Gensim github issue #132](https://github.com/piskvorky/gensim/issues/132).

##  Explicit Semantic Analysis

**Background**: Explicit Semantic Analysis [1, 2] is a method of unsupervised document analysis using Wikipedia as a resource. It has many applications, for example event classification on Twitter [3].

While implementations of ESA exist in Python [4] and other languages [5], they only work on small datasets that fit fully into RAM, which is too restrictive for many real-world applications.

You will contribute a scalable implementation of ESA to the Python data science world. A quality implementation will be widely used in the industry.

RaRe Technologies offers a financial reward as well as technical and academic assistance for completing this project. Please get in touch at student-projects@rare-technologies.com.

**Goals**:

1. Demonstrate understanding of semantic interpretation theory and practice, by describing, implementing and evaluating a scalable version of the ESA algorithm.

2. Implement streamed ESA that is capable of online (incremental) updates. Model training must proceed in mini-batches of training samples, in constant memory independent on the full training set size. The implementation must rely on Python's NumPy and SciPy libraries for high performance computing. Optionally implement a version that can use multiple cores on the same machine.

3. Learn modern, practical distributed project collaboration and engineering tools (git, mailing lists, continuous build, automated testing).


**Deliverables**

1. Code: a pull request against gensim [6] on github [7]. Gensim is an open-source Python library for Natural Language Processing. The pull request is expected to contain robust, well-tested and well-documented industry-strength implementation, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples.

2. Report: timings and accuracy of your ESA implementation on the Lee corpus [8] of human similarity judgements included in gensim. A summary of insights into parameter selection and tuning of your ESA implementation. You can also evaluate the ESA against other methods of semantic analysis, such as Latent Semantic Analysis [9, 10] in an event classification task (optional).


**Resources**: 

[1] Evgeniy Gabrilovich and Shaul Markovitch
"Wikipedia-based Semantic Interpretation for Natural Language Processing."
Journal of Artificial Intelligence Research, 34:443–498, 2009

[2] [Explicit Semantic Analysis](http://en.wikipedia.org/wiki/Explicit_semantic_analysis).

[3] Musaev, A.; De Wang; Shridhar, S.; Chien-An Lai; Pu, C., "Toward a Real-Time Service for Landslide Detection: Augmented Explicit Semantic Analysis and Clustering Composition Approaches," in Web Services (ICWS), 2015 IEEE International Conference on , vol., no., pp.511-518, June 27 2015-July 2 2015

[4] [Python implementation of ESA](https://github.com/faraday/wikiprep-esa)

[5] [Gabrilovich's page on ESA](http://www.cs.technion.ac.il/~gabr/resources/code/esa/esa.html)

[6] [Radim Řehůřek and Petr Sojka (2010). Software framework for topic modelling with large corpora. Proc. LREC Workshop on New Challenges for NLP Frameworks](http://www.fi.muni.cz/usr/sojka/papers/lrec2010-rehurek-sojka.pdf)

[7] [Gensim on github](https://github.com/piskvorky/gensim)

[8] Lee, M., Pincombe, B., & Welsh, M. (2005).
An empirical evaluation of models of text document similarity.
Proceedings of the 27th Annual Conference of the Cognitive Science Society

[9] ["Latent Semantic Analysis" article on Wikipedia](https://en.wikipedia.org/wiki/Latent_semantic_analysis)

[10] Susan T. Dumais (2005). "Latent Semantic Analysis". Annual Review of Information Science and Technology 38: 188



## Distributed computing

**Background**: Gensim contains distributed implementations of several algorithms. The implementations use [Pyro4](http://pythonhosted.org/Pyro4/) for network communication and are fairly low-level.

**To do**: Investigate + integrate one of the higher level frameworks for distributed computation, so that gensim can plug into them without reinventing the wheel. Implement one of the algorithms in gensim in this framework: for example, adapt the distributed [online Latent Semantic Analysis](http://radimrehurek.com/gensim/models/lsimodel.html) or [online LDA](http://radimrehurek.com/gensim/models/ldamodel.html) that are already in gensim.

The solution **must support online computation** (data coming as a non-repeatable stream of documents); batch processing is not enough.

Integration with a framework that plays well with Python (i.e. avoids [Spark's serialisation](http://www.slideshare.net/wesm/pydata-the-next-generation) ) to disk would be better, so [Ibis](http://www.ibis-project.org/) is a good candidate.

**Resources**: [Ibis](http://www.ibis-project.org/) [Celery](http://www.celeryproject.org/), [Spark](http://spark.apache.org/), [Disco](http://discoproject.org/), [Storm, Samza](http://samza.incubator.apache.org/learn/documentation/0.7.0/comparisons/storm.html). Get in touch on the [mailing list](https://groups.google.com/forum/#!forum/gensim)/[@radimrehurek](https://twitter.com/radimrehurek)/[@ogrisel](https://twitter.com/ogrisel).

## Also see latest project ideas at [Ideas&Features page](https://github.com/RaRe-Technologies/gensim/wiki/Ideas-%26-Feature-proposals/)