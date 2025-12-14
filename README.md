# Speech Recognition Project

This repository contains experiments and notebooks for speech recognition using state-of-the-art models such as HuBERT and Wav2Vec2.

## Contents

- `hubert.ipynb`: Notebook for experimenting with the HuBERT model for speech recognition tasks.
- `wav2vec2.ipynb`: Notebook for experimenting with the Wav2Vec2 model for speech recognition tasks.

## Requirements

- Python 3.7+
- Jupyter Notebook
- PyTorch
- Transformers (Hugging Face)
- torchaudio

You can install the required packages using pip:

```bash
pip install torch torchaudio transformers jupyter
```

## Usage

1. Clone this repository:
   ```bash
   git clone <repo-url>
   cd "Speech Recognition"
   ```
2. Install the requirements (see above).
3. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open either `hubert.ipynb` or `wav2vec2.ipynb` to begin experimenting.

## References

- [HuBERT: Self-Supervised Speech Representation Learning by Masked Prediction of Hidden Units](https://arxiv.org/abs/2106.07447)
- [Wav2Vec 2.0: A Framework for Self-Supervised Learning of Speech Representations](https://arxiv.org/abs/2006.11477)
- [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/index)
