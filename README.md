# AI/ML Projects

Hands-on machine learning, NLP, generative AI and computer vision projects from my AI/ML Management Internship at Brilliance Strategies LLC (2025). Each folder has a notebook and a short write-up. Most projects end with an interactive Gradio app.

| Area | Project | Methods |
|---|---|---|
| Machine learning | [Credit card fraud anomaly detection](machine-learning/credit-card-anomaly-detection) | Scaling, EDA, K-Means, hierarchical clustering, Isolation Forest, Z-score, PCA |
| Machine learning | [Customer segmentation](machine-learning/customer-segmentation) | EDA, K-Means, agglomerative clustering, Gradio app |
| Machine learning | [Market basket analysis](machine-learning/market-basket-analysis) | Apriori, association rules (support, confidence, lift), Gradio app |
| NLP | [Hotel review sentiment](nlp-and-genai/hotel-review-sentiment) | Text cleaning, TF-IDF, Logistic Regression, Gradio app |
| Generative AI | [GPT-2 review generation](nlp-and-genai/gpt2-review-generation) | HuggingFace Transformers, GPT-2 fine-tuning with Trainer, Gradio app |
| Deep learning | [Skin disease text classification](nlp-and-genai/skin-disease-text-lstm) | Keras tokenizer, PyTorch LSTM, DataLoader |
| Generative AI | [Vector search with ChromaDB](nlp-and-genai/rag-vector-search) | Sentence-transformers embeddings, ChromaDB, PDF text extraction with PyMuPDF |
| Generative AI | [Multi-agent RAG](nlp-and-genai/multi-agent-rag) | LangChain, Chroma retriever, Flan-T5, research, planner and writer agents, Gradio app |
| Computer vision | [OpenCV preprocessing](computer-vision/opencv-preprocessing) | Resizing, grayscale, blur, thresholding, Canny edges, erosion and dilation |
| Computer vision | [AKAZE image matching](computer-vision/akaze-image-matching) | AKAZE keypoints, brute-force Hamming matching, Gradio app |

Healthcare projects from my M.S. have their own repositories:
- [Parkinson's disease MRI classification](https://github.com/jahnavi-2116/parkinsons-mri-classification)
- [Chronic kidney disease prediction](https://github.com/jahnavi-2116/chronic-kidney-disease-prediction)

## Run a notebook
Each notebook was built in Google Colab. Open it in Colab, upload the dataset named in its folder's README, and run the cells in order. Datasets are not stored in this repository.

## Tools
Python, Pandas, NumPy, scikit-learn, SciPy, mlxtend, NLTK, TensorFlow/Keras, PyTorch, HuggingFace Transformers, LangChain, ChromaDB, sentence-transformers, OpenCV, Gradio, Matplotlib, Seaborn
