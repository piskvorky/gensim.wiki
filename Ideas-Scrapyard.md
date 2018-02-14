This page created only as "history artifact", contains many ideas that non-relevant now.


##  Supervised Latent Dirichlet Allocation

**Note**: Consider integration with existing [Python sLDA](https://github.com/Savvysherpa/slda)

**Background**: Supervised Latent Dirichlet Allocation (sLDA) [1] is a Natural Language Processing method based on Latent Dirichlet Allocation (LDA) [2]. It is used in predicting the number of "Likes" for a post or the number of stars in a movie review.

In the vanilla LDA we treat the topic proportions for a text document as a draw from a Dirichlet distribution. We obtain the words in the document by repeatedly choosing a topic assignment from those proportions, then drawing a word from the corresponding topic. In Supervised Latent Dirichlet Allocation (sLDA), we add our target variable to the LDA model. For example, the number of stars assigned in a movie review or number of "Likes" of a post.

While academic implementations of sLDA exist in C++ and R [3, 4], there is no Python implementation available. You will contribute a scalable implementation of sLDA to the Python data science world. A quality implementation will be widely used in the industry.

RaRe Technologies offers a financial reward as well as technical and academic assistance for completing this project.  Please get in touch at student-projects@rare-technologies.com.

**Goals**

1. Demonstrate understanding of topic modeling theory and practice by describing, implementing and evaluating sLDA.

2. Implement a streamed sLDA that is capable of online (incremental) updates.  Processing must be done in mini-batches of training samples, in constant memory independent on the full training set size. The implementation must rely on Python's NumPy and SciPy libraries for high performance computing. Optionally implement a version that can use multiple cores on the same machine.

3. Learn modern, practical distributed project collaboration and engineering tools (git, mailing lists, continuous build, automated testing).

**Deliverables**

1. Code: a pull request against gensim [5, 6] on github. [7] Gensim is an open-source Python library for Natural Language Processing. The pull request is expected to contain robust, well-tested and well-documented industry-strength implementation, not flimsy academic code. Check corner cases, summarize insights into documentation tips and examples. 

2. Report: timings, memory use and accuracy of your sLDA implementation on the Cornell Movie Review Corpus [8] following the same methodology as in [1]. A summary of insights into parameter selection and tuning of sLDA.

**Resources**:

[1] [Mcauliffe, Jon D., and David M. Blei. "Supervised topic models." Advances in neural information processing systems. 2008](http://www.cs.cmu.edu/~chongw/slda/).

[2] [Blei, David M.; Ng, Andrew Y.; Jordan, Michael I (January 2003). Lafferty, John, ed. "Latent Dirichlet allocation". Journal of Machine Learning Research 3 (4–5): pp. 993–1022](http://jmlr.csail.mit.edu/papers/v3/blei03a.html)

[3] [sLDA implementation in C++](http://www.cs.cmu.edu/~chongw/slda/)

[4] [Implementation of sLDA in R](https://cran.r-project.org/web/packages/lda/)

[5] [Radim Řehůřek and Petr Sojka (2010). Software framework for topic modelling with large corpora. Proc. LREC Workshop on New Challenges for NLP Frameworks](http://www.fi.muni.cz/usr/sojka/papers/lrec2010-rehurek-sojka.pdf)

[6] [Gensim github issue #121](https://github.com/piskvorky/gensim/issues/121).

[7] [Gensim on github](https://github.com/piskvorky/gensim)

[8] [Movie Review Dataset from Cornell NLP group](http://www.cs.cornell.edu/people/pabo/movie-review-data/)

[9] [Ramage, Daniel, et al. "Labeled LDA: A supervised topic model for credit attribution in multi-labeled corpora." Proceedings of the 2009 Conference on Empirical Methods in Natural Language Processing: Volume 1-Volume 1. Association for Computational Linguistics, 2009](http://aclweb.org/anthology//D/D09/D09-1026.pdf).

[10] [Labelled LDA in Python](https://shuyo.wordpress.com/2013/07/24/python-implementation-of-labeled-lda-ramage-emnlp2009/)

[11] [Jagarlamudi, Jagadeesh, Hal Daumé III, and Raghavendra Udupa. "Incorporating lexical priors into topic models." Proceedings of the 13th Conference of the European Chapter of the Association for Computational Linguistics. Association for Computational Linguistics, 2012 ](http://anthology.aclweb.org/P/P15/P15-1008.pdf) 


