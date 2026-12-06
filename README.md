# codex-human-speak

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <strong>Make Codex write clear, direct, human-readable explanations — with zero net token cost.</strong>
</p>

<p align="center">
  <img src="assets/cover.png" alt="codex-human-speak 120-Run Readability and Token Benchmark" width="100%" />
</p>

<p align="center">
  <img alt="Skill Size" src="https://img.shields.io/badge/Skill_Size-840_tokens_(o200k)-0284C7?style=flat-square" />
  <img alt="Benchmark" src="https://img.shields.io/badge/Benchmark-120_Real_CLI_Runs_(60_Pairs)-0D9488?style=flat-square" />
  <img alt="Net Token Cost" src="https://img.shields.io/badge/Net_Token_Cost--3.6%25_Pooled_(_-9.4%25_Astra_)-D97706?style=flat-square" />
  <img alt="Fact Conservation" src="https://img.shields.io/badge/Fact_Sign_Integrity-100%25_(120%2F120)-059669?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-475569?style=flat-square" />
</p>

---

## Why `codex-human-speak`?

Coding agents — especially at high reasoning effort — are great at reading repositories and running diagnostics, yet their final reports to humans often trigger five recurring reading-friction failures:

1. **Process-log dumps** that bury the root cause or bottom-line decision under tool traces.
2. **Telegraphic bullet scraps** missing subjects, verbs, or causal links, forcing readers to re-read.
3. **Unbridged context jumps** between adjacent sentences, plus bare sentence-initial pronouns (`This / It / 这 / 该`) after multi-entity sentences.
4. **Hollow summary endings** (`Overall, these findings highlight...`, `综上所述……`) that pad length without grounding in a concrete file, number, or next step.
5. **Robotic cadence** — either staccato chains of choppy fragments or monotone walls of mid-length clauses.

`codex-human-speak` packs five evidence-backed discourse principles (bottom-line first, connected Anchor–Elaboration prose, explicit adjacent-sentence entity bridges, entity-grounded paragraph closure, and Gate-0 zero-drift numeric/path fidelity) into a **single 840-token (`3.5 KB`) bilingual skill** that works natively in Codex CLI for both **English** and **Chinese**.

---

## Quick Install

### Option 1: Global Install (Recommended — active across all repositories)

**macOS / Linux:**
```bash
git clone https://github.com/chengqing198-lang/codex-human-speak.git
mkdir -p ~/.codex/skills
cp -r codex-human-speak/skills/codex-human-speak ~/.codex/skills/
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/chengqing198-lang/codex-human-speak.git
New-Item -ItemType Directory -Force -Path "$HOME\.codex\skills" | Out-Null
Copy-Item -Recurse -Force ".\codex-human-speak\skills\codex-human-speak" "$HOME\.codex\skills\"
```

### Option 2: Project-Local Install (Scoped to one repository)

Copy `skills/codex-human-speak/` into `<your-repo>/.agents/skills/codex-human-speak/`.

### Usage

- **Automatic (Implicit Trigger):** Just ask Codex to explain a bug, summarize benchmark results, audit code, or brief you on an experiment. In our 120-run controlled test, Codex automatically discovered and loaded `codex-human-speak` on **60 / 60 (100%)** treatment runs with zero explicit prompt hint.
- **Explicit Trigger:** Mention `$codex-human-speak` in your prompt whenever you want to guarantee activation on short ad-hoc replies.

---

## 120-Run Controlled Benchmark: Readability & Token Cost

We evaluated `codex-human-speak v1.0` across **30 real read-only engineering and research reporting tasks** (`15` English + `15` Chinese, covering 5 genres: architecture, code review, benchmarks, audits, and statistics) × **2 models** (`gpt-6.2-sol` at `medium` effort and `gpt-6.2-astra` at `high` effort) × **2 strictly isolated arms** (`Unmounted Control` vs. `Mounted Treatment`) = **120 real Codex CLI runs (`60` matched pairs)**, all under `-c 'service_tier="default"'` and `-s read-only`.

- **Execution & Isolation:** `120 / 120` exit code `0`; Control skill reads `0 / 60 (0%)`; Treatment implicit auto-triggers `60 / 60 (100%)`.
- **Statistical Inference:** Two-sided paired Wilcoxon signed-rank tests (`p`), Benjamini–Hochberg FDR correction (`BH-q`), and 10,000-resample paired bootstrap 95% confidence intervals (`seed = 42`).

### 1. Readability & Fact Conservation (All 60 Matched Pairs / 120 Runs)

