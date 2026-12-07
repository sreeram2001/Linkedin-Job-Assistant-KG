# Extraction annotator agreement

Pairwise F1 between the two annotators of `EVALUATIONS/gold/` and `EVALUATIONS/gold_second/` (10 resumes and 10 postings labeled by both; the second annotator was blind to the first).

| Kind | Field | P | R | F1 |
|---|---|---|---|---|
| resume | skills | 0.788 | 0.700 | 0.741 |
| resume | degrees | 1.000 | 0.895 | 0.944 |
| resume | experience | 1.000 | 1.000 | 1.000 |
| posting | required_skills | 0.480 | 0.571 | 0.522 |
| posting | required_degrees | 0.875 | 1.000 | 0.933 |
| posting | experience_required | 0.833 | 0.833 | 0.833 |

resume macro F1 0.895 (95% CI 0.863-0.932)
posting macro F1 0.763 (95% CI 0.570-0.899)
