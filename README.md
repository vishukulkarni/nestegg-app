# 🥚 NestEgg — Streamlit App

Hyper-Secure Micro-Budgeting & Vendor Negotiator  
Powered by **Gemini 2.5 Flash** · Supports all major UK banks (CSV + PDF)

## Run Locally

```bash
git clone https://github.com/yourusername/nestegg-streamlit.git
cd nestegg-streamlit
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# Edit .streamlit/secrets.toml and add your GEMINI_API_KEY
streamlit run app.py
# Opens at http://localhost:8501
```

## Deploy to Streamlit Community Cloud (free)

1. Push this repo to GitHub
2. Go to https://share.streamlit.io → New app
3. Select repo, branch: main, file: app.py
4. Advanced settings → Secrets → add:
   ```
   GEMINI_API_KEY = "your-key-here"
   ```
5. Click Deploy — live in ~2 minutes

## Supported Banks

**CSV (auto-detected):** Barclays, HSBC, Lloyds, Halifax, Bank of Scotland,
NatWest, RBS, Santander, Nationwide, TSB, Co-op, Metro Bank, Virgin Money,
First Direct, Monzo, Starling, Revolut, Chase UK, Tide, Wise, Kroo,
Clydesdale/Yorkshire Bank, Atom Bank

**PDF:** Any UK bank — text-layer and scanned PDFs via Gemini Vision
