# Extraction vs gold (postings)

Scored on the 60 gold postings, extracted with Qwen3-235B on ASU Voyager into DATA/extracted/gold_postings.jsonl. Gold labels produced with LLM assistance.

| Field | Mode | P | R | F1 |
|---|---|---|---|---|
| required_skills | grounded | 0.135 | 0.271 | 0.180 |
| required_degrees | grounded | 0.646 | 0.756 | 0.697 |
| experience_required | grounded | 0.735 | 0.923 | 0.818 |
| required_skills | ungrounded | 0.129 | 0.271 | 0.175 |
| required_degrees | ungrounded | 0.646 | 0.756 | 0.697 |
| experience_required | ungrounded | 0.735 | 0.923 | 0.818 |
