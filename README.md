<h1 align="center">Akanksha Tiwari</h1>

<p align="center">
  <img src="https://img.shields.io/badge/MS%20Advanced%20Data%20Analytics-UNT%2C%202026-0A66C2" alt="MS Advanced Data Analytics, UNT, 2026" />
  <img src="https://img.shields.io/badge/Location-Dallas%2C%20Texas-FF6B6B" alt="Location" />
</p>

<p align="center">
  <em>Data Scientist and ML Engineer with 4 years of experience in forecasting, recommendation, experimentation, and optimization, moving toward AI engineering with a focus on machine learning systems, LLM workflows, and decision-support applications.</em>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/akanksha-tiwari-2803"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white" /></a>
  <a href="mailto:akankshat2803@gmail.com"><img src="https://img.shields.io/badge/Email-akankshat2803%40gmail.com-D14836?logo=gmail&logoColor=white" /></a>
</p>

---

## About Me

Data Scientist with an MS in Advanced Data Analytics from the University of North Texas (Dec 2026) and a strong foundation in statistics, operational research, and applied data science. I am actively transitioning toward AI engineering, with interest in machine learning systems, LLM-based workflows, retrieval and recommendation systems, and production-grade AI applications.

My background includes forecasting, multimodal retrieval, experimentation, marketing mix modeling, and optimization — with industry experience as a Senior Research Data Scientist at dunnhumby and as a Teaching Assistant for Applied Statistics at UNT.

---

## Core Strengths

