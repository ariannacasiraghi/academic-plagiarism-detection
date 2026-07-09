# Academic Plagiarism Detection Beyond Surface-Level Matching

## Project Overview

This project was completed as part of the **Data mining and text analytics module in the MSc in AI program at the University of Leeds**. The task was to propose a research project on academic plagiarism detection, critically review existing detection approaches, and run a small-scale pilot study to demonstrate feasibility ahead of a full proposed study.

The repository contains two components:

- **`research-proposal.pdf`** — the written research proposal: background, research hypothesis and objectives, importance and contribution to knowledge, critical analysis of existing solutions, pilot study description, and programme and methodology (with a 6-month CRISP-DM project workplan for the full study (to be run on the PAN-2025 dataset)).
- **`academic-plagiarism-detection.ipynb`** — the pilot study notebook, implementing and evaluating the two models proposed (TF-IDF and SBERT) on the smaller PAN-2013 dataset, as a feasibility test ahead of the full proposal.

## Objectives

- **Develop and evaluate a semantic plagiarism detection model** using SBERT, and compare it against a TF-IDF baseline.
- **Pre-process the PAN-2013 dataset** into suspicious/source document pairs and sentence-level chunks.
- **Implement the TF-IDF baseline** and evaluate it using precision, recall, F1-score, and AUC-PR.
- **Implement the SBERT model** (`all-MiniLM-L6-v2`) and evaluate it using the same metrics.
- **Compare both approaches across obfuscation types**: no-obfuscation, random obfuscation, translation obfuscation, and summary obfuscation.

## Datasets

- Pilot study: **PAN13 Originality: Text Alignment** dataset, downloaded from [Zenodo](https://zenodo.org/records/3715980). It contains ~5,000 suspicious–source document pairs, split into training and test sets, with XML ground-truth annotations across four obfuscation categories.
- Full proposal (not run in this repository): **PAN-2025** dataset, available via the TIRA platform, which features more sophisticated LLM-based obfuscation.
- Due to dataset licensing, the PAN data itself is not included in this repository — see the proposal for access instructions.

## Methods

- **Preprocessing**: lowercasing, punctuation/number removal, and NLTK stopword removal (TF-IDF only — SBERT preserves original sentence structure to retain semantic meaning).
- **Chunking**: documents split into fixed-size chunks (3, 5, and 7 sentences) to work around SBERT's token limit and enable finer-grained comparison.
- **TF-IDF**: chunk-level vectors (`TfidfVectorizer`), similarity taken as the maximum cosine similarity across all chunk pairs for a document pair.
- **SBERT**: chunk-level embeddings (`all-MiniLM-L6-v2`), same maximum cosine similarity approach.
- **Thresholding**: selected on the training set to ensure a recall of at least 0.8.
- **Evaluation**: precision, recall, F1-score, and AUC-PR on the test set, both in aggregate and broken down by obfuscation category.

## Results

- On the aggregate test set, TF-IDF slightly outperforms SBERT across all chunk sizes.
- Breaking results down by obfuscation type tells a different story: TF-IDF is stronger on no-obfuscation cases (e.g. recall 0.96 vs 0.89 at chunk size 3), while SBERT is substantially stronger on summary obfuscation (recall 0.94 vs 0.54 at chunk size 3) and, to a lesser extent, translation obfuscation.
- SBERT performance degrades as chunk size increases, likely because the semantic signal from a small plagiarised passage is diluted in larger chunks.
- These findings support the pilot's hypothesis that semantic embeddings are better suited than lexical methods to detect paraphrasing-based plagiarism, and motivate testing the same comparison on the more LLM-obfuscated PAN-2025 dataset in the full proposal.

## How to Run

- `git clone https://github.com/ariannacasiraghi/academic-plagiarism-detection.git`
- `pip install -r requirements.txt`
- Download the PAN13 dataset from [Zenodo](https://zenodo.org/records/3715980) and update the file paths in the notebook accordingly.
- `jupyter notebook academic-plagiarism-detection.ipynb`

The full research proposal, including the critical analysis of existing approaches and the project plan for extending this work to PAN-2025, is available in `research-proposal.pdf`.
