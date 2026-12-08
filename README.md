# Cultural Fit & Public Legitimacy of AI Governance

### A Comparative Analysis of AI Governance Discourse Across Three Reddit Communities

## Overview

This project examines how artificial intelligence (AI) governance is discussed across three Reddit communities, exploring differences in themes, sentiment, public engagement, and temporal patterns.

Using computational text analysis and machine learning techniques, the study investigates how online discussions reflect concerns around AI regulation, ethics, safety, fairness, institutional oversight, and the societal implications of AI.

The project approaches cultural fit and public legitimacy as interpretive lenses for understanding differences in online AI governance discourse.

## Research Questions

The study is guided by three research questions:

- **RQ1:** What themes characterize AI governance discourse across Reddit communities, and how do they vary across communities?
- **RQ2:** How do sentiment and public engagement vary across AI governance themes and communities?
- **RQ3:** How does online AI governance discourse change in relation to major AI developments, policy announcements, and governance events?

## Dataset

Data was collected from Reddit using the Arctic Shift historical Reddit archives.

Three communities were selected:

| Subreddit | Posts |
|---|---:|
| r/Futurology | 969 |
| r/AIethics | 427 |
| r/AI_Governance | 117 |
| **Total** | **1,513** |

- **Time period:** March 2013 – April 2026
- **Unit of analysis:** Reddit posts
- **Additional data:** Collected comments used for supplementary engagement and sentiment analysis.

Posts were filtered using a combination of AI-related and governance-related keywords. A random sample of 250 filtered posts from r/Futurology was manually inspected, of which 233 were considered relevant, giving an estimated precision of 93.2%.

Only publicly available Reddit content was considered.

## Methodology

The research combines topic modelling, LLM-assisted thematic classification, sentiment analysis, engagement analysis, and temporal analysis.

### 1. Data Collection and Processing

- Collected historical Reddit posts from the three selected communities.
- Applied keyword-based filtering to identify AI governance-related discussions.
- Processed and consolidated the datasets into a final dataset of 1,513 posts.
- Performed data cleaning and preprocessing for subsequent analyses.

### 2. Topic Modelling and Thematic Classification

Two topic-modelling approaches were explored:

- **Latent Dirichlet Allocation (LDA):** Explored different topic configurations to identify recurring patterns in the discussions.
- **BERTopic:** Used to identify semantic clusters and examine thematic structures.

Claude Opus 5.5 was also used for LLM-assisted clustering of post titles and body text. The resulting classifications were compared with the topic-modelling outputs and refined into eight final themes.

The final thematic framework consists of:

1. AI Regulation, Policy and Institutional Governance
2. Philosophical and Applied AI Ethics
3. Bias, Fairness, Surveillance and Oversight
4. Community, Careers, Education and Industry Practice
5. AI Safety and Existential Risk
6. Autonomous Systems Ethics
7. Public Trust, Legitimacy and Societal Impact
8. Speculative and Alternative Governance Models

Each post was assigned one primary theme.

A manual validation exercise was conducted on 50 posts from r/AI_Governance and r/AIethics to assess the thematic classifications.

### 3. Sentiment Analysis

Multiple sentiment-analysis approaches were explored and compared:

- TextBlob
- VADER
- Pretrained BERT
- Fine-tuned BERT

A manually labelled sample of 500 posts was used to fine-tune the BERT model.

The fine-tuned model achieved:

- Accuracy: approximately 69%
- Weighted F1-score: 0.71
- Macro F1-score: 0.59

The model was subsequently applied to the full dataset.

Sentiment was analysed across themes and communities. Sentiment classifications represent textual tone and are not treated as direct measures of public trust, legitimacy, or policy support.

### 4. Engagement Analysis

Engagement was examined using Reddit post scores and collected comment counts.

Engagement patterns were explored across themes and sentiment categories. Since engagement measures were highly skewed, medians and interquartile ranges were used alongside other descriptive statistics.

### 5. Temporal Analysis

Temporal patterns were examined using monthly and yearly post counts and thematic distributions.

Changes in discussion patterns were explored alongside major AI developments, policy announcements, and governance events. These comparisons are exploratory and do not establish causal relationships.

### 6. Statistical Analysis

Chi-square tests of independence were conducted to examine associations between:

- Subreddit and theme
- Theme and sentiment
- Subreddit and sentiment

Cramér's V was used to assess association strength, while adjusted standardized residuals helped identify specific overrepresented and underrepresented categories.

