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


# NewsBot Intelligence System 2.0 | Team MAEL

**Course:** ITAI 2373 – Natural Language Processing  
 Final Project

## Team Members

- Matt Choo
- Armani
- Elham Timory
- Laura Conover

## Project Overview

NewsBot Intelligence System 2.0 is a Natural Language Processing (NLP) system that builds on our original NewsBot midterm project. Our goal was to combine the NLP techniques learned throughout the course into one working system that analyzes news articles, identifies important information, and helps users find relevant content more efficiently.

## System Features

- News classification using TF-IDF and Logistic Regression.
- Sentiment analysis using VADER.
- Named entity recognition using spaCy.
- LDA and NMF topic modeling.
- Extractive and transformer-based summarization.
- Semantic search and query expansion.
- Spanish and French translation.
- Conversational interface and follow-up questions.
- Article uploads, interactive visualizations, and report exports.

## Dataset and Evaluation Results

The project uses the [BBC News Classification Dataset](https://www.kaggle.com/competitions/learn-ai-bbc/data) from Kaggle.

| Evaluation Metric | Result |
|---|---:|
| Total articles | 1,440 |
| Training articles | 1,152 |
| Testing articles | 288 |
| Classification accuracy | 96.18% |
| Macro F1 score | 96.06% |
| Correct predictions | 277 |
| Incorrect predictions | 11 |
| Automated functional checks | 22/22 passed |

These results were recorded in the executed Google Colab notebook and do not represent the accuracy of every individual NLP component.

## Technologies Used

Python, Google Colab, Jupyter Notebook, Pandas, NumPy, Scikit-learn, spaCy, VADER, Hugging Face Transformers, Sentence Transformers, Helsinki-NLP, Langdetect, Plotly, and GitHub.

## Installation and Setup

### Step 1: Download the Dataset

Download `BBC News Train.csv` from the Kaggle dataset linked above and place it in the `data/raw/` directory.

### Step 2: Install Dependencies

Run the following commands using Python 3.10 or higher:

`python -m pip install -r requirements.txt`

`python -m spacy download en_core_web_sm`

### Step 3: Run the System

From the `ITAI2373-NewsBot-Final` directory, run:

`python -m src.cli --dataset "data/raw/BBC News Train.csv" --question "positive tech news"`

### Step 4: Run Unit Tests

`python -m pytest -q`

## Running in Google Colab

1. Open the `notebooks` folder.
2. Locate `NewsBot_2_Team_MAEL_Submission_Ready_Final_Checked.ipynb`.
3. Open the notebook in Google Colab.
4. Run the installation and setup cells.
5. Upload the BBC dataset when prompted.
6. Run the remaining cells to view the results and visualizations.

## Individual Contributions – Laura Conover

My responsibilities for the NewsBot 2.0 final project included:

- Organizing the final PowerPoint presentation.
- Team reflective journal.
- Recording the system demonstration.
- Organizing my individual GitHub portfolio.

Through this project, I gained a better understanding of how different NLP techniques work together and how to communicate technical results effectively.

## System Limitations

NewsBot 2.0 is a student research prototype. The original BBC dataset does not contain publication dates, and a separate BBC RSS sample was used for time-based analysis. Additional testing is needed to evaluate translation, summarization, and semantic search performance.

## Project Documentation

Additional information is available in the following repository folders:

- [Source Code](src/)
- [Notebooks](notebooks/)
- [Technical Documentation](docs/)
- [Individual Contributions](docs/individual_contributions.md)
- [Deployment Instructions](docs/deployment_instructions.md)
- [Project Reports and Presentation](reports/)

## References and Resources

- [BBC News Classification Dataset](https://www.kaggle.com/competitions/learn-ai-bbc/data)
- [BBC News](https://www.bbc.com/news)
- [Scikit-learn](https://scikit-learn.org/)
- [spaCy](https://spacy.io/)
- [NLTK](https://www.nltk.org/)
- [Hugging Face](https://huggingface.co/)
- [Sentence Transformers](https://www.sbert.net/)
- [Helsinki-NLP](https://huggingface.co/Helsinki-NLP)
- [Plotly](https://plotly.com/python/)

## AI Assistance Disclosure

ChatGPT and Gemini were used to assist with, demonstration code suggestions, documentation, and helping organize technical documentation and executive summary report.

---





