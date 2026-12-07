# Ranking results (dev)

Setting: betas {'b1': 1.0, 'b2': 0.0, 'b3': 0.25}, lambdas {'lam_sub': 0.5, 'lam_cat': 0.25}, w_required 1.0, shortlist 50

| Method | n | P@10 | nDCG@10 |
|---|---|---|---|
| bm25 | 15 | 0.840 | 0.559 |
| dense | 15 | 0.960 | 0.846 |
| hybrid | 15 | 0.953 | 0.717 |
| rrf | 15 | 0.927 | 0.719 |
| rerank | 15 | 0.987 | 0.871 |
| full | 15 | 0.980 | 0.876 |
| full_no_graph | 15 | 0.980 | 0.876 |

Graph contribution (full - full_no_graph): ΔnDCG@10 = +0.0000
