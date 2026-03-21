# LLM Storytelling Evaluation Survey (Phase 2)

This project evaluates the storytelling capabilities of state-of-the-art Open-Source Large Language Models (LLMs) using a multi-dimensional metric framework.

## 🚀 Overview
The survey compares three major instruction-tuned models:
*   **Llama 3.1 (8B)**
*   **Qwen 2 (7B)**
*   **Mistral 7B v0.2**

The system generates continuous story segments based on sequential prompts and evaluates them across two distinct phases of metrics.

## 📊 Evaluation Framework

### Phase 1: Basic Benchmarking
*   **Fluency**: Trigram and Quadgram repetition analysis.
*   **Coherence**: Initial semantic similarity between consecutive sentences.
*   **Novelty**: Corpus-relative semantic distance.
*   **Surprise**: Simple consecutive sentence distance.
*   **Diversity**: Model-level output variation.

### Phase 2: Advanced Metadata-Aware Metrics
This phase introduces more sophisticated, context-aware evaluations:
*   **Fluency Index (F)**: Combines lexical repetition, syntactic diversity (POS-tag entropy), and readability (Flesch).
*   **Gated Coherence**: Coherence scores weighted by a fluency "gate" to avoid rewarding high similarity in repetitive text.
*   **Conditioned Novelty**: Novelty scores conditioned on final coherence to ensure creativity remains logical.
*   **Surprise v2 (SMG)**: Uses a **Semantic Memory Graph** and **GPT-2 Negative Log-Likelihood (NLL)** to measure cognitive expectation violations.
*   **Emotion Dynamics (UED)**: Maps narrative arcs onto the **Circumplex Model of Affect** (Valence/Arousal) using RoBERTa.

## 🛠 Setup & Usage
1.  Open `LLM_Final_Survey.ipynb` in Google Colab.
2.  Ensure your runtime is set to **GPU (T4, L4, or A100)**.
3.  Add your Hugging Face access token to Colab secrets as `HF_TOKEN`.
4.  Run all cells to regenerate stories and evaluation plots.

## 📈 Visualizations
The project generates comprehensive visualizations including:
*   Model performance bar charts.
*   Emotional trajectory maps (Circumplex 2D).
*   Dominant emotion flow heatmaps.
*   Metric comparison tables.

---
*Created for Thesis Project: LLM Survey for Story Generation.*
