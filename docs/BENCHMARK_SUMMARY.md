# 120-Run Benchmark Summary / 120 次对照评测详细数据

This document reports the full readability, fact-conservation, genre-robustness, and live API token/latency measurements from our 120-run controlled evaluation of `codex-human-speak v1.0`.

本文档汇总 `codex-human-speak v1.0` 在 120 次真实 Codex CLI 对照运行中的全部可读性、事实保真、体裁稳健性与服务端 API Token / 耗时统计。

---

## Experimental Protocol / 实验设计

- **Tasks:** 30 distinct real-world read-only engineering and research reporting tasks (15 English + 15 Chinese) spanning 5 genres: `architecture`, `code_review`, `benchmark`, `audit`, and `stats`.
- **Models:** `gpt-6.2-sol` (`model_reasoning_effort="medium"`) and `gpt-6.2-astra` (`model_reasoning_effort="high"`).
- **Arms:** Strictly isolated `Unmounted (Control)` vs. `Mounted codex-human-speak (Treatment)` — byte-identical prompts, `-c 'service_tier="default"'`, `-s read-only`, and all other prose/writing skills explicitly disabled in both arms.
- **Total Runs:** `30 tasks × 2 models × 2 arms = 120` real CLI runs (`60` matched pairs).
- **Hygiene & Triggers:** `120 / 120` exit code `0`; Control skill reads `0 / 60 (0%)`; Treatment implicit auto-triggers `60 / 60 (100%)`; upstream source-file mutations `0 / 46`.
- **Statistics:** Two-sided paired Wilcoxon signed-rank tests (`p`), Benjamini–Hochberg FDR correction (`BH-q`), and 10,000-resample paired bootstrap 95% confidence intervals (`seed = 42`).

---

## 1. Pooled Readability & Gate-0 Fact Fidelity (`60` Matched Pairs)

| Metric | Sol (`30p`) Ctrl → Mount | Astra (`30p`) Ctrl → Mount | Pooled (`60p`) Ctrl → Mount (`Δ`) | Pooled 95% CI | Wilcoxon `p` / `BH-q` | `W / T / L` |
|---|---:|---:|---:|---|---:|---:|
| Unified WMBE Clarity (0–1, ↑) | `0.7017 → 0.7452` (**`+0.0435`**) | `0.7112 → 0.7296` (**`+0.0184`**) | `0.7065 → 0.7374` (**`+0.0309`**) | `[+0.0118, +0.0504]` | **`0.0090`** / `0.0545` | `38 / 0 / 22` |
| Unbridged Context Jumps (%, ↓) | `53.02 → 44.68` (**`-8.34`**) | `51.89 → 45.89` (**`-5.99`**) | `52.45 → 45.29` (**`-7.17`**) | `[-10.68, -3.76]` | **`0.0004` / `0.0090`** | `40 / 2 / 18` |
| Paragraph Entity Closure (%, ↑) | `54.50 → 69.00` (**`+14.50`**) | `57.44 → 65.56` (**`+8.11`**) | `55.97 → 67.28` (**`+11.31`**) | `[+3.03, +19.72]` | **`0.0154`** / `0.0576` | `27 / 18 / 15` |
| Terminal Entity Grounding (%, ↑) | `74.94 → 82.33` (`+7.39`) | `77.44 → 82.78` (`+5.33`) | `76.19 → 82.56` (`+6.36`) | `[-0.53, +13.44]` | `0.1245` / `0.2750` | `24 / 20 / 16` |
| Connected Prose Share (%, ↑) | `84.40 → 91.82` (**`+7.42`**) | `90.41 → 91.34` (`+0.93`) | `87.40 → 91.58` (**`+4.18`**) | `[+0.46, +8.73]` | **`0.0157`** / `0.0576` | `33 / 12 / 15` |
| Telegraphic Bullet Lines (%, ↓) | `9.65 → 3.33` (`-6.31`) | `5.00 → 5.10` (`+0.10`) | `7.32 → 4.21` (**`-3.11`**) | `[-6.97, -0.03]` | `0.1250` / `0.2750` | `5 / 53 / 2` |
| Staccato Fragment Bursts (%, ↓) | `7.00 → 3.50` (**`-3.50`**) | `6.88 → 7.04` (`+0.16`) | `6.94 → 5.27` (`-1.67`) | `[-3.60, +0.27]` | `0.1452` / `0.2905` | `24 / 23 / 13` |
| Bare Sentence-Initial Pronouns (↓) | `0.03 → 0.03` | `0.13 → 0.00` (**`-0.13`**) | `0.08 → 0.02` (**`-0.07`**) | `[-0.17, +0.02]` | `0.3125` / `0.4044` | `4 / 55 / 1` |
| Hollow Summary Endings (↓) | `0.00 → 0.00` | `0.03 → 0.00` (**`-0.03`**) | `0.02 → 0.00` (**`-0.02`**) | `[-0.05, +0.00]` | `1.0000` / `1.0000` | `1 / 59 / 0` |
| Gate-0 Negative-Sign Integrity (%) | `100.00 → 100.00` | `100.00 → 100.00` | **`100.00 → 100.00`** | `[0.00, 0.00]` | `1.0000` | `0 / 60 / 0` |
| Gate-0 Numeric Traceability (%) | `99.57 → 99.68` | `99.27 → 99.37` | **`99.42 → 99.52`** | `[-0.03, +0.29]` | `0.3125` | `4 / 55 / 1` |
| Gate-0 Key Anchor Recall (%) | `81.00 → 79.33` | `71.30 → 71.83` | `76.15 → 75.58` | `[-2.74, +1.00]` | `0.7500` | `3 / 55 / 2` |

