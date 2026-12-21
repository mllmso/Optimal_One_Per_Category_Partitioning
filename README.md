# Optimal_One_Per_Category_Partitioning

**Author**: [mllmso](https://orcid.org/0009-0005-3698-7366)

## Overview

This repository provides **benchmark instances** for the **One-Per-Category Partitioning (OPC)** problem.

All instances are:
- ✅ **reproducible** and sourced from [RANDOM.ORG](https://www.random.org/) *(integer seeds or value lists)*
- ✅ covered by **essential distribution types**: `uniform / non-uniform` *+4 others (see the "Selected instances" section)*

All solutions are:
- ✅ solved to **optimality** *(all subset sums equal or differ by at most 1 — achieving the theoretical optimum)*
- ✅ **independently verifiable** using the provided validation script

**Important:** all solutions are computed with an **original algorithm not included in the repository**.

## Problem

**One-Per-Category Partitioning (OPC)**

Given **C disjoint categories**, each containing **M items with weights**, the goal is to partition all items into **M subsets** such that:

* each subset contains **exactly one item from every category**,
* **each item is used exactly once** across all subsets, and
* the **subset weight sums are as balanced as possible**.

The problem is **NP-hard**—no polynomial-time algorithm can solve all instances optimally, unless P = NP.

**OPC** has practical applications in multiprocessor scheduling with diversity or resource constraints.

Ref.: [Grokipedia](https://grokipedia.com/page/balanced_number_partitioning#one-per-category-partitioning) • [Wikipedia](https://en.wikipedia.org/wiki/Balanced_number_partitioning#One-per-category_partitioning)

> **In commerce**, it can also model **balanced assortment composition** — **grouping heterogeneous items** (categories) **into homogeneous lots** (one item per category per lot).


## Benchmark

**Legend**
- **C** = Number of categories (c)
- **M** = Number of items per category (m)
- `c{C}-m{M}` = instance name (e.g. `c10-m100` → C=10, M=100)

**Reproducibility**
- Use `generate_opc_instance.php`

**Constraints**
- Partition all **C × M** items into **M** subsets
- Each subset contains **exactly 1 item** from every category
- Each item is used **exactly once** across all subsets

**Objective**
- All subset sums equal, or differ by at most 1 🟩
- Subset sum: either `floor(target)` or `ceil(target)`, where `target = sum of all items / M`

**Validation**
- Use `js_validate_opc_solution.html`

**Selected instances**

| #     | Instance   | Range        | Types                                | Optimal |
|-------|------------|--------------|--------------------------------------|---------|
| 1–6   | `c10-m100` | `[1-10,000]` | `uniform / non-uniform / (+4 others)`| 100% 🟩 |
| 7–8   | `c10-m1000`| `[1-10,000]` | `uniform / non-uniform`              | 100% 🟩 |
| 9–10  | `c100-m10` | `[1-1,000]`  | `uniform / non-uniform`              | 100% 🟩 |
| 11    | `c100-m10` | `[1-100,000]`| `uniform`                            | 100% 🟩 |
| 12–13 | `c20-m50`  | `[1-10,000]` | `uniform / non-uniform`              | 100% 🟩 |
| 14–15 | `c25-m25`  | `[1-10,000]` | `uniform / non-uniform`              | 100% 🟩 |

`+4 others` = `complementary`, `correlated`, `dominant`, `twin_trap` 

[+ Full list](js_validate_opc_solution_expected_output.md)

> 📜 **OPC — State of the Art (*late* 2026)**
>
> - **Exact solvers** are practical only for small instances (typically **C, M ≤ 10–20**).
> - **Heuristics** (e.g., layered LPT) scale well but **do not guarantee optimality** (tight ratio **2 − 1/m**).
>
> **Conclusion:** the **verified-optimal solutions** for the selected instances above — up to **C = 100**, **M = 1000**, **discrepancy ≤ 1** — **go beyond the practical limits** of exact solvers and the approximation guarantees of heuristics.

## License

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)

**Author**: [mllmso](https://orcid.org/0009-0005-3698-7366)

- ✅ Free to **share and adapt**
- ℹ️ **Attribution required** — give credit + link to license

Review the [Full Legal Code](https://creativecommons.org/licenses/by/4.0/legalcode.en)