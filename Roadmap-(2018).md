Intro
----
At the start of 2018, gensim looks really big and diverse. Gensim became one of the main libraries in the NLP for python. We already have a large number of models, therefore, we want to pay more attention to **quality** (code, documentation) and **performance** (our goal is suitability for real tasks, not "toy demonstration").

Gensim objectives in 2018
-----
1. **Improve quality** (overall)
    - Remove / fix broken (like `summarization` subpackage) and dead stuff (like `examples/dmlcz`)
    - Creating `experimental` subpackage for interesting but not really nice stuff (simple rule: if algorithm can't be applied to large corpora, for example wikipedia or something similar by size **or** non-stable (many suspicious bugs, poor quality) - we should to move it to `experimental` subpackage or remove).
    - [Documentation project](https://github.com/RaRe-Technologies/gensim/projects/4)
        - [WIP] Docstrings for all stuff in gensim 
        - New "beginner tutorial chain" (persistent on site and in repository)
        - User-guides for all stuff (sphinx-gallery)
        - New documentation website
        - [WIP] New structure of documentation 
        
2. **Neural Networks for NLP**

    The topic of neural networks is developing very rapidly in recent times (including for NLP). We would like to implement from there the most useful models (for use in "wild"). Gensim is **gen**eral **sim**ilarity, all the previous time we work with vector representation for words, sentences, texts, etc. But our general target is **well-defined similarity function**. In fact, it is not so important for us to **present the document**, it is important for us to **distance** them. This problem looks like [similarity learning](https://en.wikipedia.org/wiki/Similarity_learning), and we think that neural networks will help us.

    Of course, other options are possible, we are open to discussion. The most important thing is that it can be used in "wild" (we want to be the most useful for our community).

    List of conditions:
      - **Concrete** field of application
      - Keras/PyTorch/something-else 
      - Gensim-style API (streaming support, serialization, etc)
      

    