| Metric | Sol (`30p`) Ctrl → Mount | Astra (`30p`) Ctrl → Mount | Pooled (`60p`) Ctrl → Mount (`Δ`) | Pooled 95% CI | Wilcoxon `p` / `BH-q` | Win/Tie/Loss |
|---|---:|---:|---:|---|---:|---:|
| **Unbridged Context Jumps (%, ↓)** | `53.02 → 44.68` (**`-8.34`**) | `51.89 → 45.89` (**`-5.99`**) | `52.45 → 45.29` (**`-7.17 pp` / `-13.7%`**) | `[-10.68, -3.76]` | **`p = 0.0004` / `q = 0.0090`** | `40 / 2 / 18` |
| **Unified WMBE Clarity (0–1, ↑)** | `0.7017 → 0.7452` (**`+0.0435`**) | `0.7112 → 0.7296` (**`+0.0184`**) | `0.7065 → 0.7374` (**`+0.0309` / `+4.4%`**) | `[+0.0118, +0.0504]` | **`p = 0.0090`** / `q = 0.0545` | `38 / 0 / 22` |
| **Paragraph Entity Closure (%, ↑)** | `54.50 → 69.00` (**`+14.50`**) | `57.44 → 65.56` (**`+8.11`**) | `55.97 → 67.28` (**`+11.31 pp`**) | `[+3.03, +19.72]` | **`p = 0.0154`** / `q = 0.0576` | `27 / 18 / 15` |
| **Connected Prose Share (%, ↑)** | `84.40 → 91.82` (**`+7.42`**) | `90.41 → 91.34` (`+0.93`) | `87.40 → 91.58` (**`+4.18 pp`**) | `[+0.46, +8.73]` | **`p = 0.0157`** / `q = 0.0576` | `33 / 12 / 15` |
| **Telegraphic Bullet Lines (%, ↓)** | `9.65 → 3.33` (**`-6.31`**) | `5.00 → 5.10` (`+0.10`) | `7.32 → 4.21` (**`-3.11 pp` / `-42.5%`**) | `[-6.97, -0.03]` | `p = 0.1250` | `5 / 53 / 2` |
| **Staccato Fragment Bursts (%, ↓)** | `7.00 → 3.50` (**`-50.0%`**) | `6.88 → 7.04` (`+0.16`) | `6.94 → 5.27` (`-1.67 pp`) | `[-3.60, +0.27]` | `p = 0.1452` | `24 / 23 / 13` |
| **Bare Sentence-Initial Pronouns (↓)** | `0.03 → 0.03` | `0.13 → 0.00` (**`-100%`**) | `0.08 → 0.02` (**`-80.0%`**) | `[-0.17, +0.02]` | `p = 0.3125` | `4 / 55 / 1` |
| **Hollow Summary Endings (↓)** | `0.00 → 0.00` | `0.03 → 0.00` (**`-100%`**) | `0.02 → 0.00` (**`-100%`**) | `[-0.05, +0.00]` | `p = 1.0000` | `1 / 59 / 0` |
| **Gate-0 Negative-Sign Integrity (↑)** | `100.0% → 100.0%` | `100.0% → 100.0%` | **`100.0%` (`120 / 120`)** | `[0.00, 0.00]` | `p = 1.0000` | `0 / 60 / 0` |
| **Gate-0 Numeric Traceability (↑)** | `99.57% → 99.68%` | `99.27% → 99.37%` | **`99.42% → 99.52%`** (`+0.10 pp`) | `[-0.03, +0.29]` | `p = 0.3125` | `4 / 55 / 1` |

- **Bilingual Breakdown:**
  - **English (`30` pairs):** WMBE clarity rises **`0.6080 → 0.6496` (`+0.0415` / `+6.8%`, `p = 0.0071`, `21W/9L`)**; paragraph entity closure rises **`+13.94 pp` (`p = 0.0433`)**; unbridged transitions drop **`-7.54 pp` (`p = 0.0058`)** (`Astra EN -11.32 pp, p = 0.0054`).
  - **Chinese (`30` pairs):** Unbridged transitions drop **`35.08% → 28.29%` (`-6.80 pp` / `-19.4%`, `p = 0.0146`, `19W/9L`)**, led by `Sol ZH` (**`-12.93 pp` / `-34.4%`, `p = 0.0020`, `BH-q = 0.0302`, `13W/2L`**); paragraph closure rises **`+8.67 pp`**; `>65`-char run-on sentences drop **`-26.1%`** (`Astra ZH -39.4%`).
- **5 / 5 Reporting Genres Improved:** Architecture (`+0.0451`), Code Review (`+0.0330`), Benchmarks (`+0.0323`), Audits (`+0.0260`), and Statistics (`+0.0184`).

### 2. Live API Token & Latency Cost (Exact Server-Side `--json` Telemetry, 120 Runs)

