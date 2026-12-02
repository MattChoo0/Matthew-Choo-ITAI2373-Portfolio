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
Platform: Google Colab (recommended) or local Jupyter Notebook / Python 3.10+ environment.

Hardware: Standard CPU works for TF-IDF, Logistic Regression, LDA/NMF, VADER, and spaCy; a T4 GPU in Colab is recommended for faster transformer summarization (DistilBART) and neural translation (OPUS-MT).

Storage (Optional): Mount Google Drive if persisting datasets, model caches, or exported evaluation artifacts across sessions.
