# NewsBot Intelligence System
### ITAI 2373 – NLP Final Project
**Team MAEL**

## Project Overview

For our Final project, we developed a NewsBot Intelligence System 2.0 that uses Natural Language Processing (NLP) and machine learning to analyze news articles.

Our Newsbot 2.0 is based on Team MAEL's midterm project Newsbot 1.0

Our goal was to combine the NLP techniques we learned in class into one working system. NewsBot 2.0 can automatically classify news articles, analyze sentiment, identify named entities, and examine grammatical patterns. 

Later on, NewsBot 2.0 builds on the team's midterm foundation (TF-IDF classification, VADER, and spaCy) by adding topic modeling, summarization, semantic retrieval, multilingual translation, conversational queries, and automated testing across four modules which are Content Analysis, Language Understanding, Multilingual Intelligence and Conversational Interface & Outputs.

Content Analysis
- Classification: TF-IDF (up to 5,000 features, unigrams/bigrams) with Logistic Regression tuned via 3-fold grid search to predict categories, confidence scores, and top candidates.
- Sentiment & Entities: VADER for positive, negative, or neutral sentiment; spaCy for people, organizations, locations, dates, and monetary values (noting co-occurrence indicates potential links rather than proven relationships).
- Topic Modeling & Trends: LDA and NMF topic discovery explored via an interactive Plotly tool, alongside a limited BBC RSS sample (119 snippets across 34 dates, with 6 dates having enough volume to chart) that is too small/uneven to establish long-term trends.

Language Understanding
- Summarization: Extractive and transformer-based summaries; grounding with source context retained 5/5 checked facts vs. 3/5 without grounding.
- Semantic Retrieval: Sentence-transformer embeddings (with a TF-IDF fallback) and query expansion (e.g., car → automobile, vehicle), which shifted result rankings without establishing improved relevance.

Multilingual Intelligence
- Uses langdetect to identify input language and Helsinki-NLP models to translate Spanish and French into English, tested on short linked paraphrases.

Conversational Interface & Outputs
- Supports category/sentiment filtering, search, summarization, follow-up references (e.g., "summarize the second one"), pagination, and CSV/HTML report exports, while rejecting date filters on the undated BBC dataset.

Data, Evaluation & Next Steps
The primary dataset consists of 1,440 BBC News articles evenly spread across five categories (business, entertainment, politics, sport, tech) with a clean, stratified 80/20 train/test split and no missing or duplicate text in the prepared data.

- Evaluation Results: Achieved 96.18% accuracy (277/288 held-out articles), 96.06% macro F1, and passed 22/22 automated functional checks in Google Colab.
- Applications & Future Work: Useful for media monitoring and research/business topic discovery, with planned improvements including human evaluation, dated search support, and stronger relation extraction.

This system could be useful for news organizations and businesses that need to process large amounts of news content.

Part 1: Setup Instructions (NewsBot Intelligence System 2.0)
1. Environment & Runtime

- Platform: Google Colab (recommended) or local Jupyter Notebook / Python 3.10+ environment.
- Hardware: Standard CPU works for TF-IDF, Logistic Regression, LDA/NMF, VADER, and spaCy; a T4 GPU in Colab is recommended for faster transformer summarization (DistilBART) and neural translation (OPUS-MT).
- Storage (Optional): Mount Google Drive if persisting datasets, model caches, or exported evaluation artifacts across sessions.

2. Install Dependencies
Run the following in your setup cell to install required NLP, retrieval, visualization, and RSS libraries:

pip install -q scikit-learn pandas numpy plotly spacy nltk vaderSentiment \
    transformers sentence-transformers feedparser langdetect

Download the required spaCy and NLTK resources:

import nltk
nltk.download('vader_lexicon')
nltk.download('punkt')
nltk.download('stopwords')

python -m spacy download en_core_web_sm

3. Dataset & Model Configuration
- BBC News Dataset: Place BBC News Train.csv (and the held-out test split) in your working directory or mounted Google Drive path.
- Pretrained Models (Optional / Graceful Fallback):
  1. Embeddings: sentence-transformers (automatically falls back to TF-IDF if unavailable).
  2. Summarization: sshleifer/distilbart-cnn-12-6 (falls back to extractive summarization if offline).
  3. Translation: Helsinki-NLP OPUS-MT (es-en, fr-en) for Spanish/French translation (gated so downstream multilingual analysis is skipped if translation fails).
- Live RSS Feeds: Requires outbound internet access to fetch official BBC RSS XML feeds; offline runs safely skip or use fixture tests.

4. Execution & Verification

- Run cells sequentially from preprocessing through evaluation—do not skip model-fitting cells, as downstream modules (RSS scoring, conversational assistant, and audit tables) reuse fitted vectorizers and classifiers without refitting.
- Run NewsBot2TestSuite: Confirm all 22/22 automated checks pass across preprocessing, classification bounds, search/query expansion, dialogue state, pagination IDs, RSS date parsing, and fixture validation.
- Verify Exported Artifacts: Confirm the following files are generated in your working directory:

newsbot2_evaluation.json

newsbot2_final_metrics.csv

newsbot2_final_verification.csv

newsbot2_eight_evaluations.csv

newsbot2_search_comparison.csv

newsbot2_multilingual_source_comparison.csv

newsbot2_real_multilingual_coverage.csv

newsbot2_source_similarity.csv

newsbot2_three_example_summaries.csv

Part 2: Individual Contribution Summary (Team M.A.E.L)

Matthew Choo - Architecture, Guardrails & Core Preprocessing
- Designed the end-to-end modular pipeline architecture and strict data-integrity guardrails (no synthetic timestamps on undated BBC data, train/test separation, graceful fallbacks).
- Implemented text preprocessing, dataset splitting, and reproducible JSON/CSV export routines.
- Authored the Introduction & Guardrails section of the presentation and video script.

Armani Robleromejia - Classification, Topics, Sentiment, NER & Summarization
- Built and tuned the TF-IDF + Logistic Regression classifier (GridSearchCV, ~0.962 accuracy / ~0.961 macro F1) and ran held-out error analysis.
- Implemented LDA/NMF topic modeling with interactive Plotly visualizations, VADER sentiment scoring, and spaCy NER + tentative verb-pair checks.
- Developed extractive, transformer (DistilBART), and source-grounded hybrid summarization with separate source/model formatting.

Elham Timory - Multilingual, Dated RSS & Conversational Assistant
- Implemented language detection and local OPUS-MT Spanish/French-to-English translation with gated downstream analysis.
- Built the timezone-aware BBC RSS fetcher, URL deduplication, and multi-day gated NMF/VADER trend plots.
- Developed the stateful conversational assistant supporting category/sentiment filters, non-overlapping 'more' pagination, ordinal follow-ups, compound queries, and date-filter refusals.

Laura Conover - Testing, Case Study, Audit & Final Deliverables
- Built and validated the 22-check NewsBot2TestSuite covering unit, dialogue, visualization, RSS, and fixture tests.
- Conducted the 3-outlet cross-language paraphrase case study (The Guardian, EL PAÍS, Le Monde) and TF-IDF cosine similarity baseline.
- Compiled the 8-criteria qualitative review, requirement verification matrix, final PowerPoint deck, and 4-part team video script.
