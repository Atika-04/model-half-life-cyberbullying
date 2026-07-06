# Model Half-Life: Supplementary Reproducibility Materials

Code accompanying the manuscript **"Model Half-Life: Measuring Temporal Degradation in
Cyberbullying Detection Systems"** (Gupta, Matta, and Pant), submitted to *Frontiers in
Artificial Intelligence*.

This repository contains the code for the supplementary robustness analyses added during
revision (Section 4.8 of the manuscript, Tables 7-13):

- Oversampling strategy ablation (SMOTE vs. Random Oversampling vs. ADASYN)
- Base-rate-controlled linguistic drift decomposition across samplers
- Bootstrap confidence intervals (1,000 resamples) for controlled-F1 estimates
- Calibration analysis (Expected Calibration Error, reliability diagram)
- Qualitative misclassification analysis
- Subgroup fairness analysis by identity-term mention
- Model size / training time / inference latency reporting
- Embedding-based baseline (LSA) and semantic-drift measures (LSA centroid + Word2Vec)

## Reproducing the results

Open `MHL_Supplementary_Analyses.ipynb` in Google Colab (or Jupyter) and run all cells
top to bottom. The notebook downloads the three public datasets directly, so no manual
data download is required:

| Era | Dataset | Rows | Source |
|---|---|---|---|
| 2018 | Davidson et al., Hate Speech and Offensive Language | 24,783 | github.com/t-davidson/hate-speech-and-offensive-language |
| 2020 | Twitter Hate Speech Detection corpus | 31,962 | github.com/dD2405/Twitter_Sentiment_Analysis |
| 2022 | ETHOS Binary Hate Speech Dataset | 998 | github.com/intelligence-csd-auth-gr/Ethos-Hate-Speech-Dataset |

Each notebook section prints the numbers that correspond to a specific table in the
manuscript (mapping given in the notebook's final cell).

## Requirements

See `requirements.txt`. Install locally with:

```bash
pip install -r requirements.txt
```

Google Colab already has most dependencies preinstalled; the notebook's first cell
installs the remaining ones (`imbalanced-learn`, `gensim`, `smart_open`).

## Repository structure

```
.
├── MHL_Supplementary_Analyses.ipynb   # Full reproduction notebook
├── requirements.txt
├── LICENSE
└── README.md
```

## Citation

If you use this code, please cite the manuscript (citation details to be updated upon
publication):

```
Gupta, A., Matta, P., and Pant, B. Model Half-Life: Measuring Temporal Degradation in
Cyberbullying Detection Systems. Frontiers in Artificial Intelligence (in press).
```

## License

Code is released under the MIT License (see `LICENSE`). The three datasets referenced
above retain their own original licenses/terms as specified by their respective
publishers; no dataset files are redistributed in this repository.

## Contact

Corresponding author: atika04591@gmail.com
