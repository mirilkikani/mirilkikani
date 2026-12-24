# Hi, I'm Miril 👋

**Portfolio:** [www.mirilkikani.com](https://www.mirilkikani.com), case studies with real numbers, a SQL console and live data.

M.Sc. Big Data & Business Analytics student at FOM Essen, Germany, with professional experience as a Junior Data Analyst, where I built 5+ Power BI dashboards and cut manual reporting time by about 30%. I'm looking for a working student (Werkstudent) role in data analytics or BI.

🔧 **Tools I work with**
SQL · Python (pandas, NumPy) · DuckDB · dbt · Power BI (DAX, Power Query) · Tableau · Looker Studio · Excel · Power Automate · n8n · Google Gemini API · scikit-learn · spaCy · ChromaDB · sentence-transformers · Streamlit · pytest · GitHub Actions · Playwright · Git
📌 **Featured projects**

| Project | What it shows |
|---|---|
| [NRW Air Quality Monitor: tomorrow's air](https://github.com/mirilkikani/nrw-air-quality) | Python pipeline that forecasts NO2 and PM10 for every hour of tomorrow at 8 stations in NRW. Official data (376,648 measured values since 2024) → DuckDB → dbt → scikit-learn. Average miss on data the model never saw: 7.08 µg/m³ for NO2 vs 11.62 for the simple baseline (39% better), PM10 6.07 vs 8.65 (30% better); 11 dbt tests and 31 pytest tests; bilingual [live site](https://nrw-air-quality.vercel.app) |
| [Ask the rules: RAG assistant with evaluation](https://github.com/mirilkikani/ask-the-rules-rag) | Python RAG assistant over 265 pages of the EU AI Act, GDPR and German DSK guidance; asks in English or German get answers in the same language with page citations. Measured on 80 test questions: correct page in top 5 for 91% (cross-language 12% → 92% after query translation), 80–86% of answers cite the correct page, 10/10 off-topic and attack questions refused, 8/8 hidden prompt-injection attacks resisted; LLM-as-judge evaluation; 30 automated tests; [live demo](https://ask-the-rules.streamlit.app) |
| [Conflict News Radar: NLP risk radar](https://github.com/mirilkikani/conflict-news-radar) | Python NLP pipeline that turns 4,685 public news headlines (GDELT) into a daily risk index per country. Two classifiers tested on 200 headlines I labelled by hand: Gemini zero-shot macro F1 0.77 vs sentence embeddings + Logistic Regression 0.60; spaCy + country list finds countries (80% fully correct in a hand check); honest check against the official GPR Index (no match, explained); 25 automated tests with GitHub Actions; [live dashboard](https://conflict-news-radar.streamlit.app/) |
| [Plant Co. Sales Performance Dashboard](https://github.com/mirilkikani/Plant-Co-PowerBI-Dashboard) | Power BI dashboard on 2,440 sales transactions ($30.08M) across 948 accounts, 915 products and 50 countries; YTD, PYTD and YoY DAX measures and account profitability analysis |
| [Flink Grocery Sales Dashboard](https://github.com/mirilkikani/Flink-Grocery-PowerBI-Dashboard) | Power BI dashboard on 8,523 grocery sales records exploring product, outlet, location and customer-rating trends |
| [Online Retail Customer Analysis](https://github.com/mirilkikani/online-retail-analysis) | SQL (DuckDB) and Python analysis of 776,577 retail transactions (£17.07M, 5,852 customers): seasonality, RFM customer segments and cohort retention |
| [AI Email Triage with n8n and Gemini](https://github.com/mirilkikani/n8n-ai-email-triage) | n8n workflow that classifies support emails with Google Gemini (category, urgency, DE/EN language), logs them to Google Sheets and alerts on urgent complaints; 15/15 correct on a hand-labelled test set, Looker Studio dashboard |

🌍 English (C1) · German (A2, learning B1)

📫 [LinkedIn](https://www.linkedin.com/in/mirilkikani)
