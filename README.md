# Social Media Sentiment and Emotion Analysis Using LLMs

**Institution:** BITS Pilani — Work Integrated Learning Programmes (WILP) Division  
**Programme:** M.Tech. in AIML  
**Course:** NLP Applications (`S1-26_AIMLCZG519`)  
**Assignment:** Assignment 1 – PS-2  
**Course LF:** Vasugi I (`vasugii@wilp.bits-pilani.ac.in`)

### Group 184 — Team Members & Work Distribution
| S.No | Name | BITS ID | Contribution |
|---|---|---|---|
| 1 | Devansh Kaushik | `[Insert BITS ID]` | Kaggle dataset selection, EDA, text cleaning & normalization |
| 2 | Sameer Sharma | `[Insert BITS ID]` | Local LLM integration (`Qwen2.5`), prompt engineering, JSON parsing & Challenge Task |
| 3 | Sakshi Priya | `[Insert BITS ID]` | Aggregate analysis, visualizations, linguistic edge-case evaluation & final report |

---

## 1. Project Overview

This is a **single, self-contained Jupyter Notebook** (`Group184_NLP_Assignment1_PS2.ipynb`) that implements an end-to-end LLM-based NLP pipeline on real social media posts about **Southwest Airlines (`@SouthwestAir`)** sourced from the public Kaggle dataset [**Twitter US Airline Sentiment** (`crowdflower/twitter-airline-sentiment`)](https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment).

Everything—EDA, preprocessing, LLM inference, JSON validation, aggregate reporting, visualizations, and the 2-mark Challenge Task—is organized hierarchically inside `Group184_NLP_Assignment1_PS2.ipynb` and runs **portably on standard CPU (no CUDA/GPU or paid API key required)** on any PC or on the **Prayogshala Virtual Lab (VDI)**.

---

## 2. Project Structure

```text
group184_nlp_assignment1_ps2/
├── Group184_NLP_Assignment1_PS2.ipynb   # Single self-contained notebook (all code, outputs & inline charts)
├── requirements.txt                     # Portable CPU-friendly Python dependencies (no CUDA required)
├── .env.example                         # Optional environment variable template for API keys
├── README.md                            # Setup, configuration, and execution instructions
├── data/
│   ├── kaggle_southwest_tweets_raw.csv       # Raw Kaggle input dataset (120 real Southwest Airlines tweets)
│   └── kaggle_southwest_tweets_cleaned.csv   # Cleaned & deduplicated dataset (117 unique tweets)
└── outputs/
    ├── analysis_results.json            # Machine-readable JSON output for all 117 tweets
    ├── analysis_results_full.csv        # Combined dataset + LLM predictions
    ├── prompt_and_response_traces.json  # Exact prompts and raw LLM responses
    ├── challenge_task_result.json       # Structured JSON + prompt/response for the Challenge Task
    ├── aggregate_report.json            # Aggregate percentages, recurring concerns, emerging themes
    └── charts/
        ├── eda_raw_data_overview.png
        ├── confusion_matrix_kaggle_check.png
        ├── sentiment_distribution.png
        ├── emotion_distribution.png
        ├── topic_theme_distribution.png
        └── emerging_themes_and_confidence.png
```

---

## 3. Installation & Setup

### Prerequisites
- Python **3.10+** (standard CPU environment on Windows, Linux, or Prayogshala VDI — no GPU/CUDA required)

### Install Dependencies

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Linux / Prayogshala Virtual Lab (Bash):**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## 4. Configuring Environment Variables / API Keys

API keys are **never hardcoded**. All configuration is read via environment variables (or a local `.env` file loaded via `python-dotenv`).

### Option A: Default Local CPU LLM (No API Key Needed — Recommended for Any PC / VDI)
No `.env` setup is required. By default:
- `LLM_BACKEND=local`
- `HF_MODEL_ID=Qwen/Qwen2.5-0.5B-Instruct` (lightweight and portable on CPU; `Qwen/Qwen2.5-1.5B-Instruct` is used for the single Challenge Task post)

### Option B: Optional External LLM API (OpenAI / Groq)
Copy `.env.example` to `.env` (or export variables in your shell) and never commit real keys:

```bash
export LLM_BACKEND="openai"
export OPENAI_API_KEY="sk-your-key-here"
export LLM_MODEL="gpt-4o-mini"
```

---

## 5. How to Execute

Launch Jupyter Notebook and run `Group184_NLP_Assignment1_PS2.ipynb` from top to bottom (**Kernel → Restart & Run All**):

```bash
jupyter notebook Group184_NLP_Assignment1_PS2.ipynb
```

- By default, `RECOMPUTE_ALL_POSTS = False` and `RECOMPUTE_CHALLENGE = False` load the saved LLM outputs in `outputs/` so the notebook executes in seconds with all tables and charts rendered live.
- Set `RECOMPUTE_ALL_POSTS = True` or `RECOMPUTE_CHALLENGE = True` inside Sections 6 and 8 to re-run live LLM inference from scratch.

---

## 6. Prayogshala Virtual Lab Submission Checklist

1. Upload this folder to your **Prayogshala Virtual Lab** workspace and run `Group184_NLP_Assignment1_PS2.ipynb`.
2. Fill in the BITS IDs for Devansh Kaushik, Sameer Sharma, and Sakshi Priya in the notebook cover cell and `README.md`.
3. Capture a screenshot of the **Prayogshala Virtual Lab portal displaying your student credentials**, save it as `outputs/prayogshala_proof.png`, and include it in the cover section of the notebook.
