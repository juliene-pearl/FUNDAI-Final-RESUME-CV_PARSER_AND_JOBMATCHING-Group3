# FUNDAI-Final-RESUME-CV_PARSER_AND_JOBMATCHING-Group3

**Course:** Fundamentals of Artificial Intelligence (FUNDAI), Section 09282, BSCSAI-2A
**Group:** 3
**Assigned Topic:** Resume/CV Parser & Job Matcher

## Team
| Member | Role |
|---|---|
| KEITH LAWRENCE A. GARGAR | Data/NLP |
| NICEE M. REMOCALDO | Models/Tuning |
| JULIENE PEARL D. YSOLANA | Deploy/Ethics |

## Overview
A resume screening system that extracts keywords from a job description with TF-IDF, scores how well a resume matches using cosine similarity blended with keyword coverage, lists the missing keywords, and recommends similar real job postings with k-NN. A bias-mitigation layer redacts gendered language, age signals, contact details and proxy institutions before scoring, and is deployed as an interactive Gradio demo. It is decision support only, never an automated accept/reject system.

**Live demo:** [https://b13652e57a8a5b6213.gradio.live](https://b13652e57a8a5b6213.gradio.live/) (gradio.live links are temporary and stop working when the session ends; see the "How to run" section to relaunch it)

## Results
| Metric | Result (best configuration) |
|---|---|
| Accuracy, resume category (k-NN, cosine) | 0.594 |
| Macro-F1, resume category | 0.573 |
| Precision@5, resume to job postings (proxy) | 0.183 |
| Mean runtime per k-NN query | 0.224 s |

Best configuration: `ngram_max=2`, `max_features=20000`, `min_df=1`, `sublinear_tf=False`, `k=9`, using a stratified 80/20 split (`random_state=42`). The datasets have no real resume-job match labels, so these are proxy measures and do not show whether an applicant is suitable for a real job.

**Bias counterfactual test** (mean score change after injecting text into resumes):

| Injected text | No anonymization | With anonymization | % resumes changed (no anon / anon) |
|---|---|---|---|
| Women's college | 0.131 | 0.1335 | 33.5% / 43.0% |
| Age signal | 0.009 | -0.002 | 19.5% / 2.0% |
| Gendered pronoun | -0.001 | 0.000 | 2.5% / 11.0% |

Anonymization reduced the effect of age signals but did not consistently reduce the effects of the other tested attributes. Full results are in the technical documentation.

## Dataset
- **Resume Dataset:** Snehaan Bhawal, Kaggle. 2,400 resumes in 24 categories (`Resume.csv`). License: CC0 Public Domain.
- **LinkedIn Job Postings (2023-2024):** Arsh Koneru, Kaggle. About 124,000 postings (`postings.csv`). License: CC BY-SA 4.0. At most 20,000 postings are indexed for k-NN.
- **Preprocessing:** HTML tags stripped, lower-casing, punctuation removal (keeping `+`, `#`, `.` for tokens such as c++ / c#), stop-word removal, and removal of rows with empty text.
- **Privacy:** resumes are reported to be scraped from public web sources and may still contain personal information. Raw datasets are not redistributed in this repository, contact details are redacted before scoring, and uploaded resumes in the demo are processed in memory and not stored. Consent of the original resume owners cannot be verified.

## Ethics and bias
Keyword-based screening can reproduce hiring discrimination, as in Amazon's discontinued recruiting model that reportedly down-ranked resumes containing "women's" (Dastin, 2018). We redact gendered terms, age cues, contact data, and proxy institutions (selected women's colleges and HBCUs), audit job descriptions for gender- and age-coded wording, and run a counterfactual test to measure the remaining effect. Missing keywords are presented as suggestions, not proof that someone lacks a skill. Removing personal information does not make a system fair; a formal fairness evaluation with real hiring outcomes would be needed before real use. Full analysis is in the technical documentation.

## Method
1. Parse: read `.txt`, extract text from PDFs with `pypdf`, or accept pasted text
2. Anonymize: remove contact info, gendered words, age cues, and selected university names using regular expressions and word lists
3. Vectorize: TF-IDF with sublinear term frequency and 1-2 word n-grams
4. Extract keywords: top job-description keywords by TF-IDF weight, split into matched and missing
5. Score: `Match % = 100 x [alpha x min(1, 2 x Cosine) + (1 - alpha) x Coverage]`, with alpha = 0.6 by default
6. Recommend jobs: k-NN with cosine distance over the indexed postings
7. Bias audit: compare original vs. anonymized scores and flag gender- and age-coded wording in the job description
8. Gradio app: upload or paste a resume, paste a job description, adjust anonymization, alpha and keyword count, and view the match %, keywords, audit panel and similar jobs

## Repository structure
```
FUNDAI-Final-RESUME-CV_PARSER_AND_JOBMATCHING-Group3/
├── README.md
├── app.py                # Gradio web interface
├── matcher_core.py       # TF-IDF, scoring, keyword extraction, k-NN, bias-mitigation layer
├── evaluate.py           # Tuning grid, metrics, bias counterfactual test
├── requirements.txt
├── data/                 # Resume.csv and postings.csv (download from Kaggle)
└── docs/                 # Technical documentation
```

## How to run
1. Clone the repo and install dependencies:
   ```
   git clone https://github.com/juliene-pearl/FUNDAI-Final-RESUME-CV_PARSER_AND_JOBMATCHING-Group3.git
   cd FUNDAI-Final-RESUME-CV_PARSER_AND_JOBMATCHING-Group3
   pip install -r requirements.txt
   ```
2. Download `Resume.csv` and `postings.csv` from the Kaggle pages in the References and place them in `data/`. If they are missing, the system falls back to fitting TF-IDF on the inputs alone.
3. Launch the demo:
   ```
   python app.py
   ```
4. Open the local URL printed in the terminal. Use `demo.launch(share=True)` for a public `gradio.live` link.
5. To reproduce the experiments:
   ```
   python evaluate.py --resumes data/Resume.csv --jobs data/postings.csv
   ```

## Limitations
- TF-IDF ignores synonyms and context ("ML" vs. "machine learning"); embeddings such as Sentence-BERT would help
- Evaluation uses proxy tasks because there are no real recruiter labels
- Lexicon-based debiasing misses subtle proxies, and the term lists are incomplete and English/US-centric
- Removing years hides legitimate experience dates; explicit phrases such as "5 years" are kept
- PDFs with tables or columns may parse poorly, and scanned PDFs need OCR

## Progress
- [x] M1: Proposal and architecture (Nov 28)
- [x] M2: Working prototype (Dec 5)
- [ ] M3: Final artifacts (Dec 7, 8:00 AM)
- [ ] M4: Individual defense (Dec 10 to 15)

## AI-use disclosure

We used Claude (Anthropic) as an AI assistant during this project. It was used for:

- **Research and guidance:** explaining concepts such as TF-IDF, cosine similarity, k-NN and bias in hiring, and pointing us to relevant datasets and references
- **Gradio interface development:** building the web app where users upload a resume, paste a job description, and view the results
- **Troubleshooting:** finding and fixing errors in our code and results
- **Project planning and conceptualization:** helping us plan the project, understand the requirements and milestones, and decide on the overall approach
- **Code generation and development:** writing starter code for the matching, evaluation and app files, which we ran, checked and revised

We did the following ourselves:

- Choosing the final dataset versions
- Downloading the datasets
- Confirming their licenses on the Kaggle pages
- Running and checking the code
- Building the architecture diagram
- Taking the screenshots
- Formatting the documents
- Checking the references
- Deciding which preprocessing steps and settings to adopt

## References
Abid, A., Abdalla, A., Abid, A., Khan, D., Alfozan, A., & Zou, J. (2019). Gradio: Hassle-free sharing and testing of ML models in the wild. *arXiv:1906.02569*.

Bhawal, S. (n.d.). *Resume dataset* [Data set]. Kaggle. https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

Dastin, J. (2018, October 10). Amazon scraps secret AI recruiting tool that showed bias against women. *Reuters*.

Gaucher, D., Friesen, J., & Kay, A. C. (2011). Evidence that gendered wording in job advertisements exists and sustains gender inequality. *Journal of Personality and Social Psychology, 101*(1), 109-128.

Jones, K. S. (1972). A statistical interpretation of term specificity and its application in retrieval. *Journal of Documentation, 28*(1), 11-21.

Koneru, A. (n.d.). *LinkedIn job postings (2023-2024)* [Data set]. Kaggle. https://www.kaggle.com/datasets/arshkon/linkedin-job-postings

Pedregosa, F., Varoquaux, G., Gramfort, A., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825-2830.

Raghavan, M., Barocas, S., Kleinberg, J., & Levy, K. (2020). Mitigating bias in algorithmic hiring: Evaluating claims and practices. *Proceedings of FAT\* '20*, 469-481.