## Key Findings

- AI governance discourse varies substantially across the three Reddit communities.
- Regulation and policy, alongside philosophical and applied AI ethics, are the most frequently occurring themes.
- r/Futurology features relatively more discussion around regulation, bias, and public trust.
- r/AIethics shows greater representation of AI safety and autonomous systems ethics.
- r/AI_Governance has relatively greater representation of community, careers, and speculative governance discussions.
- Negative sentiment is more concentrated in discussions around bias, fairness, surveillance, and AI safety.
- Engagement patterns differ across themes and are not necessarily proportional to how frequently a theme appears.

### Subreddit–Theme Association

The chi-square test identified a statistically significant association between subreddit and theme:

- χ²(14, N = 1,513) = 534.15
- p < .001
- Cramér's V = 0.42

This indicates a substantial association between community membership and the themes discussed.

## Repository Structure

```text
ai-governance-public-legitimacy/
│
├── README.md
├── requirements.txt
│
└── notebooks/
    ├── 00_early_data_collection_and_exploration.ipynb
    ├── 01_data_processing_and_temporal_analysis.ipynb
    ├── 02_lda_initial_topic_modelling.ipynb
    ├── 03_lda_topic_refinement_and_analysis.ipynb
    ├── 04_bertopic_exploratory_analysis.ipynb
    ├── 05_sentiment_method_comparison_and_validation.ipynb
    ├── 06_finetuned_bert_sentiment_training.ipynb
    ├── 07_post_sentiment_and_theme_analysis.ipynb
    └── 08_comment_sentiment_and_engagement_analysis.ipynb
```

### Notebook Guide

| Notebook | Purpose |
|---|---|
| 00 | Early data collection and exploration |
| 01 | Data processing and temporal analysis |
| 02 | Initial LDA topic modelling |
| 03 | LDA refinement and analysis |
| 04 | BERTopic exploratory analysis |
| 05 | Sentiment method comparison and validation |
| 06 | Fine-tuned BERT sentiment model training |
| 07 | Post-level sentiment and theme analysis |
| 08 | Comment sentiment and engagement analysis |

The numbering provides a logical organisation of the research workflow; it does not necessarily indicate a strict execution order.

## Tools and Technologies

- **Python** – Data processing and analysis
- **Pandas and NumPy** – Data manipulation
- **NLTK, VADER and TextBlob** – Text preprocessing and sentiment analysis
- **Gensim** – LDA topic modelling
- **BERTopic** – Semantic topic modelling
- **Hugging Face Transformers and PyTorch** – BERT-based sentiment classification
- **Scikit-learn** – Machine learning and statistical evaluation
- **Matplotlib and Seaborn** – Data visualisation
- **Claude Opus 5.5** – LLM-assisted thematic clustering

## Limitations

- Reddit users do not represent the general population; findings reflect discussions within the selected online communities.
- Cultural fit is used as an interpretive framework and is not a direct measurement of national culture.
- Sentiment classification is not equivalent to measuring trust, legitimacy, or support for AI governance policies.
- Comment collection is incomplete, which may affect engagement and comment-level analyses.
- Manual thematic validation was conducted on a subset of communities rather than the entire dataset.
- Temporal comparisons are exploratory and do not establish that specific events caused changes in discourse.
- The fine-tuned sentiment model has limitations, particularly in classifying positive sentiment.

## Reproducibility

The repository contains the Jupyter notebooks documenting the research workflow and analytical methods.

To set up the Python environment:

```bash
git clone https://github.com/saanvibhaskar10/ai-governance-public-legitimacy.git

cd ai-governance-public-legitimacy

pip install -r requirements.txt
```

Open the notebooks using Jupyter Notebook or JupyterLab.

**Note:** The notebooks may require the original datasets and trained model files, which are not necessarily included in this repository. Some notebooks also contain environment-specific file paths that may need to be updated before execution.

## Research Scope

This project contributes to understanding how AI governance is discussed in online communities by examining the relationship between thematic concerns, sentiment, engagement, and community context.

Rather than treating online discussion as a direct representation of public opinion, the study uses Reddit discourse to explore the different ways people frame and engage with questions surrounding AI governance.

---

**Author:** Saanvi Bhaskar  
**Institution:** Plaksha University  
**Research Area:** AI Governance, Computational Social Science, Natural Language Processing and Public Legitimacy