---

## 2. English (`30` Pairs) & Chinese (`30` Pairs) Readability Breakdown

| Language & Metric | Sol (`15p`) | Astra (`15p`) | Pooled (`30p`) | Pooled 95% CI | Wilcoxon `p` | `W / T / L` |
|---|---:|---:|---:|---|---:|---:|
| **EN** WMBE Clarity (clean, ↑) | `0.6092 → 0.6626` (**`+0.0534`**) | `0.6068 → 0.6366` (`+0.0297`) | `0.6080 → 0.6496` (**`+0.0415`**) | `[+0.0161, +0.0700]` | **`0.0071`** | `21 / 0 / 9` |
| **EN** WMBE Clarity (raw CLI, ↑) | `0.5985 → 0.6289` (`+0.0305`) | `0.5925 → 0.6216` (`+0.0290`) | `0.5955 → 0.6252` (**`+0.0298`**) | `[+0.0015, +0.0588]` | **`0.0497`** | `20 / 0 / 10` |
| **EN** Paragraph Entity Closure (%, ↑) | `50.67 → 70.11` (`+19.44`) | `51.56 → 60.00` (`+8.44`) | `51.11 → 65.06` (**`+13.94`**) | `[+2.83, +26.67]` | **`0.0433`** | `12 / 11 / 7` |
| **EN** Unbridged Context Jumps (%, ↓) | `68.42 → 64.66` (`-3.76`) | `71.23 → 59.91` (**`-11.32`**) | `69.82 → 62.29` (**`-7.54`**) | `[-12.59, -2.76]` | **`0.0058`** | `21 / 0 / 9` |
| **EN** Staccato Fragment Bursts (%, ↓) | `10.59 → 5.52` (**`-5.07`**) | `11.75 → 12.07` (`+0.32`) | `11.17 → 8.80` (`-2.37`) | `[-5.62, +0.83]` | `0.1696` | `16 / 5 / 9` |
| **ZH** Chinese WMBE Clarity Proxy (↑) | `0.7942 → 0.8278` (`+0.0336`) | `0.8156 → 0.8226` (`+0.0070`) | `0.8049 → 0.8252` (`+0.0203`) | `[-0.0082, +0.0488]` | `0.2206` | `17 / 0 / 13` |
| **ZH** Unbridged Context Jumps (%, ↓) | `37.62 → 24.70` (**`-12.93`, `q=0.030`**) | `32.54 → 31.88` (`-0.67`) | `35.08 → 28.29` (**`-6.80`**) | `[-11.61, -2.02]` | **`0.0146`** | `19 / 2 / 9` |
| **ZH** Paragraph Entity Closure (%, ↑) | `58.33 → 67.89` (`+9.56`) | `63.33 → 71.11` (`+7.78`) | `60.83 → 69.50` (`+8.67`) | `[-3.06, +20.39]` | `0.1428` | `15 / 7 / 8` |
| **ZH** `>65`-Char Run-On Sentences (%, ↓) | `4.39 → 4.45` (`+0.05`) | `9.03 → 5.47` (**`-3.56` / `-39.4%`**) | `6.71 → 4.96` (`-1.75`) | `[-4.14, +0.53]` | `0.2734` | `13 / 7 / 10` |

