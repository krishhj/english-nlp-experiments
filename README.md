# English NLP experiments

[Open the complete notebook](english_nlp_experiments.ipynb) to read the code, saved outputs and findings for all eight experiments.

1. English preprocessing with tokenization, stopword filtering, Porter stemming and WordNet lemmatization
2. Unigram, bigram and trigram language models
3. Part-of-speech tagging and named entity recognition with spaCy
4. Movie review classification with TF-IDF and multinomial Naïve Bayes
5. Dictionary-based sentiment analysis with VADER
6. Word2Vec embeddings from the Brown corpus
7. BERT for extractive question answering and sentence classification
8. LSTM next-word prediction with Keras

## Clone and run

Clone the repository from any machine with Git.

```sh
git clone https://github.com/krishhj/english-nlp-experiments.git
cd english-nlp-experiments
```

On macOS or Linux, use Python 3.11 to start JupyterLab.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab english_nlp_experiments.ipynb
```

Choose **Restart Kernel and Run All Cells** to reproduce the experiments. Installation and the first run need internet access for dependencies, language resources and model weights. All eight experiments run on CPU.
