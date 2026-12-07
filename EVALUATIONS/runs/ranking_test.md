# Ranking results (test)

Setting: betas {'b1': 1.0, 'b2': 0.0, 'b3': 0.25}, lambdas {'lam_sub': 0.5, 'lam_cat': 0.25}, w_required 1.0, shortlist 50

| Method | n | P@10 | nDCG@10 |
|---|---|---|---|
| bm25 | 15 | 0.720 | 0.458 |
| dense | 15 | 0.920 | 0.778 |
| hybrid | 15 | 0.900 | 0.733 |
| rrf | 15 | 0.853 | 0.688 |
| rerank | 15 | 0.920 | 0.806 |
| full | 15 | 0.913 | 0.801 |
| full_no_graph | 15 | 0.913 | 0.801 |

Graph contribution (full - full_no_graph): ΔnDCG@10 = +0.0000
