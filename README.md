# Indic Review & Sentiment Analyzer

Sentiment analysis for product reviews in Hindi, Tamil, Telugu, Bengali, Marathi and Hinglish.

## Features
- Single-review prediction
- CSV batch analysis
- Aspect-based sentiment
- Model comparison dashboard (React)

## Models
- TF-IDF with Logistic Regression and Naive Bayes
- BiLSTM
- MuRIL (default model, reported macro-F1: 0.932)
- Zero-shot LLM as a reference

## Requirements
- Python 3.11 (64-bit)
- Node.js 20 or later
- A Groq or Gemini API key, or a local Ollama setup

## Setup (Windows PowerShell)

```powershell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
$env:PYTHONUTF8 = '1'
python -m pip install torch==2.5.1 --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
Copy-Item .env.example .env   # then add your API key
```

## Train and evaluate

```powershell
python -m scripts.run_pipeline
```

## Run the app

Backend (from `backend`):

```powershell
python -m uvicorn app.main:app --port 8000
```

Frontend (in a second terminal, from `frontend`):

```powershell
npm.cmd install
npm.cmd run dev
```

Open http://localhost:5173

## Credits
Based on [Brainstorm0/indic-review-analyzer](https://github.com/Brainstorm0/indic-review-analyzer).
