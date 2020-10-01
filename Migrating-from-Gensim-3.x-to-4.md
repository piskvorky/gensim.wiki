[IN PROGRESS & SUBJECT TO CHANGE UP UNTIL THE OFFICIAL gensim-4.0.0 RELEASE]

# Overview

The `*2Vec`-related classes (`Word2Vec`, `FastText`, & `Doc2Vec`) have undergone significant refactoring before gensim-4.0.0 for clarity, consistency, efficiency & maintainability. 

A key change is the creation of a unified `KeyedVectors` class for working with sets-of-vectors, that's reused for both word-vectors and doc-vectors, both when these are a subcomponent of the full algorithm models (for training) and when they are separate vector-sets (for lighter-weight re-use). Thus, this unified class can sharing the same (& often improved) convenience methods & implementations.

One notable internal implementation change means that performing the usual similarity operations no longer requires the creation of a 2nd full cache of unit-normalized vectors, via the `.init_sims()` method & stored in the `.vectors_norm` property. That involved a noticeable delay on 1st use, much higher memory use, and extra complications when attempting to deploy/share vectors among multiple processes.

A number of errors and inefficiencies in the FastText implementation have been corrected. Model size in memory and when saved to disk will be much smaller, and using `FastText` as if it were `Word2Vec`, by disabling character n-grams (with `max_n=0`), should be as fast & performant as vanilla `Word2Vec`.

# Changes affecting most users

TK - renaming to `vector_size`, `epochs`; `corpus_iterable` instead of `sentences`/`documents`

# Changes affecting some users

TK - renamed internals (no `.vocab`/`index2entity` -> `.key_to_index`, `.index_to_key`) etc

## init_sims

TK - Precomputation, norms. `fill_norms`, `get_normed_vectors`, `get_vector(norm=True)` etc.

# Changes affecting few if any users

TK - re-integration of 'trainables' and 'vocab' subcomponents into main models; get_vecattr/set_vecattr for decorating vocabulary with other values; lockf changes

[Removed gensim.summarization module](https://github.com/RaRe-Technologies/gensim/pull/2958#issuecomment-701467368).
Despite its general-sounding name, the module will not satisfy the majority of use cases in production and is likely to waste people's time.
See [here](https://github.com/RaRe-Technologies/gensim/issues/2592) for more motivation behind this.