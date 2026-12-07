# Extraction vs gold (resumes)

Scored on the 30 gold resumes that have Qwen3-235B extraction output (DATA/extracted/resumes.jsonl). Gold labels are model-assigned (annotator claude-llm). The 60 gold postings have no extraction output yet (needs ASU_VOYAGER_KEY).

| Field | Mode | P | R | F1 |
|---|---|---|---|---|
| skills | grounded | 0.284 | 0.641 | 0.394 |
| degrees | grounded | 0.667 | 0.816 | 0.734 |
| experience | grounded | 0.905 | 0.911 | 0.908 |
| skills | ungrounded | 0.275 | 0.641 | 0.385 |
| degrees | ungrounded | 0.667 | 0.816 | 0.734 |
| experience | ungrounded | 0.907 | 0.938 | 0.923 |