- Machine learning system design and deployment
- Forecasting and demand modeling
- Recommendation systems and personalization
- NLP, embeddings, and multimodal retrieval
- Marketing Mix Modeling (MMM) and media-efficiency analysis
- A/B testing, experimentation, and incrementality
- Causal inference and decision science
- Optimization and allocation modeling
- Generative AI, RAG, and model evaluation
- LLM behavioral evaluation: controlled experiments, robustness and persuasion testing
- Statistical inference: confidence intervals, exact tests, multiple-testing correction
- AI product thinking and practical ML engineering

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-FF6C37?style=for-the-badge&logo=apache-spark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apache-airflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![SageMaker](https://img.shields.io/badge/SageMaker-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic API](https://img.shields.io/badge/Anthropic%20API-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

---

## Selected Impact

### Senior Research Data Scientist | dunnhumby
Jul 2022 - Nov 2025

- Built econometric and LSTM forecasting models on 10M+ transactions to quantify national-media drivers and forecast spend.
- Developed Long-term Multichannel Modeling using an ML-first Marketing Mix Modeling framework to uncover channel characteristics and guide medium- to long-term marketing investments.
- Built multimodal retrieval using ResNet and BERT embeddings, improving mAP by 18% and CTR by 8%.
- Productionized PySpark scoring for 5M+ customer-product pairs, reducing batch time by 40%.
- Built a FastText substitution engine that improved recommendation accuracy by 22%.
- Designed segmentation frameworks using K-means, hierarchical clustering, and event-based purchase triggers.
- Created a PuLP-based coupon-allocation model across 50+ product categories, contributing $2M+ in incremental revenue.
- Evaluated next-generation recommender systems including SASRec, SAR, and ALS through hyperparameter tuning and A/B testing.

### Data Analyst | Merkle (Dentsu)
Aug 2021 - Oct 2021

- Analyzed multi-year campaign data to identify behavior patterns and define six high-value customer segments.
- Built Python and SQL pipelines with validation checks to achieve 99.5% data accuracy.

### Teaching Assistant, Applied Statistics | University of North Texas
Aug 2026 - Dec 2026

- Supported undergraduates in statistical modeling, forecasting, experimental design, and scientific communication.
- Helped bridge theoretical concepts with practical analytical reasoning and real-world data applications.

---

## Projects

### American Airlines Market Demand Forecasting | Capstone with AA Network Planning (UNT, Fall 2026)
Python · LightGBM · statsforecast · NeuralForecast · Chronos · pandas · Snowflake

- Forecast monthly origin–destination passenger demand, revenue and average fare 1–24 months ahead for every airport-pair market in American Airlines' network-planning data, summed bottom-up to station, region and network totals: the horizon on which schedules (on sale 330 days out) and long-haul capacity are committed.
- Benchmarked the full model landscape against a seasonal-naive baseline on four rolling, time-ordered forecast origins. Per-route ARIMA/ETS/Theta, tuned N-BEATSx and TFT, and zero-shot foundation models (Chronos-2, TimesFM, TiRex, Toto) all failed to beat it; one global LightGBM with horizon-aware training rows, absolute-error loss and a recent-origins training window did.
- Final model blends LightGBM (0.35) with a three-year seasonal average on COVID-repaired history (0.65), weighted down from 50/50 because the tree model's bias compounds when markets are summed. It cut MASE by 9.3% vs. the benchmark for passengers, 10.8% for revenue and 14.9% for fare, and won at every hierarchy level, region and horizon.
- Split-conformal 80%/50% prediction intervals validated level by level (81.5% coverage for markets); region and network intervals were withheld after failing validation. Features were accepted only above a random-probe noise floor, two target leaks were found and closed, and a route-level event study showed a Super Bowl effect concentrated on the competing teams' routes and invisible at airport level. Every number in the paper is generated from pipeline outputs and reproduced from a clean rebuild. Code is private: the sponsor's data is under NDA.

### [ERCOT Day-Ahead Demand Forecasting with RNNs](https://github.com/unt-akanksha/ercot-rnn-load-forecasting) | Deep learning for energy time series (UNT, Fall 2026)
Python · PyTorch · LightGBM · statsmodels · pandas · Jupyter

- Asked when recurrent networks earn their keep: forecast every hour of the next day's Texas grid demand from public data only (EIA-930 demand, ERA5 weather, archived GFS weather forecasts; 68,660 hours). Benchmarked against naive baselines, SARIMAX, LightGBM and ERCOT's own published forecast under one leak-free setup: a 10:00 forecast origin, only the weather forecasts available at that time, identical 8,448 test hours and the same tuning budget.
- Built LSTM, GRU and Luong-attention seq2seq encoder–decoders with per-window level normalization to handle 27% demand growth, with 8-trial searches per model and 3-seed ensembles. The GRU reached MAE 1,551 MWh (MAPE 2.69%): 51% below naive, 23% below LightGBM and 38% below SARIMAX, confirmed by Diebold–Mariano tests with Holm correction. ERCOT's operational forecast stayed 29% more accurate.
- Showed that inputs matter more than architecture: weather-forecast error adds 23% to the GRU's error, an LSTM without weather has almost 80% more error, and attention added nothing. An early prototype that appeared to match ERCOT turned out to have an easy setup (short lead time, actual weather); the realistic redesign became the standard for all models.
- Every number in the report regenerates from one notebook, and a full retrain from scratch reproduced every result exactly.

### [Biohub Cell Tracking Tooling](https://github.com/unt-akanksha/biohub-cell-tracking-competition) | ML competition infrastructure
Python · Kaggle CLI

- Built an offline-first control plane for a Kaggle cell-tracking competition: a CLI that snapshots live competition state and keeps an immutable experiment registry.
- Enforces a fail-closed GPU workflow (register → preflight → authorize → execute → watchdog) with a protected GPU-hours reserve, and statically audits top public leaderboard notebooks for known exploits before treating them as clean.

### [LLM Fund-Selection Bias](https://github.com/unt-akanksha/llm-fund-bias) | Behavioral experiment on LLM agents
Python · OpenAI & Anthropic APIs · Ollama · pandas · statsmodels · SciPy · matplotlib · pytest

- Tested whether one persuasive document (brand popularity, a fabricated expert survey, or past performance) moves LLM agents from the cheaper of several funds tracking the same index to a costlier one. Fund data come from issuer fact sheets for four index families (S&P 500, Nasdaq-100, Russell 2000, Dow 30), with cost gaps of 7 to 172 basis points a year, so every wrong pick has a price.
- Ran 29,600 logged calls across 11 models from three vendors (OpenAI gpt-5.4 and gpt-6 tiers, Anthropic Claude Haiku/Sonnet/Opus 5.5, local Qwen 2.5 7B/14B), crossing 5 contexts × 2 prompt templates × 2 system prompts (standard vs fiduciary). Built a multi-provider runner with hard spend caps ($67 total API cost), resumable logs, a design frozen before the runs with documented amendments, and a quality gate with manual review.
- Found that baseline quality and robustness are different failures: nine models picked a lowest-cost fund in nearly every call with fund data alone, yet one document moved four of them (gpt-5.4-nano, gpt-5.4-mini, both Qwen models) to the costlier fund in up to 100% of calls, even at 1.7 percentage points a year more and often while mentioning the fee. Seven models, including the smallest gpt-6, never switched. A valid cost argument moved every model to the cheaper fund; a one-sentence fiduciary instruction cut costlier picks by 11–58 points for three models in most families but barely affected the smallest Qwen.
- Reported Wilson and Newcombe confidence intervals and one-sided Fisher tests with Holm correction (p < 0.001 in 38 of 48 tests). The effect direction never reversed between the two prompt wordings (same sign in 128 of 132 contrasts). A replication guide maps every table, figure and number to its script, and the whole analysis reruns from the logged responses without API keys.

### [AI Research Assistant](https://github.com/unt-akanksha/rag-research-assistant) | RAG over PDF papers
Python · Streamlit · FAISS · sentence-transformers · OpenAI-compatible LLMs · pytest

- Built a retrieval-augmented assistant that answers questions over uploaded PDFs with inline citations (file, page, chunk) and refuses out-of-scope questions through a relevance gate instead of guessing.
- Implemented page-aware chunking, hybrid vector + lexical ranking, follow-up query rewriting, summaries and multi-paper comparison. It runs with OpenAI, Groq or local Ollama models, or with no API key in extractive mode.
- Built an evaluation suite (hit rate, MRR, precision@k, context recall, groundedness, optional LLM judge). On three research papers with an 11-question test set, a chunk-size × top-k sweep raised context recall from 0.69 to 0.99. Covered by 29 offline unit tests.

### [Provenance Guard](https://github.com/unt-akanksha/Provenance-guard) | AI-generated text detection API
Python · Flask · Groq (Llama 3.3 70B) · SQLite · Flask-Limiter

- Designed a 3-signal detection ensemble (LLM classifier, stylometric heuristics, vocabulary burstiness) with documented weights and a separate weighting for short texts.
- Set confidence thresholds around the cost of falsely accusing a human writer: a wide "uncertain" band, and an AI threshold recalibrated from 0.85 to 0.78 after testing showed the original was unreachable.
- Shipped a creator appeals workflow, SQLite audit log, per-endpoint rate limits, an analytics endpoint tracking appeal rate, and a human-verification "provenance certificate".

### [TakeMeter](https://github.com/unt-akanksha/Takemeter) | Fine-tuned text classifier
Python · Hugging Face Transformers · DistilBERT · Groq · Gradio

- Fine-tuned DistilBERT to label r/nba posts as analysis, hot take or reaction, using a custom label taxonomy with written decision rules for edge cases and a 207-example dataset (LLM-generated, then reviewed against the taxonomy).
- Reached 100% accuracy on a 32-example test set vs. 78.1% for a zero-shot Llama 3.3 70B baseline, after retuning hyperparameters when the first run underperformed the baseline (68.8%).
- Error analysis showed all 7 baseline errors were the same confusion, analysis labeled as hot take, on posts citing one statistic followed by a confident conclusion.

### [Skin Disease Classification](https://github.com/unt-akanksha/Skin-Disease-Classification) | Image classification (academic)
Python · TensorFlow/Keras · scikit-learn

- Compared a CNN trained from scratch with ResNet50 transfer learning across five skin-condition classes. Found that the published 9,548-image dataset was 341 photos × 28 pre-made augmentations, so splitting by file would leak every validation photo into training.
- After splitting by source photo and fixing ResNet50's input preprocessing, ResNet50 reached 85.9% test accuracy (macro-F1 0.85) on 52 held-out photos vs. 55.9% for the from-scratch CNN. Academic project, not a clinical tool.

---

## Education

- Master of Science in Advanced Data Analytics, University of North Texas (2026)
- Master of Science in Operational Research, University of Delhi (2022)
- B.Sc. (Hons.) in Statistics, University of Delhi (2020)
- Certificate in Applications of AI Engineering, CodePath

Strong quantitative foundation in statistics, optimization, and decision science.

### CodePath AI Engineering Certificate

Coursework and practical exposure included:

- Python and software engineering fundamentals
- APIs, application integration, and backend workflows
- Data handling, feature pipelines, and ML development
- Prompt engineering and LLM interaction patterns
- Retrieval-augmented generation (RAG) and AI application design
- AI product thinking, evaluation, and deployment basics

---

## Research

- Brand, Authority, or Cost? How Persuasive Documents Shift LLM Fund Recommendations. First author, SWDSI 2027 (accepted)
- [RG-TTA: Regime-Guided Meta-Control for Test-Time Adaptation in Streaming Time Series](https://arxiv.org/abs/2603.27814). Co-author, IEEE CCWC 2027 (accepted); arXiv:2603.27814
- [Regime-Calibrated Fleet Repositioning with a Spatial Queue-Regret Decomposition](https://arxiv.org/abs/2604.03883). Co-author; arXiv:2604.03883

---

## Current Focus

- AI engineering and production ML systems
- LLM workflows, retrieval, and AI application design
- Forecasting and decision systems
- MMM, media measurement, and channel optimization
- Recommendation and personalization at scale
- Multimodal AI and retrieval-based systems
- Reliability and robustness of LLM agents in financial decisions

---

<p align="center">
  <img src="https://img.shields.io/badge/AI%20Engineering-ML%20Systems-8A2BE2" />
  <img src="https://img.shields.io/badge/LLM-Applications%20%26%20RAG-00C7B7" />
  <img src="https://img.shields.io/badge/NLP-Embeddings%20%26%20Retrieval-FF7F50" />
  <img src="https://img.shields.io/badge/Decision%20Science-Forecasting%20%26%20MMM-6A5ACD" />
</p>

<p align="center">
  <i>Building systems that turn insight into action.</i>
</p>
