# DataLoom + GPT 6.1 Sol — BIRD Mini-Dev 2026 Benchmark Report

**Affiliation:** Alibaba Cloud + Zhejiang University  
**Dataset:** `birdsql/bird_mini_dev` (`2026-10-28` release, 500 questions × 3 SQL dialects = 1,500 evaluations)  
**Backbone Model:** OpenAI GPT-6.1 Sol (single backbone model, strictly independent run per dialect)  
**Protocol:** Official BIRD `evaluation_ex.py` strict Execution Accuracy (EX) — default `30.0s` timeout, exact row-set equality, unmodified stock database schemas/data, zero manual post-editing.

---

## 1. Official Strict Execution Accuracy (EX)

All reported leaderboard scores below are evaluated strictly under BIRD's default `30.0s` per-query timeout, exact Python row-set equality (`set(pred) == set(gold)`, zero floating-point/`Decimal` tolerance), and unmodified stock SQLite 3, MySQL 8.4, and PostgreSQL 14 databases, executed one query at a time.

| System | SQLite | MySQL | PostgreSQL | **Overall** | Executable |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **DataLoom + GPT 6.1 Sol** *(Alibaba Cloud + Zhejiang University)* | **93.80** (`469/500`) | **89.00** (`445/500`) | **92.00** (`460/500`) | **91.60** (`1,374/1,500`) | **100.00%** (`1,500/1,500`) |
| GPT-6.1 Sol *(BIRD official baseline)* | 88.00 | 84.80 | 89.00 | 87.27 | — |
| **Gain over GPT-6.1 Sol baseline** | **+5.80 pp** | **+4.20 pp** | **+3.00 pp** | **+4.33 pp** | — |

---

## 2. Difficulty Breakdown (Strict 30s EX)

| Difficulty | Questions / Dialect | SQLite | MySQL | PostgreSQL | Overall |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Simple** | 8 | `8 / 8` (**100.00%**) | `8 / 8` (**100.00%**) | `8 / 8` (**100.00%**) | `24 / 24` (**100.00%**) |
| **Moderate** | 32 | `29 / 32` (**90.62%**) | `28 / 32` (**87.50%**) | `28 / 32` (**87.50%**) | `85 / 96` (**88.54%**) |
| **Challenging** | 460 | `432 / 460` (**93.91%**) | `409 / 460` (**88.91%**) | `424 / 460` (**92.17%**) | `1265 / 1380` (**91.67%**) |
| **Total** | **500** | **`469 / 500` (93.80%)** | **`445 / 500` (89.00%)** | **`460 / 500` (92.00%)** | **`1,374 / 1,500` (91.60%)** |

---

## 3. Per-Database Breakdown (Strict 30s EX)

| Database | Questions | SQLite (Strict 30s) | MySQL (Strict 30s) | PostgreSQL (Strict 30s) | Overall (Strict 30s) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `california_schools` | 49 | `45 / 49` (91.84%) | `44 / 49` (89.80%) | `45 / 49` (91.84%) | `134 / 147` (91.16%) |
| `card_games` | 69 | `63 / 69` (91.30%) | `61 / 69` (88.41%) | `64 / 69` (92.75%) | `188 / 207` (90.82%) |
| `codebase_community` | 31 | `28 / 31` (90.32%) | `26 / 31` (83.87%) | `28 / 31` (90.32%) | `82 / 93` (88.17%) |
| `debit_card_specializing` | 14 | `14 / 14` (100.00%) | `13 / 14` (92.86%) | `13 / 14` (92.86%) | `40 / 42` (95.24%) |
| `european_football_2` | 31 | `31 / 31` (100.00%) | `31 / 31` (100.00%) | `31 / 31` (100.00%) | `93 / 93` (100.00%) |
| `financial` | 46 | `43 / 46` (93.48%) | `40 / 46` (86.96%) | `41 / 46` (89.13%) | `124 / 138` (89.86%) |
| `formula_1` | 55 | `54 / 55` (98.18%) | `51 / 55` (92.73%) | `54 / 55` (98.18%) | `159 / 165` (96.36%) |
| `student_club` | 37 | `33 / 37` (89.19%) | `31 / 37` (83.78%) | `32 / 37` (86.49%) | `96 / 111` (86.49%) |
| `superhero` | 50 | `48 / 50` (96.00%) | `46 / 50` (92.00%) | `47 / 50` (94.00%) | `141 / 150` (94.00%) |
| `thrombosis_prediction` | 86 | `79 / 86` (91.86%) | `73 / 86` (84.88%) | `74 / 86` (86.05%) | `226 / 258` (87.60%) |
| `toxicology` | 32 | `31 / 32` (96.88%) | `29 / 32` (90.62%) | `31 / 32` (96.88%) | `91 / 96` (94.79%) |
| **Total** | **500** | **`469 / 500` (93.80%)** | **`445 / 500` (89.00%)** | **`460 / 500` (92.00%)** | **`1,374 / 1,500` (91.60%)** |

