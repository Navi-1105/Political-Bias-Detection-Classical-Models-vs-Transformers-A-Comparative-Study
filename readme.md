## 10. Reproducibility & Environment

### Recommended Environment
```text
python >= 3.9
pip install -r requirements.txt
```

Core libraries used in this project include:
- `scikit-learn` — classical ML baselines  
- `pandas`, `numpy` — preprocessing and analysis  
- `transformers`, `torch` — transformer fine-tuning  
- `tensorflow` (optional) — BiLSTM implementation  
- `lime` — interpretability analysis  

---

### Optional: Docker Support
A Dockerfile can be added to provide full reproducibility and environment isolation.  
This is particularly useful for academic replication, long-term archival, and compute-consistent benchmarking.  
*(Not included by default — but can be generated on request.)*

---

## 11. How to Run (Quickstart)

1. **Install dependencies**
```bash
pip install -r requirements.txt
```

2. **Prepare datasets**
```bash
python src/load_and_prepare_datasets.py
```

3. **Train models**
```bash
python src/train_baseline.py --model logreg
python src/train_transformer.py --model distilbert-base-uncased
```

4. **Evaluate models**
```bash
python src/evaluate.py \
    --model outputs/distilbert/eval_preds.json \
    --gold data/processed/test.csv
```

5. **Explore visual & interpretability analyses**
Open the notebook:
```text
notebooks/01_exploration.ipynb
```

---

## 12. Future Work

- Add additional transformer families (RoBERTa, DeBERTa)
- Domain adaptation experiments on cross-media text sources
- Adversarial robustness evaluation  
- Incorporate fairness metrics (equal opportunity, calibration error)
- Extend datasets to speeches, debates, and social-media posts

---

## 13. Contribution & Citation

Contributions are welcome—please open an issue or submit a pull request.  
For research use, cite this repository along with the original AllSides and MBIC dataset sources.

---

## 14. License
This repository is released under the **MIT License**.  
All datasets retain their respective licenses and usage restrictions.  
See `data/raw/README.md` for attribution details.

---

## 15. Contact

**Navneet Kaur** — [https://github.com/Navi-1105](https://github.com/Navi-1105)  
**Email:** somalnavneetkaur@gmail.com

---
