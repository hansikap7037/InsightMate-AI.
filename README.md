# InsightMate AI — Your Human-Centered AI Data Analyst

> **Tagline:** Turning Raw Data Into Meaningful Decisions.

InsightMate AI is a full-stack Python & Streamlit analytics web application that allows users to upload CSV and Excel datasets, clean messy records safely, run genuine statistical and anomaly analyses, visualize trends interactively, ask natural-language questions grounded in real calculations, and export downloadable PDF reports.

## Key Features
- **Secure User Accounts:** Registration, login, bcrypt password hashing, session management, and strict per-user data isolation.
- **Dataset Ingestion & Validation:** Supports `.csv`, `.xlsx`, and `.xls` with encoding detection, empty-file rejection, size validation, and column profiling.
- **Data Cleaning Studio:** Non-destructive cleaning (original file always preserved) with duplicate removal, missing-value imputation (`mean`, `median`, `mode`, `zero`, `constant`), row/column dropping, type conversion, renaming, text formatting, before/after comparison, and persistent audit logs.
- **Automated Analytics Engine:** Descriptive statistics (mean, median, mode, std, variance, quartiles, IQR, skewness), Pearson correlations, Scikit-learn `IsolationForest` + IQR anomaly detection, and smart Plotly visualizations.
- **Tool-Using AI Data Assistant:** Answers natural-language questions using controlled Python analysis tools (no fabricated numbers), adapts explanations to `General Analysis`, `Student`, `Small Business`, or `Researcher` contexts, and falls back gracefully without an external API key.
- **Persistent SQLite Storage & PDF Reports:** Saves datasets, cleaning logs, analysis snapshots, chat history, and multi-section ReportLab PDF reports across restarts.

## Quick Setup & Launch

1. **Activate virtual environment & install dependencies:**
   ```powershell
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
2. **Optional environment configuration:**
   Copy `.env.example` to `.env` and add `OPENAI_API_KEY` or `GEMINI_API_KEY` if you want external LLM phrasing (optional; built-in rule-based analyst works offline).
3. **Run the application:**
   ```powershell
   .\.venv\Scripts\streamlit.exe run app.py
   ```
4. **Run the automated test suite:**
   ```powershell
   .\.venv\Scripts\pytest.exe -v
   ```
