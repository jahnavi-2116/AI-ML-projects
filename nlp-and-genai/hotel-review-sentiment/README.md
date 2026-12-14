# Hotel Review Sentiment Analysis

**Goal:** label hotel reviews as positive, neutral or negative.

**Steps:** cleaned the text (lowercase, punctuation, numbers, stopwords), mapped ratings to sentiment labels, built TF-IDF features and trained Logistic Regression. A Gradio app returns the sentiment of any review typed in.

**Note:** most reviews in this dataset are positive, so the model mostly predicts positive. Next steps are class weighting or resampling, and reporting macro F1 rather than accuracy.
