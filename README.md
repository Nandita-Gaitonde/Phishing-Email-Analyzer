# AI-Powered Phishing Email Analyzer 🛡️

A hybrid cybersecurity system that detects and explains phishing emails by combining a trained ML classifier, rule-based security heuristics, semantic knowledge retrieval, and generative AI — rather than relying on a single model's guess.

Most phishing detectors give you a score with no reasoning behind it. This project is built around explainability: every verdict comes with *why*.

---

## How It Works

The analysis pipeline runs in five stages:

1. **ML Classification** — a TF-IDF + Logistic Regression model scores the raw email text for phishing-language patterns, producing a probability.
2. **Heuristic Rule Engine** — independently checks technical indicators: suspicious URLs, broken/mismatched authentication headers, sender-domain mismatches, urgency-based language, and risky attachments.
3. **Risk Fusion Engine** — merges the ML probability and the rule-based score into a single, transparent risk rating, so the final verdict isn't dependent on one signal alone.
4. **Semantic Retrieval (FAISS)** — searches a vector-embedded knowledge base of known phishing patterns and cybersecurity context relevant to the specific email.
5. **Generative Report (Gemini 2.5 Flash)** — takes the fused score, triggered indicators, and retrieved context, and generates a human-readable threat assessment: what was detected, why it's risky, and how to respond.

The output isn't just "phishing / not phishing" — it's a reasoned incident report.

---

## Core Components

| Component | Role |
|---|---|
| `train_model.py` | Trains the TF-IDF + Logistic Regression classifier |
| Rule engine | Heuristic checks on headers, URLs, domains, attachments |
| Risk Fusion Engine | Combines ML score + rule score into one unified rating |
| FAISS retrieval | Vector search over a phishing/cybersecurity knowledge base |
| Gemini 2.5 Flash | Generates the final explainable threat report |
| `run.py` / `run.sh` | Entry points to run the pipeline |

---

## Tech Stack

- **ML:** TF-IDF, Logistic Regression
- **Retrieval:** FAISS (vector embeddings)
- **Generative AI:** Gemini 2.5 Flash
- **Language:** Python

---


## Future Enhancements

- Direct inbox integration (Gmail/Outlook) instead of manual email input
- Multi-language phishing detection
- Exportable, shareable threat reports
- Org-wide shared threat intelligence feed

---

*Built to explain the "why" behind every phishing call, not just the verdict.*