# CODE

Source for the LinkedIn Assistant (CSE 573, Group 5). The project overview, status, results, run order and data notes are in the [top-level README](../README.md).

| File | Purpose |
|---|---|
| `SWM_Project_Linkedin_Assistant.ipynb` | Main notebook: cleaning, extraction, linking |
| `SWM_Final_Project_(Neo4j).ipynb` | Neo4j schema, ingestion and graph checks |
| `prepare_data.py` | Cleaning and PII masking, same rules as the notebook |
| `ontology.json` | Node and relationship types |
| `extraction.py` | Grounded extraction with Qwen3-235B on ASU Voyager |
| `evaluation.py` | Extraction gold set, scoring, annotator agreement, model comparison |
| `skill_linking.py`, `skill_aliases.json`, `linking_evaluation.py` | Skill linking to the skill taxonomy and its evaluation |
| `link_extracted.py` | Extraction output to the linked records that G and P read |
| `retrieval.py`, `run_baselines.py`, `prior_skills.json` | BM25, dense, the previous team's hybrid, RRF, metrics |
| `rerank.py`, `graph_score.py` | Cross-encoder reranking and the score S = b1·CE + b2·G − b3·P |
| `pooling.py` | Judgment pools, grading sheets, weighted kappa |
| `tune_ranking.py` | Tuning on dev, dev/test evaluation, graph ablation |
| `error_analysis.py` | Ranking errors sorted by pipeline stage |
| `auto_eval.py` | Evaluation against automatic category-to-title labels |
| `assistant.py`, `app.py` | Chat logic and Gradio web UI |
| `sample_data/` | Small synthetic corpus for the offline demo |
| `test_*.py` | Unit tests |

Tests, from this folder: `python -m unittest discover -p "test_*.py"`

Chat assistant, from the repository root: `python CODE/app.py --sample` (offline, no keys) or `python CODE/app.py` (real data; see the top-level README for the files it reads).
