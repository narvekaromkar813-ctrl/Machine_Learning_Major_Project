

Machine Learning Fundamentals mini/major case study (B.Tech CSE Semester III, ITM Skills University).

## What it does
- Analyses the **MovieLens 1M** dataset (`1,000,209` ratings, `6,040` users, `3,883` movies, `18` genres) and quantifies **user-item matrix sparsity (`95.74%`)**.
- Demonstrates **implicit watch-time feedback** via an illustrative completion-ratio example.
- Implements and compares **User-Based Collaborative Filtering**, **Item-Based Collaborative Filtering**, **Genre Content-Based Filtering**, and a **70/30 Hybrid Recommender** inside `OTT_Recommendation_Engine.ipynb`.
- Evaluates all approaches on an 80/20 per-user split using **Precision@10**, **Catalogue Coverage**, and **Intra-List Genre Diversity**, alongside a proposed online **A/B testing plan**, **Cold-Start**, **Echo-Chamber**, and **Privacy** safeguards.
- Deploys an interactive OTT recommendation dashboard (`app.py`) using precomputed artifacts saved in `models/`.

## Project Structure
```text
OTT_Recommendation_Engine/
├── data/
│   ├── ratings.csv
│   ├── movies.csv
│   ├── users.csv
│   ├── ratings.dat
│   ├── movies.dat
│   └── users.dat
├── OTT_Recommendation_Engine.ipynb
├── app.py
├── models/
│   ├── recommender_artifacts.joblib
│   ├── movies_processed.csv
│   ├── users_processed.csv
│   └── evaluation_summary.csv
├── charts/
├── requirements.txt
├── README.md
├── OTT_Recommendation_Engine_Report.pdf
└── OTT_Recommendation_Engine_Presentation.pptx
```

## How to run
1. Install dependencies (if not already installed):
   ```bash
   pip install -r requirements.txt
   ```
2. Run all cells in `OTT_Recommendation_Engine.ipynb` (loads `data/ratings.csv`, `data/movies.csv`, `data/users.csv`, generates `charts/`, and saves artifacts into `models/`):
   ```bash
   jupyter nbconvert --to notebook --execute --inplace OTT_Recommendation_Engine.ipynb
   ```
3. Start the Streamlit OTT dashboard:
   ```bash
   streamlit run app.py
   ```
