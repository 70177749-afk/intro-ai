# AI-101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) — Fall 2026  
**Department:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais, AI Architect  

---

## Student Details

| Field | Value |
|---|---|
| **Student Name** | Shahid Rasool |
| **Roll Number** | `70177749` |
| **Section** | `[Section]` *(to be filled)* |
| **GitHub Username** | `70177749-afk` |
| **Repository URL** | https://github.com/70177749-afk/Intro-to-ai |
| **Graded Tasks (1 per pool)** | `[Choose 1 from Pool A, 1 from Pool B, 1 from Pool C — e.g., A1, B1, C3]` |
| **Bonus Tasks (Remaining 6)** | Remaining six tasks across Pools A, B, and C |

---

## Tasks, Notebooks & Reports

| ID | Pool | Task Title | Dataset | Notebook | Report PDF | Status |
|---|---|---|---|---|---|---|
| **A1** | Pool A | Breast Cancer Diagnosis | Breast Cancer Wisconsin (Diagnostic) | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177749_A1_Report.pdf](A1_Breast_Cancer/report/70177749_A1_Report.pdf) | Executed + PDF compiled |
| **A2** | Pool A | Concrete Compressive Strength | UCI Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177749_A2_Report.pdf](A2_Concrete_Strength/report/70177749_A2_Report.pdf) | Executed + PDF compiled |
| **A3** | Pool A | Dry Bean Variety Recognition | UCI Dry Bean Dataset | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70177749_A3_Report.pdf](A3_Dry_Bean/report/70177749_A3_Report.pdf) | Executed + PDF compiled |
| **B1** | Pool B | Fraudulent Job Postings | Real or Fake Job Postings (EMSCAD) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177749_B1_Report.pdf](B1_Fake_Job_Postings/report/70177749_B1_Report.pdf) | Executed + LaTeX source ready (PDF pending compile) |
| **B2** | Pool B | Wine Critic Score Prediction | Wine Reviews (WineEnthusiast) | [B2_notebook.ipynb](B2_Wine_Review_Scores/B2_notebook.ipynb) | [70177749_B2_Report.pdf](B2_Wine_Review_Scores/report/70177749_B2_Report.pdf) | Executed + LaTeX source ready (PDF pending compile) |
| **B3** | Pool B | Clothing Review Star Ratings | Women's E-Commerce Clothing Reviews | [B3_notebook.ipynb](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177749_B3_Report.pdf](B3_Clothing_Review_Ratings/report/70177749_B3_Report.pdf) | Executed + PDF compiled |
| **C1** | Pool C | English → Urdu Translation | OPUS-100 (`en-ur`) | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177749_C1_Report.pdf](C1_English_Urdu_Translation/report/70177749_C1_Report.pdf) | Pending full execution & report |
| **C2** | Pool C | Abstractive News Summarisation | XSum (BBC News) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177749_C2_Report.pdf](C2_News_Summarisation/report/70177749_C2_Report.pdf) | Pending full execution & report |
| **C3** | Pool C | Image Captioning | Flickr8k | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177749_C3_Report.pdf](C3_Image_Captioning/report/70177749_C3_Report.pdf) | Executed + LaTeX source ready (PDF pending compile) |

---

## Repository Structure

```text
AI101-ML-Assignment-Shahid/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
├── A2_Concrete_Strength/
├── A3_Dry_Bean/
├── B1_Fake_Job_Postings/
├── B2_Wine_Review_Scores/
├── B3_Clothing_Review_Ratings/
├── C1_English_Urdu_Translation/
├── C2_News_Summarisation/
└── C3_Image_Captioning/
```

Each task folder follows the standard layout:
- `<TaskID>_notebook.ipynb` — self-contained notebook with EDA, leakage-free pipelines, training/tuning, evaluation, and error analysis.
- `report/70177749_<TaskID>_Report.pdf` & `report/source/<TaskID>_Report.tex` — 2-page IEEE double-column report and LaTeX source.
- `figures/` — saved high-resolution plots used in the notebook and report.
- `data/README.md` — dataset source URL, licence, and download instructions (large raw datasets and checkpoints $>50\text{ MB}$ are excluded from Git via `.gitignore`).

---

## How to Run the Code

1. **Create and activate a Python environment** (Python 3.11+ recommended):
   ```bash
   python -m venv venv
   # Windows PowerShell:
   .\venv\Scripts\Activate.ps1
   # Linux/macOS:
   source venv/bin/activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Download datasets**:
   Follow the instructions in each task's `data/README.md`:
   - **Pool A (`A1`–`A3`):** Loaded via `scikit-learn` or `ucimlrepo` / UCI ML Repository.
   - **Pool B (`B1`–`B3`) & `C3`:** Downloaded via `kagglehub` or Kaggle CLI (`kaggle datasets download ...`).
   - **Pool C (`C1`–`C2`):** Loaded via Hugging Face `datasets` (`Helsinki-NLP/opus-100`, `EdinburghNLP/xsum`).

4. **Execute a notebook from top to bottom**:
   ```bash
   cd A1_Breast_Cancer
   jupyter nbconvert --to notebook --execute --inplace A1_notebook.ipynb
   ```
   *(For Pool C deep models `C1`, `C2`, and `C3`, a GPU runtime such as Google Colab T4 or Kaggle GPU is recommended for faster training.)*

---

## AI Use Disclosure

All generative AI assistance and verification procedures are documented in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and in the `AI Use Disclosure` section of every task report.
