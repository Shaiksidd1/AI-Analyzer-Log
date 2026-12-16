# AI-Analyzer-Log

A Python toolkit for log parsing and sequence-based anomaly detection using deep-learning models.

**Maintainer:** EHTISHAM SIDDIQUI  
**Repository:** https://github.com/Shaiksidd1/AI-Analyzer-Log  
**License:** GNU General Public License v3.0 (GPL-3.0)

This repository contains a modified distribution of an existing open-source log-anomaly-detection project. It is maintained separately under the repository above. The original GPL-3.0 license is retained; see [LICENSE](LICENSE) for the complete terms.

## Overview

The toolkit provides:

1. **Log parsing:** Structures unstructured log messages using [Drain3](https://github.com/IBM/Drain3).
2. **Model training:** Trains LSTM-based models to learn sequences of log events.
3. **Anomaly detection:** Uses the trained model to identify unexpected log-event sequences.

The implementation includes DeepLog- and LogAnomaly-style models. For background, see the [DeepLog paper](https://www.cs.utah.edu/~lifeifei/papers/deeplog.pdf) and the [LogAnomaly paper](https://www.ijcai.org/proceedings/2019/0658.pdf).

## Project structure

```text
AI-Analyzer-Log/
├── ailoganalyzer/
│   ├── dataset/
│   │   ├── dataset.py
│   │   ├── dbm_vec.py
│   │   ├── template_miner.py
│   │   └── utils_semantic_vec.py
│   └── model/
│       └── LSTM.py
├── LICENSE
├── README.md
└── requirements.txt
```

## Installation

Use Python in a virtual environment, then install the listed dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

The current source also imports `torch`, `numpy`, and `tqdm`. If they are not installed in your environment, install them with:

```powershell
pip install torch numpy tqdm
```

For GPU training, install a PyTorch build compatible with your CUDA version by following the [official PyTorch installation instructions](https://pytorch.org/get-started/locally/).

## Semantic vectors (LogAnomaly)

LogAnomaly uses 300-dimensional word vectors. Download the English FastText vectors:

```bash
wget https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.en.300.vec.gz
gunzip cc.en.300.vec.gz
```

Create the local vector database:

```python
from ailoganalyzer.dataset.dbm_vec import install_vectors

install_vectors("cc.en.300.vec", "en_vec")
```

Keep the generated `en_vec` database locally; it is not included in this repository.

## Quick start

The following example illustrates the training flow. Replace the log-file path with the path to your own dataset.

```python
from torch.utils.data import DataLoader
import lightning as L

from ailoganalyzer.dataset import LogFileDataset
from ailoganalyzer.model import DeepLog, LogAnomaly

log_file = "path/to/your/logfile.log"

dataset = LogFileDataset(
    log_file,
    semantic_vector="en_vec",
    seq_label=True,
)

train_dataloader = DataLoader(dataset, batch_size=100)

model = LogAnomaly(
    dataset.get_num_classes(),
    optimizer_fun="adam",
)

trainer = L.Trainer(max_epochs=100)
trainer.fit(model=model, train_dataloaders=train_dataloader)
```

For DeepLog, use `DeepLog(dataset.get_num_classes(), optimizer_fun="adam")`. Review the model and dataset interfaces before using this example in a production pipeline.

## Notes

- The source package is named `ailoganalyzer`; the GitHub repository is named `AI-Analyzer-Log`.
- The semantic-vector workflow requires the external FastText vector file and the spaCy English model.
- Validate model behavior and data preprocessing with your own log format before relying on anomaly predictions.

## License

This project is distributed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for the complete license text.
