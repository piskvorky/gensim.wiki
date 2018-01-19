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
