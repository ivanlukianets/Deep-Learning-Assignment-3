# KSE AI301 Deep Learning: Location NER

Kaggle in-class competition [KSE UA Location Extraction 2026](https://www.kaggle.com/competitions/kse-ua-location-extraction-2026):
extract every location from Ukrainian and Russian Telegram posts, exactly as written in the text.
The metric is micro F1 over sets of normalized location strings.

Kaggle team: "ЛенінськоКомуністичні елементи" · Ivan, Mykola, Taras · **2nd place on the private leaderboard (0.74000)**

| Folder | What | Report |
|---|---|---|
| [`assignment_3/`](assignment_3/) | Assignment #3: recurrent models (RNN, GRU, LSTM, CRF) | [assignment_3/README.md](assignment_3/README.md) |
| [`assignment_4/`](assignment_4/) | Assignment #4: transformer encoders | [assignment_4/README.md](assignment_4/README.md) |
| [`docs/`](docs/) | The two assignment specifications (PDF) | |
| [`wiki/`](wiki/) | Working notes: data findings, gold annotation convention, audits, open questions | |

## How to run
Each notebook runs top to bottom on its own. Notebooks are numbered across both assignments: assignment 4 reuses the
data analysis (01), validation design (02) and RNN models of assignment 3.

- **Colab (GPU):** upload `secrets.env` with `KAGGLE_USERNAME`, `KAGGLE_KEY` and `WANDB_API_KEY` to `/content/`.
  The setup cell loads the keys and downloads the data. Run outputs are saved to the shared Drive folder
  `MyDrive/dl-a3-artifacts`.
- **Locally:** put the competition CSVs into `data/raw/`; outputs go to `artifacts/`. `uv sync` installs the
  environment from `pyproject.toml`.

Data, keys and run outputs are never committed.