---

## 3. Consistent Readability Gain Across All 5 Reporting Genres (`12` Pairs / Genre)

| Genre | Clarity Ctrl → Mount (`Δ`) | `W / L` | Paragraph Closure (`Δ`) | Total Token Change |
|---|---:|---|---:|---:|
| `architecture` | `0.7190 → 0.7641` (**`+0.0451`**) | `9W / 3L` | `63.2% → 77.8%` (`+14.6 pp`) | `+1.5%` |
| `code_review` | `0.6388 → 0.6718` (**`+0.0330`**) | `6W / 4L` | `39.8% → 53.3%` (`+13.5 pp`) | `+19.1%` |
| `benchmark` | `0.7250 → 0.7573` (**`+0.0323`**) | `7W / 7L` | `59.6% → 76.9%` (`+17.3 pp`) | **`-18.4%`** |
| `audit` | `0.7004 → 0.7264` (**`+0.0260`**) | `8W / 4L` | `43.6% → 53.6%` (`+10.0 pp`) | `+9.1%` |
| `stats` | `0.7347 → 0.7532` (**`+0.0184`**) | `8W / 4L` | `70.3% → 70.8%` (`+0.6 pp`) | **`-11.5%`** |

---

## 4. Exact Server-Side API Token & Latency Audit (`120` Runs)

| Cost Metric (Mean / Task) | Sol (`30p`) Ctrl → Mount (`Δ%`) | Astra (`30p`) Ctrl → Mount (`Δ%`) | Pooled (`60p`) Ctrl → Mount (`Δ%`) | Pooled 95% CI | Wilcoxon `p` |
|---|---:|---:|---:|---|---:|
| Total API Tokens | `70,634 → 72,299` (`+2.4%`) | `72,776 → 65,925` (**`-9.4%`**) | `71,705 → 69,112` (**`-3.6%`**) | `[-9,583.5, +4,818.6]` | `0.2858` |
| Total Input Tokens | `69,758 → 71,327` (`+2.2%`) | `71,969 → 65,077` (**`-9.6%`**) | `70,863 → 68,202` (**`-3.8%`**) | `[-9,601.3, +4,674.9]` | `0.2825` |
| Cached Input Tokens | `52,830 → 54,844` (`+3.8%`) | `58,445 → 52,860` (**`-9.6%`**) | `55,637 → 53,852` (`-3.2%`) | `[-8,083.3, +5,173.4]` | `0.1138` |
| Uncached Input Tokens | `16,928 → 16,483` (**`-2.6%`**) | `13,524 → 12,217` (**`-9.7%`**) | `15,226 → 14,350` (**`-5.8%`**) | `[-2,590.4, +894.0]` | `0.3810` |
| Output Tokens (incl. reasoning) | `876.1 → 972.3` (`+11.0%`) | `807.9 → 848.4` (`+5.0%`) | `842.0 → 910.3` (`+8.1%`) | `[+11.1, +135.7]` | `0.0870` |
| Reasoning Output Tokens | `57.1 → 75.4` (`+32.2%`) | `23.2 → 33.2` (`+43.2%`) | `40.1 → 54.3` (`+35.4%`) | `[+5.7, +24.4]` | `0.0024` |
| Tool Calls / Task | `2.90 → 3.70` (`+27.6%`) | `2.67 → 3.07` (`+15.0%`) | `2.78 → 3.38` (`+21.6%`) | `[+0.2, +1.0]` | `0.0099` |
| End-to-End Latency (`wall_s`) | `37.82 → 40.19` (`+6.3%`) | `39.75 → 40.33` (`+1.5%`) | `38.78 → 40.26` (`+3.8%`, `+1.48s`) | `[-0.2, +3.3]` | `0.1876` |
