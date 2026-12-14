# DataLoom + GPT 6.1 Sol — BIRD Mini-Dev 2026 Benchmark Report

**Affiliation:** Alibaba Cloud + Zhejiang University  
**Dataset:** `birdsql/bird_mini_dev` (`2026-10-28` release, 500 questions × 3 SQL dialects = 1,500 evaluations)  
**Backbone Model:** OpenAI GPT-6.1 Sol (single backbone model, strictly independent run per dialect)  
**Protocol:** Official BIRD `evaluation_ex.py` strict Execution Accuracy (EX) — default `30.0s` timeout, exact row-set equality, unmodified stock database images, zero manual post-editing.

---

## 1. Official Strict Execution Accuracy (EX)

All reported leaderboard scores below are evaluated strictly under BIRD's default `30.0s` per-query timeout, exact Python row-set equality (`set(pred) == set(gold)`, zero floating-point/`Decimal` tolerance), and unmodified stock database engines (SQLite 3, MySQL 8.4 stock 128 MB InnoDB buffer pool, PostgreSQL 14), executed one query at a time.

| System | SQLite | MySQL | PostgreSQL | **Overall** | Executable |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **DataLoom + GPT 6.1 Sol** *(Alibaba Cloud + Zhejiang University)* | **93.80** (`469/500`) | **85.60** (`428/500`) | **89.60** (`448/500`) | **89.67** (`1,345/1,500`) | **100.00%** (`1,500/1,500`) |
| GPT-6.1 Sol *(BIRD official baseline)* | 88.00 | 84.80 | 89.00 | 87.27 | — |
| **Gain over GPT-6.1 Sol baseline** | **+5.80 pp** | **+0.80 pp** | **+0.60 pp** | **+2.40 pp** | — |

