# Consistency-Constrained Hierarchical Text Classification

Reproducible implementation and raw results for the paper

**Beyond Predefined Trees: Consistency-Constrained Multi-Level Classification and the Measured Limits of Adaptive Hierarchy Discovery**

The pipeline classifies documents into a three-level label hierarchy with one linear classifier per level and decodes the levels jointly, restricted to the label paths observed in the training data. Each component to which hierarchy-agnostic methods usually attribute their benefit is evaluated separately: consistency-constrained decoding, clustering-based structure discovery, confidence calibration and the detection of categories unseen in training.

## Main results (five seeds, product-disjoint split)

| Finding | Result |
|---|---|
| Consistency-constrained decoding vs. independent per-level prediction | hierarchical F1 63.80 → 67.79; invalid paths 25.80% → 0.00% |
| Removing structure discovery, TF-IDF/SVD representation | −0.01 points (p = 0.49) |
| Removing structure discovery, all-mpnet-base-v2 encoder | −2.38 points (p = 3.5 × 10⁻⁶) |
| Appending the all-mpnet-base-v2 embedding without clustering | 73.19 vs. 70.18 for the full framework |
| Recovery of the level-1 taxonomy (ARI), TF-IDF/SVD / all-mpnet-base-v2 | 0.067 / 0.397 (permutation null < 0.002; oracle 0.426 / 0.603) |
| Unseen-category detection, ROC AUC, TF-IDF/SVD / all-mpnet-base-v2 | 0.514 / 0.635 (detection at the operating threshold 0.0% / 3.0%) |

## Repository contents

```text
HTC_v2_colab.ipynb                 Main pipeline (Google Colab): baselines, proposed framework,
                                   ablations, hierarchy recovery, unseen categories, split comparison
HTC_v2_local.ipynb                 Same pipeline for a local Python environment
HTC_v3_encoders_recovery.ipynb     Hierarchy recovery with permutation nulls and oracle-centroid
                                   references; ablation and unseen-category tests with frozen
                                   pretrained sentence encoders (all-mpnet-base-v2, all-MiniLM-L6-v2)
Outputs/
  Figures/                         All figures (PDF and PNG), generated from the raw files
  Tables/                          Tables 1–10 (CSV and Markdown), generated from the raw files
  Others/                          Raw per-seed results (JSON), configuration, environment,
                                   label paths, reference edges, withheld categories,
                                   manuscript_values.txt (every value reported in the
                                   manuscript tables, keyed by table, level and statistic)
```

## Data

The experiments use the public *Hierarchical Text Classification* dataset of Amazon product reviews by Y. Kashnitsky (Kaggle: `kashnitsky/hierarchical-text-classification`), files `train_40k.csv` and `val_10k.csv`. Only the review body is used. The data are not redistributed here; place the two CSV files in the folder set at the top of each notebook.

## Reproducing the results

1. Run `HTC_v2_colab.ipynb` (or `HTC_v2_local.ipynb`) to regenerate Tables 1–8 and the figures. It runs on CPU.
2. Run `HTC_v3_encoders_recovery.ipynb` on a GPU runtime to regenerate Tables 9 and 10. The GPU is used only to compute the sentence embeddings, which are cached; the classifiers and clustering run on CPU.

All randomness is controlled by the seeds 0–4. Every figure and table is generated from the raw JSON files in `Outputs/Others/`, so no reported value is entered by hand.

## Citation

If you use this code, please cite the accompanying paper.

## License

MIT License
