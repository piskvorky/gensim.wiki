Frequently asked questions about using `Word2Vec` and `Doc2Vec` in gensim:

### ___2Vec Non-determinism 

**"I've trained my `Word2Vec`/`Doc2Vec`/etc model repeatedly using the exact same text corpus, but the vectors are different each time. Is there a bug or have I made a mistake?"**

These models use random initialization, then most modes use additional randomization during training. Even when all this randomness comes from a pseudorandom-number-generator that's been seeded to give a reproducible stream of random numbers (which gensim does by default), the usual case of multi-threaded training introduces can further change the exact training-order of text examples, and thus the final model state. (And, in Python 3.x, the hashing of strings is randomized each re-launch of the Python interpreter - changing the iteration ordering of some model dicts, and thus making even the same string-of-random-number-draws pick different words in different launches.)

So, it is to be expected that models vary from run to run, even trained on the same data. There's no single "right place" for any word-vector or doc-vector to wind up: just positions that are at progressively more-useful distances & directions from other vectors co-trained inside the same model. (In general, only vectors that were trained together in an interleaved session of contrasting uses become comparable in their coordinates.) 

Suitable training parameters should yield models that are roughly as useful, from run-to-run, as each other. Testing and evaluation processes should be tolerant of any shifts in vector positions, and of small "jitter" in the overall utility of models, that arises from the inherent algorithm randomness. (If the observed quality from run-to-run varies a lot, there may be other problems: too little data, poorly-tuned parameters, or errors/weaknesses in the evaluation method.)

You can try to force determinism, by using `workers=1` to limit training to a single thread – and, if in Python 3.x, using the `PYTHONHASHSEED` environment variable to disable its usual string hash randomization. But training will be much slower than with more threads. And, you'd be obscuring the inherent randomness/approximateness of the underlying algorithms, in way that might make results more fragile and dependent on the luck of a particular setup.

**"I've used `Doc2Vec` `infer_vector()` on a single text, but the resulting vector is different each time. Is there a bug or have I made a mistake?"**

Inference is just a constrained form of training, and thus the answer above also applies here: it is normal for subsequent runs on the same text to give different results. However, the results from subsequent runs should be of similar quality – and in the specific constrained case of inferring a single text's vector against an otherwise frozen `Doc2Vec` model, that means those resulting vectors should generally be fairly close to one another. 

You may be able to achieve 'tighter' results from `infer_vector()` by supplying a larger-than-default `epochs` parameter. If this does not help, there may be other problems. Your model may be underpowered/overfit, so a text's vector isn't forced to a single place, but could fit equally well many places. The text might be too short, especially after out-of-vocabulary words are ignored. You might be supplying a string, rather than a list-of-tokens, and a plain string will just be seen as a list-of-single-letter tokens (of which very few will be known words). 

(There are potential ways to force determinism, [discussed in issue #447](https://github.com/RaRe-Technologies/gensim/issues/447), but as above, this is not recommended. When such variance from run-to-run is small, that's a good sign and downstream tests should tolerate it. If such variance is large, other issues with model or data quality should be fixed, rather than forcing a superficial stability.)