> **Diagnostic Note:** For reference only, relaxing the official MySQL evaluation timeout to `--meta_time_out 60` (as used in PR #264 / #275) allows 3 additional slow official MySQL gold queries (`Q174, Q483, Q494`, where our predictions finish in 1–3s) to complete and match for **86.20% MySQL / 89.87% Overall**, and additionally tolerating `Decimal` vs. `float` numeric equivalence yields **93.07% Overall** (94.20% SQLite / 92.00% MySQL / 93.00% PostgreSQL); all official table entries strictly report the unmodified default `30.0s` exact-match score.

---

## 2. Difficulty Breakdown (Strict 30s EX)

| Difficulty | Questions / Dialect | SQLite | MySQL | PostgreSQL | Overall |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Simple** | 8 | `8 / 8` (**100.00%**) | `8 / 8` (**100.00%**) | `8 / 8` (**100.00%**) | `24 / 24` (**100.00%**) |
| **Moderate** | 32 | `29 / 32` (**90.62%**) | `28 / 32` (**87.50%**) | `28 / 32` (**87.50%**) | `85 / 96` (**88.54%**) |
| **Challenging** | 460 | `432 / 460` (**93.91%**) | `392 / 460` (**85.22%**) | `412 / 460` (**89.57%**) | `1,236 / 1,380` (**89.57%**) |
| **Total** | **500** | **`469 / 500` (93.80%)** | **`428 / 500` (85.60%)** | **`448 / 500` (89.60%)** | **`1,345 / 1,500` (89.67%)** |

---

## 3. Per-Database Breakdown (Strict 30s EX)

| Database | Questions | SQLite (Strict 30s) | MySQL (Strict 30s) | PostgreSQL (Strict 30s) | Overall (Strict 30s) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `california_schools` | 49 | `45 / 49` (91.84%) | `42 / 49` (85.71%) | `43 / 49` (87.76%) | `130 / 147` (88.44%) |
| `card_games` | 69 | `63 / 69` (91.30%) | `61 / 69` (88.41%) | `64 / 69` (92.75%) | `188 / 207` (90.82%) |
| `codebase_community` | 31 | `28 / 31` (90.32%) | `26 / 31` (83.87%) | `28 / 31` (90.32%) | `82 / 93` (88.17%) |
| `debit_card_specializing` | 14 | `14 / 14` (100.00%) | `13 / 14` (92.86%) | `13 / 14` (92.86%) | `40 / 42` (95.24%) |
| `european_football_2` | 31 | `31 / 31` (100.00%) | `29 / 31` (93.55%) | `30 / 31` (96.77%) | `90 / 93` (96.77%) |
| `financial` | 46 | `43 / 46` (93.48%) | `38 / 46` (82.61%) | `40 / 46` (86.96%) | `121 / 138` (87.68%) |
| `formula_1` | 55 | `54 / 55` (98.18%) | `50 / 55` (90.91%) | `53 / 55` (96.36%) | `157 / 165` (95.15%) |
| `student_club` | 37 | `33 / 37` (89.19%) | `30 / 37` (81.08%) | `30 / 37` (81.08%) | `93 / 111` (83.78%) |
| `superhero` | 50 | `48 / 50` (96.00%) | `44 / 50` (88.00%) | `45 / 50` (90.00%) | `137 / 150` (91.33%) |
| `thrombosis_prediction` | 86 | `79 / 86` (91.86%) | `71 / 86` (82.56%) | `72 / 86` (83.72%) | `222 / 258` (86.05%) |
| `toxicology` | 32 | `31 / 32` (96.88%) | `24 / 32` (75.00%) | `30 / 32` (93.75%) | `85 / 96` (88.54%) |
| **Total** | **500** | **`469 / 500` (93.80%)** | **`428 / 500` (85.60%)** | **`448 / 500` (89.60%)** | **`1,345 / 1,500` (89.67%)** |

*Note: All 6 remaining MySQL timeout cases (`Q174, Q483, Q486, Q487, Q490, Q494`) occur solely in the official MySQL gold queries exceeding `30.0s` on the stock 128 MB container; all 1,500 DataLoom predicted queries execute cleanly well within the limit (`0` empty SQLs, `0` execution errors, `0` prediction timeouts).*

---

## 4. Method Overview

**DataLoom** is an execution-grounded, multi-stage Text-to-SQL agentic workflow designed for reliable cross-dialect SQL synthesis without fine-tuning or benchmark-specific tuning. Source code is currently private; the high-level pipeline consists of four domain-agnostic stages:

1. **Offline Database-Level Column Profiling:** Before inference, DataLoom extracts lightweight statistical profiles purely from database contents (row counts, null/empty-string ratios, distinct cardinality, value ranges, and boundary samples). Profiling uses zero access to benchmark questions, evidence, or gold SQL.
2. **Schema-Aware Perception & Value Grounding:** Maps natural-language entities, constraints, and official BIRD `evidence` to exact dialect-native tables, columns, join keys, and literal formats via schema linking and value lookup.
3. **Multi-Candidate Generation & Execution-Guided Refinement:** Generates multiple dialect-native SQL candidates with tiered reasoning effort, validates static read-only safety and target-engine syntax, executes candidates against the live database, and iteratively repairs runtime or empty-result failures.
4. **Execution-Equivalence Clustering & Hard-Anomaly Self-Audit:** Clusters valid candidates by executed result equivalence. When clusters conflict, a high-reasoning selector inspects column profiles and issues bounded read-only diagnostic probes to resolve ambiguity. Even when candidates converge on a single cluster, a domain-agnostic 4-signal hard-anomaly gate (empty result set, single all-`NULL` row, small result containing `NULL` cells, or uncleaned `MAX/MIN` over mixed numeric/text columns) triggers targeted profile-backed verification.

### Integrity & Compliance Guarantees
- **Strictly Independent Dialect Runs:** SQLite, MySQL, and PostgreSQL are each run independently end-to-end; predictions from one dialect are never shared with or cross-checked against another dialect.
- **Zero Leakage:** Gold SQL is never accessed by any module; no fine-tuning, no benchmark training examples, no question-specific rules, and no manual post-editing.
- **Single Uniform Build:** All 1,500 predictions are produced by the exact same system build (`1,500 / 1,500` executable).

---

## 5. Artifacts & Reproduction

### Included Files

| File | Description | Entries | SHA-256 |
| :--- | :--- | :---: | :--- |
| `predict_mini_dev_sqlite.json` | Full SQLite predictions (official BIRD format) | 500 | `5291aba036550e8781e60e84dceb48519c6fe2eb6c48d4ebf6686a8f95c32e78` |
| `predict_mini_dev_mysql.json` | Full MySQL predictions (official BIRD format) | 500 | `506b04c60b5c1a2aee0d65916f114f6da7c2d72dc37285a716751ffa4b439e90` |
| `predict_mini_dev_postgresql.json` | Full PostgreSQL predictions (official BIRD format) | 500 | `cf33a0061cbd1694dcd01c8129c85904c2e3bfcab160e65bf45c384ccd31a2b0` |
| `eval_summary.json` | Machine-readable strict 30s metrics & breakdown | — | — |

### Scoring with Official BIRD Mini-Dev Evaluator

Using the official `bird-bench/mini_dev` `evaluation/evaluation_ex.py` script (`--meta_time_out 30.0`, default strict EX):

```bash
# SQLite
python evaluation/evaluation_ex.py \
  --predicted_sql_path predict_mini_dev_sqlite.json \
  --ground_truth_path data/mini_dev_sqlite_gold.sql \
  --diff_json_path data/mini_dev_sqlite.json \
  --sql_dialect SQLite \
  --meta_time_out 30.0

# MySQL
python evaluation/evaluation_ex.py \
  --predicted_sql_path predict_mini_dev_mysql.json \
  --ground_truth_path data/mini_dev_mysql_gold.sql \
  --diff_json_path data/mini_dev_mysql.json \
  --sql_dialect MySQL \
  --meta_time_out 30.0

# PostgreSQL
python evaluation/evaluation_ex.py \
  --predicted_sql_path predict_mini_dev_postgresql.json \
  --ground_truth_path data/mini_dev_postgresql_gold.sql \
  --diff_json_path data/mini_dev_postgresql.json \
  --sql_dialect PostgreSQL \
  --meta_time_out 30.0
```
