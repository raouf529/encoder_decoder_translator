# English to French Translation: LSTM vs Transformer

A learning project comparing two encoder-decoder translation models built in PyTorch.

## Data
[OPUS-100](https://huggingface.co/datasets/Helsinki-NLP/opus-100) (en-fr): the first 300,000 training pairs, plus the validation and test sets, keeping sentences of up to 50 tokens.

## Models
- 2-layer LSTM encoder-decoder with dot-product attention
- 2-layer transformer with 4 attention heads

Both start from word2vec embeddings trained on the training set and translate with greedy decoding.

## Results

| Model | Validation perplexity | Test perplexity | Test token accuracy | Test BLEU |
|---|---|---|---|---|
| LSTM with attention | 16.5 | 15.3 | 49.1% | 15.25 |
| Transformer | 12.9 | 11.8 | 54.0% | 21.08 |

Lower perplexity and higher BLEU are better. Token accuracy is measured with the correct previous words given to the model.

## Example
`Where are you going?` → `où vas-tu ?` (both models)

## Limitations
Rare words and names often become `<UNK>`, and longer or unusual sentences can go wrong.

## Run it
Open `translater.ipynb` on a GPU runtime (such as Google Colab or Kaggle) and run all cells.

**Stack:** Python, PyTorch, gensim, NLTK, Hugging Face Datasets