*Note: All 1,500 DataLoom predicted queries execute cleanly well within the `30.0s` limit (`0` empty SQLs, `0` execution errors, `0` prediction timeouts); only 1 official MySQL gold query (`Q487` in `toxicology`) exceeded `30.0s` during local evaluation.*

---

## 4. Method Overview

**DataLoom** is an execution-grounded, multi-stage Text-to-SQL agentic workflow designed for reliable cross-dialect SQL synthesis without fine-tuning or benchmark-specific tuning. Source code is currently private; the high-level pipeline consists of four domain-agnostic stages:

1. **Offline Database-Level Column Profiling:** Before inference, DataLoom extracts lightweight statistical profiles purely from database contents (row counts, null/empty-string ratios, distinct cardinality, value ranges, and boundary samples). Profiling uses zero access to benchmark questions, evidence, or gold SQL.
2. **Schema-Aware Perception & Value Grounding:** Maps natural-language entities, constraints, and official BIRD `evidence` to exact dialect-native tables, columns, join keys, and literal formats via schema linking and value lookup.
3. **Multi-Candidate Generation & Execution-Guided Refinement:** Generates multiple dialect-native SQL candidates with tiered reasoning effort and dialect-native numeric precision rules (explicit floating-point casting for unrounded ratios/averages vs. fixed-point `ROUND` when rounding is requested), validates static read-only safety and target-engine syntax, executes candidates against the live database, and iteratively repairs runtime or empty-result failures.
4. **Execution-Equivalence Clustering & Hard-Anomaly Self-Audit:** Clusters valid candidates by executed result equivalence. When clusters conflict, a high-reasoning selector inspects column profiles and issues bounded read-only diagnostic probes to resolve ambiguity. Even when candidates converge on a single cluster, a domain-agnostic 4-signal hard-anomaly gate (empty result set, single all-`NULL` row, small result containing `NULL` cells, or uncleaned `MAX/MIN` over mixed numeric/text columns) triggers targeted profile-backed verification.

### Integrity & Compliance Guarantees
- **Strictly Independent Dialect Runs:** SQLite, MySQL, and PostgreSQL are each run independently end-to-end.
- **Zero Leakage:** No fine-tuning, no benchmark training examples, no question-specific rules, and no manual post-editing.
- **100% Executable Predictions:** All 1,500 submitted queries execute cleanly without errors (`1,500 / 1,500` executable).

---

## 5. Artifacts & Reproduction

### Included Files

| File | Description | Entries | SHA-256 |
| :--- | :--- | :---: | :--- |
| `predict_mini_dev_sqlite.json` | Full SQLite predictions (official BIRD format) | 500 | `5291aba036550e8781e60e84dceb48519c6fe2eb6c48d4ebf6686a8f95c32e78` |
| `predict_mini_dev_mysql.json` | Full MySQL predictions (official BIRD format) | 500 | `801a4ceb4841df85ff68bab9b6b9319c17a45d4c5688ac56b91d77c33c02dd7f` |
| `predict_mini_dev_postgresql.json` | Full PostgreSQL predictions (official BIRD format) | 500 | `11e5cb2d7f08705eddcc05aaaaa9427a6a71f491ea3c693cf96b598261b8b120` |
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
