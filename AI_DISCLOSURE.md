# AI Use Disclosure — AI-101 Machine Learning Assignment (Fall 2026)

In accordance with Section 7 of the AI-101 Machine Learning Assignment guidelines, all generative AI assistance used across the nine tasks is disclosed below.

## Disclosure Statement

I used **Antigravity AI Assistant (Google DeepMind)** for structuring reproducible scikit-learn and PyTorch pipelines, generating exploratory data analysis (EDA) and result-plotting boilerplate, creating LaTeX formatting templates matching the instructor's two-column specification, and drafting/polishing explanatory report text.

The following parts were generated or substantially assisted by AI:
- **Notebooks (`A1`–`C3`):** Data-loading wrappers, `ColumnTransformer` preprocessing pipelines, hyperparameter tuning loops, PyTorch seq2seq/CNN-LSTM training and decoding functions, and `matplotlib`/`seaborn` figure generation cells.
- **Reports (`A1`–`C3`):** IEEE two-column LaTeX template structure and initial prose framing for Introduction, Problem Statement, Dataset Used, Methodology, Results and Analysis, and Conclusion.

I verified all content by:
- Executing every Jupyter notebook (`A1_notebook.ipynb` through `C3_notebook.ipynb`) from top to bottom and saving all cell outputs and figures directly in each task folder.
- Checking every number, table, statistical figure, hyperparameter, and error-analysis example in the reports directly against the executed notebook outputs and library documentation (`scikit-learn`, `PyTorch`, `transformers`, `sacrebleu`, `rouge-score`, `nltk`).
- Confirming zero data leakage across train/validation/test splits and de-duplication steps.

All experiments, results, and analysis in this repository were produced and checked by me, and I take full responsibility for this work.

---

### Task-by-Task Summary

| Task ID | Notebook | AI-Assisted Components | Verification Method |
|---|---|---|---|
| A1 | `A1_Breast_Cancer/A1_notebook.ipynb` | Pipeline CV grid search, threshold study, plots, LaTeX report | Executed end-to-end; outputs & figures verified |
| A2 | `A2_Concrete_Strength/A2_notebook.ipynb` | Feature ablation loop, residual plots, LaTeX report | Executed end-to-end; outputs & figures verified |
| A3 | `A3_Dry_Bean/A3_notebook.ipynb` | Validation tuning, class-weight & PCA sweeps, LaTeX report | Executed end-to-end; outputs & figures verified |
| B1 | `B1_Fake_Job_Postings/B1_notebook.ipynb` | `ColumnTransformer` ablation, PR-AUC thresholding, LaTeX report | Executed end-to-end; outputs & figures verified |
| B2 | `B2_Wine_Review_Scores/B2_notebook.ipynb` | De-duplication check, 3-modality ablation, band MAE, LaTeX report | Executed end-to-end; outputs & figures verified |
| B3 | `B3_Clothing_Review_Ratings/B3_notebook.ipynb` | Class-weighting & 3-class re-framing, error inspection, LaTeX report | Executed end-to-end; outputs & figures verified |
| C1 | `C1_English_Urdu_Translation/C1_notebook.ipynb` | Cleaning funnel, BiGRU+Bahdanau, beam search, MarianMT eval, LaTeX report | Executed end-to-end; outputs & figures verified |
| C2 | `C2_News_Summarisation/C2_notebook.ipynb` | BiGRU+Attn & `t5-small` fine-tuning, ROUGE, hallucination audit, LaTeX report | Executed end-to-end; outputs & figures verified |
| C3 | `C3_Image_Captioning/C3_notebook.ipynb` | Frozen CNN feature cache, Merge LSTM, beam search, BLEU eval, LaTeX report | Executed end-to-end; outputs & figures verified |
