# NLP — Exercises

Use the [TF-IDF sentiment lab](../notebooks/nlp_starter_lab.ipynb).

## Concepts
1. Compare tokenization, stemming and lemmatization.
2. What information is lost when text is lowercased or punctuation is removed?
3. Explain vocabulary, out-of-vocabulary tokens, padding and truncation.
4. Compare Bag of Words, n-grams and TF-IDF.
5. Why must the vectorizer be fitted only on training text?
6. Compare sparse TF-IDF vectors with dense contextual embeddings.
7. Explain why accuracy may be misleading for imbalanced sentiment classes.

## Practical work
1. Compare unigram TF-IDF with unigram + bigram TF-IDF.
2. Compare Logistic Regression and Multinomial Naive Bayes.
3. Add macro-F1 and plot a confusion matrix.
4. Inspect errors involving negation, sarcasm or mixed sentiment.
5. Deduplicate a real corpus before splitting.
6. Compare random split with author/source/time-based split where metadata allows.

## Submission
- [ ] Document dataset source and license.
- [ ] Record preprocessing and split strategy.
- [ ] Include a majority-class baseline.
- [ ] Report per-class precision/recall and macro-F1.
- [ ] Explain at least five failure examples.