| Cost Metric (Mean / Task) | Sol (`30p`) Ctrl → Mount (`Δ%`) | Astra (`30p`) Ctrl → Mount (`Δ%`) | Pooled (`60p`) Ctrl → Mount (`Δ%`) | Pooled 95% CI | Wilcoxon `p` |
|---|---:|---:|---:|---|---:|
| **Total API Tokens** | `70,634 → 72,299` (`+2.4%`) | `72,776 → 65,925` (**`-9.4%`**) | `71,705 → 69,112` (**`-3.6%`**) | `[-9,584, +4,819]` | `p = 0.2858` |
| **Uncached Input Tokens** | `16,928 → 16,483` (**`-2.6%`**) | `13,524 → 12,217` (**`-9.7%`**) | `15,226 → 14,350` (**`-5.8%`**) | `[-2,590, +894]` | `p = 0.3810` |
| **Cached Input Tokens** | `52,830 → 54,844` (`+3.8%`) | `58,445 → 52,860` (**`-9.6%`**) | `55,637 → 53,852` (`-3.2%`) | `[-8,083, +5,173]` | `p = 0.1138` |
| **Output Tokens (incl. reasoning)** | `876.1 → 972.3` (`+11.0%`) | `807.9 → 848.4` (`+5.0%`) | `842.0 → 910.3` (`+8.1%`, `+68 tok`) | `[+11, +136]` | `p = 0.0870` |
| **End-to-End Latency (`wall_s`)** | `37.82s → 40.19s` (`+6.3%`) | `39.75s → 40.33s` (`+1.5%`) | `38.78s → 40.26s` (`+3.8%`, `+1.48s`) | `[-0.2s, +3.3s]` | `p = 0.1876` |

- **Static Footprint:** `3,520` bytes (`481` words / **`840` tokens `o200k_base`** / `867` tokens `cl100k_base`). Idle skill-catalog discovery adds only **`~125` tokens (`<0.9%`)** when unused.
- **Why Net Tokens Slightly Dropped (`-3.6%`):** Structuring the final response cleanly prevents rambling multi-pass re-checks during synthesis, saving an average of **`6,851` tokens per task on Astra (`-9.4%`)** and **`2,593` tokens per task overall (`-3.6%`)** while adding only `+1.48s` (`p = 0.188`, statistically indistinguishable from zero).

See [docs/BENCHMARK_SUMMARY.md](docs/BENCHMARK_SUMMARY.md) for the full genre and bilingual breakdown.

---

## Before vs. After Snippets

### English Briefing (`gpt-6.2-astra`, Code Edge-Case Audit)

- **Unmounted (Control)** — *Clarity `0.561` · Closure `25%` · `133,994` tokens (`60.2s`)*:
  > **P0 — Align reward decisions.** In `grade.py`, `measure_submission` compares the draft and revision after collapsing whitespace. Zero legacy boundaries automatically satisfy capacity. Otherwise, retention passes when `slot_retention_rate + 1e-9 >= retention_floor`. `apply_gates` requires changed text, capacity, and `clarity_gain > threshold`. An exact tie fails. ...
- **Mounted (`codex-human-speak`)** — *Clarity **`0.728 (+0.167)`** · Closure **`100%`** · **`107,175` tokens (`-20.0%`, `55.3s`)***:
  > An unchanged draft can pass the CLI’s working-memory gate, while Phase 1B always denies it reward.
  >
  > **First, align the gate decisions.** In `grade.py`, `measure_submission` ignores whitespace-only changes and passes capacity when there are no legacy boundaries or when `slot_retention_rate + 1e-9 >= retention_floor`. ...

### Chinese Briefing (`gpt-6.2-astra`, Multi-Country Risk Summary)

- **Unmounted (Control)** — *ZH Clarity `0.728` · Closure `25%` · Unbridged `28.6%` · `88,751` tokens*:
  > **20国保护区周界风险与监测简报**
  > 表列20国的保护区0—5公里周界带合计777.2万平方公里……若看风险集中程度，法国最突出。其模型适用域（AOA）内的显绿面积中，84.3%属高风险……对于这些地段，仅凭现有模型难以判断风险高低。
- **Mounted (`codex-human-speak`)** — *ZH Clarity **`0.911 (+0.183)`** · Closure **`100%`** · Unbridged **`8.3% (-71%)`** · **`74,025` tokens (`-16.6%`)***:
  > 美国的显绿高侵蚀风险面积最大，法国的风险最集中。表中20国的保护区周界带（0—5公里）共约777.2万平方公里……法国应优先在显绿地段实地核查侵蚀，美国和俄罗斯则可按高风险区的范围安排巡查与修复。

Read the complete unedited English and Chinese side-by-side transcripts in [docs/BEFORE_AFTER_EXAMPLES.md](docs/BEFORE_AFTER_EXAMPLES.md).

---

## Repository Structure

```text
codex-human-speak/
├── README.md                              # English documentation
├── README.zh-CN.md                        # Chinese documentation (简体中文)
├── LICENSE                                # MIT License
├── assets/
│   └── cover.png                          # 120-run readability & token cost benchmark cover
├── docs/
│   ├── BENCHMARK_SUMMARY.md               # Detailed 120-run readability & token audit tables
│   └── BEFORE_AFTER_EXAMPLES.md           # Full unedited EN & ZH Before vs. After comparisons
└── skills/
    └── codex-human-speak/
        ├── SKILL.md                       # The 840-token bilingual Codex skill (v1.0)
        └── agents/
            └── openai.yaml                # Codex skill UI metadata
```

## License

[MIT](LICENSE)
