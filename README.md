# English NLP experiments

Each notebook runs independently and includes the English inputs, method, saved outputs and interpretation. Open a notebook on GitHub to read the completed experiment.

| Experiment | Notebook | Data or resource |
| --- | --- | --- |
| 1 | [Text preprocessing](01_preprocessing.ipynb) | English stopword dictionary, Porter stemmer and WordNet lemmas |
| 2 | [N-gram language models](02_ngram_models.ipynb) | Short English training and held-out sentences |
| 3 | [POS tagging and named entities](03_pos_and_entities.ipynb) | spaCy English pipeline and a news-style paragraph |
| 4 | [Naïve Bayes classification](04_naive_bayes.ipynb) | NLTK movie reviews with positive and negative labels |
| 5 | [Lexicon sentiment analysis](05_lexicon_sentiment.ipynb) | VADER sentiment dictionary and six short statements |
| 6 | [Word2Vec embeddings](06_word2vec.ipynb) | English Brown corpus |
| 7 | [BERT question answering and classification](07_bert_transfer_learning.ipynb) | Two passage questions and 1,000 sentences from the NLTK subjectivity corpus |
| 8 | [LSTM next-word prediction](08_lstm_next_word.ipynb) | A controlled corpus with four English sentence patterns |

## Run locally

Use Python 3.11. From the repository directory on macOS or Linux, run the following commands.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab
```

Open a notebook with the environment’s Python kernel and choose **Restart Kernel and Run All Cells**. The first run needs internet access to install the spaCy model, retrieve NLTK resources and download the two BERT checkpoints. All training runs on CPU. Experiment 8 uses Keras with the PyTorch backend.
