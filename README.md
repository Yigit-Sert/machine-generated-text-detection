# Detecting Machine-Generated Text

This project focuses on the supervised binary classification of human-authored versus machine-generated text, as part of the **SemEval-2024 Task 8** challenge (Subtask A).

## Project Overview
The rapid proliferation of Large Language Models (LLMs) such as GPT-4, Claude, and Gemini poses significant challenges to academic integrity, cybersecurity, and the spread of misinformation. This project explores various machine learning and deep learning strategies to distinguish between human and machine-generated content.

## Contents
- `PRESENTATION.pptx.pdf`: Detailed presentation of the project methodology, exploratory pipeline, and comparative analysis of results.
- `Untitled4.ipynb`: Experimental notebook covering initial model explorations, dataset analysis, and infrastructure validation.
- `Untitled5.ipynb`: Follow-up notebook focusing on targeted refinements and performance improvements.

## Key Findings
- **Data Complexity:** The dataset spans multiple domains and generators, making surface-level vocabulary signals (like TF-IDF) unreliable.
- **Model Performance:** Contextual embeddings (e.g., RoBERTa) significantly outperform traditional machine learning methods (e.g., Logistic Regression) by capturing complex syntactic regularities and discourse coherence.
- **Infrastructure:** Experimental results highlight that state-of-the-art architectures require well-matched hardware (e.g., GPU support for bf16) to ensure fair and stable training.
- **Future Directions:** Scaling training to the full 119k dataset and incorporating perplexity-based features are recommended for further performance gains.

## Methodology
1. **Data:** Evaluated on the SemEval-2024 Task 8 benchmark.
2. **Models:** Evaluated a range of models including Logistic Regression, Naïve Bayes, RoBERTa, and DeBERTa-v3.
3. **Evaluation Metric:** The models are primarily evaluated using the Macro F1 score to ensure balanced detection performance across both human and machine labels.
