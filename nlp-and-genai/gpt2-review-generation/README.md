# Fine-Tuning GPT-2 to Generate Hotel Reviews

**Goal:** adapt a pre-trained language model to a specific domain.

**Steps:** loaded preprocessed hotel reviews into a HuggingFace Dataset with an 80/20 split, tokenized them with the GPT-2 tokenizer, fine-tuned GPT-2 with the Trainer API for 3 epochs, saved the model, and generated reviews with a text-generation pipeline. A Gradio app lets you set the prompt, length and temperature.
