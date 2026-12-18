# JS Validate OPC Solution — expected output 

This page validates an **Optimal One-Per-Category Partitioning** solution against its instance, using global item indices.

We compare the indices / values of the **M subsets** with those of the **C categories**.

**Optimal** when:

- each subset contains **exactly one item per category**,
- **each item is used exactly once** across all subsets,
- all subset sums satisfy `max - min <= 1`.

---

Source: `Optimal_One_Per_Category_Partitioning`

**Checked 12 solution(s) — Optimal: 12; Fail: 0.**

| # | Filename | Sum min | Sum max | Disc. | Optimal | Errors |
|---|---|---|---|---|---|---|
| 1 | `c10-m100/range_1-10000/date.2026-03-03/non-uniform/JSON/c10-m100_non-uniform_t38469_idf5b660_solution.json` | 38468 | 38469 | 1 | yes | - |
| 2 | `c10-m100/range_1-10000/date.2026-03-03/uniform/JSON/c10-m100_uniform_t50307_id1bf585_solution.json` | 50306 | 50307 | 1 | yes | - |
| 3 | `c10-m1000/range_1-10000/date.2026-03-03/non-uniform/JSON/c10-m1000_non-uniform_t36652_idaaf7cc_solution.json` | 36651 | 36652 | 1 | yes | - |
| 4 | `c10-m1000/range_1-10000/date.2026-03-03/uniform/JSON/c10-m1000_uniform_t50217_id0bbe39_solution.json` | 50216 | 50217 | 1 | yes | - |
| 5 | `c20-m50/range_1-10000/date.2026-03-03/non-uniform/JSON/c20-m50_non-uniform_t81184_id20b6ec_solution.json` | 81183 | 81184 | 1 | yes | - |
| 6 | `c20-m50/range_1-10000/date.2026-03-03/uniform/JSON/c20-m50_uniform_t100613_id29c9c4_solution.json` | 100612 | 100613 | 1 | yes | - |
| 7 | `c25-m25/range_1-10000/date.2026-03-03/non-uniform/JSON/c25-m25_non-uniform_t101358_id83c91e_solution.json` | 101357 | 101358 | 1 | yes | - |
| 8 | `c25-m25/range_1-10000/date.2026-03-03/uniform/JSON/c25-m25_uniform_t125696_idd8646f_solution.json` | 125695 | 125696 | 1 | yes | - |
| 9 | `c100-m10/range_1-1000/date.2026-12-11/non-uniform/JSON/c100-m10_non-uniform_t41879_id7595fb_solution.json` | 41878 | 41879 | 1 | yes | - |
| 10 | `c100-m10/range_1-1000/date.2026-12-18/uniform/JSON/c100-m10_uniform_t50050_id19e78f_solution.json` | 50050 | 50050 | 0 | yes | - |
| 11 | `c100-m10/range_1-10000/date.2026-03-03/uniform/JSON/c100-m10_uniform_t498693_idce0b7f_solution.json` | 498692 | 498693 | 1 | yes | - |
| 12 | `c100-m10/range_1-100000/date.2026-12-13/uniform/JSON/c100-m10_uniform_t5076940_idd3587c_solution.json` | 5076939 | 5076940 | 1 | yes | - |

