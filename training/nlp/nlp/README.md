# Natural Language Processing (NLP)

**Author:** Hazem Elshafey | HBE_2206  
**Goal:** Build a progression from text preprocessing and sparse features to sequence models and transformer representations.  
**Status:** TF-IDF sentiment study notebook added; clean-runtime verification pending.

## Learning outcomes
- Explain tokenization, normalization, vocabulary and token IDs.
- Compare Bag of Words, n-grams and TF-IDF.
- Build reproducible text-classification baselines.
- Understand embeddings and contextual representations.
- Evaluate classification with class-wise metrics and error analysis.
- Avoid leakage from vocabulary fitting, duplicates and source overlap.

## Study sequence
1. Text cleaning and normalization (without destroying useful meaning).
2. Tokenization, vocabulary, unknown tokens, padding and truncation.
3. Bag of Words, n-grams and TF-IDF.
4. Naive Bayes, Logistic Regression and linear SVM.
5. Static embeddings and semantic similarity.
6. Contextual embeddings and transformer-based NLP.
7. Classification, NER and task-specific evaluation.

## Practical lab
[TF-IDF sentiment notebook](notebooks/nlp_starter_lab.ipynb) demonstrates train/test splitting, vectorization inside a pipeline, Logistic Regression, a dummy baseline and error review. Its small teaching corpus is for workflow demonstration only, not benchmark claims.

## Project
[Sentiment analysis project brief](project/README.md): compare a classical TF-IDF baseline with a pretrained transformer using a properly licensed dataset and a leakage-aware split.

## Completion checklist
- [ ] Explain preprocessing and vectorization choices.
- [ ] Run notebook in a fresh environment.
- [ ] Complete exercises.
- [ ] Build a project on a larger documented dataset.
- [ ] Report macro-F1, per-class metrics and failure cases.
