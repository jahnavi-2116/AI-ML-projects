# Skin Disease Text Classification with an LSTM

**Goal:** classify short text descriptions into skin disease categories.

**Steps:** loaded text files from class folders into a DataFrame, tokenized and padded them with the Keras tokenizer, encoded labels, and trained a PyTorch LSTM (embedding, stacked LSTM, dropout, fully connected output) for 40 epochs with Adam, using a custom Dataset and DataLoader.

**Status:** the model did not learn on this small dataset (test accuracy stayed near chance). Next steps are more data, class balancing, pretrained embeddings or a GRU.
