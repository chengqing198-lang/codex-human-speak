# Unedited Before vs. After Examples / 挂载前后未删改全文对照

All responses below are taken verbatim from our 120-run controlled Codex CLI benchmark (with only internal IDE file-citation metadata tags removed for clean Markdown display).

以下回复全部摘自 120 次真实对照实验的未删改原始输出（仅剔除了内部引用芯片元数据标记以便干净阅读）。

---

## Example 1 (English · Code Edge-Case Review · `gpt-6.2-astra`)

### Unmounted (Control)
> **Metrics:** `WMBE Clarity = 0.5611` · `Paragraph Closure = 25%` · `Total Tokens = 133,994` · `Wall Time = 60.2s`

**P0 — Align reward decisions.** In `grade.py`, `measure_submission` compares the draft and revision after collapsing whitespace. Zero legacy boundaries automatically satisfy capacity. Otherwise, retention passes when `slot_retention_rate + 1e-9 >= retention_floor`. `apply_gates` requires changed text, capacity, and `clarity_gain > threshold`. An exact tie fails. Reward also requires the legacy conservation, cadence, and terminal-DAG gates. The CLI’s `main` can pass an unchanged draft at its memory gate. It accepts gain `>= -0.02` **or** revised clarity `>= 0.65`, so even a large decline can pass. Share the verifier predicate for Phase 1B comparisons and report the CLI surface audit separately.

**P0 — Gate before rounding.** CLI `evaluate_prose_text` rounds metrics, then `main` rounds the clarity difference again. A near miss can become a passing tie. At defaults, IQR `4.0`, staccato `0.35`, and terminal grounding `0.80` each pass at equality. Hollow-ending count must equal zero and the surface verdict must equal `"PASS"`. Compare full-precision values and round only for JSON. Test each numeric cutoff just below, at, and just above equality.

**P1 — Resolve missing grounding and short-text behavior.** With no multi-sentence paragraph, `prepare` sets `dag_sink_grounding` to `0`; CLI `evaluate_prose_text` sets it to `1` and defaults terminal grounding to `1`. Both omit unobserved grounding from clarity, but calibrated heads still consume the feature. Use the calibration-compatible verifier default and expose the opportunity count. Micro scoring starts at sentence two and macro scoring at seven. The CLI alone skips single-sentence paragraphs under six words lacking final `.`, `!`, or `?`. Align that filter and test 0, 1, 2, 6, and 7 sentences.

**P1 — Share lexical rules.** CLI `GENERIC` contains the fused token `evidencetaken`. Split it into `evidence` and `taken`, then share `EXCLUDED` so generic words cannot supply false grounding or quantity-context matches. Also align `BRIDGE` and hollow detection. The CLI recognizes extra bridges such as “even so” and flags a hollow opener **or** empty terms. Phase 1B requires both for slot pollution.

### Mounted (`codex-human-speak`)
> **Metrics:** `WMBE Clarity = 0.7277 (+0.1666)` · `Paragraph Closure = 100% (+75 pp)` · `Total Tokens = 107,175 (-20.0%)` · `Wall Time = 55.3s (-4.9s)`

An unchanged draft can pass the CLI’s working-memory gate, while Phase 1B always denies it reward.

**First, align the gate decisions.** In `grade.py`, `measure_submission` ignores whitespace-only changes and passes capacity when there are no legacy boundaries or when `slot_retention_rate + 1e-9 >= retention_floor`. `apply_gates` requires changed text, capacity, and `clarity_gain > threshold`. Equality fails. Reward also requires the legacy Gate-0, cadence, and terminal-DAG gates. In `wmbe_and_gate0_cli.py`, `main` accepts `clarity_gain >= -0.02` **or** revised clarity `>= 0.65`, with no change or retention requirement. Even a large loss passes this gate if revised clarity reaches `0.65`. The CLI checks rounded metrics and rounds the gain again. Share the Phase 1B predicate for verifier mode and round only for display. Test equality and both sides of each cutoff, including the CLI defaults of IQR `>= 4.0`, staccato `<= 0.35`, terminal grounding `>= 0.80`, and hollow count `== 0`.

**Next, pin down short-text behavior.** With no multi-sentence paragraph, `dualscale_wmbe.py::prepare` sets `dag_sink_grounding` to `0.0`, while CLI `evaluate_prose_text` reports `1.0`. Both omit grounding from clarity when there are zero opportunities, but calibrated predictions still consume the feature. The CLI also defaults `terminal_entity_grounding_rate` to `1.0`, satisfying that cutoff without an observed closing link. Match the calibrated feature default and report the opportunity count alongside terminal status. Test empty text (clarity `0`), one sentence (decoding only), two sentences (first micro boundary), and six versus seven sentences (first macro boundary at seven). Include a five-word unpunctuated paragraph, which the CLI skips.

**Then fix token and closure rules.** CLI `GENERIC` contains the fused token `evidencetaken`. Split it into `evidence` and `taken`, then test `EXCLUDED` in both sentence scoring and Gate-0 entity matching. Also reconcile the hollow predicates. Phase 1B requires a `HOLLOW` match **and** no eligible terms. The CLI uses **or**, so a concrete closing sentence beginning “Overall” can trigger its hollow-ending veto. Share the vocabulary and test that sentence explicitly.

---

## Example 2 (English · Cross-Validation & Field Priorities · `gpt-6.2-sol`)

### Unmounted (Control)
> **Metrics:** `WMBE Clarity = 0.5908` · `Paragraph Closure = 25%` · `Unbridged = 61.8%` · `Total Tokens = 92,270` · `Wall Time = 46.6s`

## Protected-area edge monitoring briefing

Start field monitoring in temperate biomes, where three biomes account for 77% of the 2.23 million km² classified as high-risk green illusion within 5 km of protected areas. In parallel, establish baseline plots in tropical dry forests, which have the largest area beyond the models’ area of applicability (AOA).

**Model performance.** Across all observations in 2° spatial blocks, M1 (alien species) had the strongest discrimination (ROC AUC 0.881) and lowest Brier score (0.130). M2a (plants, narrow definition) followed on discrimination (0.861) and had the lowest calibration error (10-bin ECE 0.014). M2b (multiple taxa, narrow definition) had weaker discrimination (0.770) and the highest calibration error (0.080). M3 (rapid turnover) had the weakest discrimination (0.699), with ECE of 0.042. The ROC AUC ranking held with 5° blocks. In the 0–5 km belt, M3’s ROC AUC dropped to 0.658 and M2b’s ECE rose to 0.099, making field checks especially important for those predictions.

**Risk and coverage.** Temperate broadleaf and mixed forests have the largest high-risk footprint (733,316 km²). Temperate grasslands, savannas and shrublands contribute 597,708 km², while temperate conifer forests have the highest high-risk share of green area within the AOA (55.7%, versus 48.1% in temperate grasslands). Outside the AOA, the largest gaps are tropical and subtropical dry broadleaf forests (448,101 km², 59% of their belt), deserts and xeric shrublands (380,767 km²), and tropical and subtropical moist broadleaf forests (365,929 km²). Both tropical forest biomes record zero mapped high-risk area, so field surveys are needed to establish conditions in their uncovered areas.

**Field priorities.** Put the first repeat-survey plots in temperate broadleaf and mixed forests for their large footprint, and in temperate conifer forests and grasslands for their high concentration of flagged sites. Pair green edge plots with reference plots and track native and alien species composition over time. Start baseline sampling outside the AOA in tropical dry forests, then sample deserts on both sides of the AOA boundary, given their substantial mapped risk and coverage gap.

### Mounted (`codex-human-speak`)
> **Metrics:** `WMBE Clarity = 0.7629 (+0.1721)` · `Paragraph Closure = 100% (+75 pp)` · `Unbridged = 31.3% (-49%)` · `Total Tokens = 55,078 (-40.3%)` · `Wall Time = 36.9s (-9.7s)`

Start ground monitoring in temperate forests and grasslands, with a parallel effort in tropical dry forests and deserts. The temperate biomes contain the largest mapped areas where greenness may conceal biodiversity erosion. Tropical dry forests and deserts have the largest areas outside the models’ area of applicability (AOA), where field surveys can fill coverage gaps.

Across all sites in 2° spatial block cross-validation, M1 had the highest ROC-AUC (0.881), followed by M2a (0.861), M2b (0.770) and M3 (0.699). M2a had the highest precision–recall AUC (0.880 versus 0.781 for M1), although outcome prevalence varied across models. M2a had the lowest calibration error (ECE 0.014), and M1 had the lowest Brier score (0.130). M2b had the highest calibration error (0.080), and M3 had the highest Brier score (0.218). At 5°, the ROC-AUC ranking held and calibration error fell for three models, with M3 the exception. In the 0–5 km belt at 2°, M3’s ROC-AUC fell to 0.658 and M2b’s calibration error rose to 0.099.

Globally, the 0–5 km belt contains 2.23 million km² of mapped high-risk green-illusion area and 2.38 million km² outside the AOA. Temperate broadleaf and mixed forests lead in high-risk area (733,316 km²), followed by temperate grasslands, savannas and shrublands (597,708 km²), then temperate conifer forests (379,415 km²). Conifer forests have the highest high-risk share of green area within the AOA (55.7%), followed by temperate grasslands (48.1%). The largest blind spots are tropical and subtropical dry broadleaf forests (448,101 km²), deserts and xeric shrublands (380,767 km²), and tropical and subtropical moist broadleaf forests (365,929 km²).

Place the first repeat plots in the three temperate priorities and track native and alien species composition alongside greenness. In parallel, establish baseline plots outside the AOA, starting in tropical dry forests and deserts, then extending to tropical moist forests. Deserts merit both efforts because they also contain 201,509 km² of mapped high-risk area. Keep outside-AOA land flagged as unknown in Target 3 reporting until field evidence supports a classification.

---

## Example 3 (中文 · 20 国风险与监测简报 · `gpt-6.2-astra`)

### 未挂载（Control）
> **指标：** `ZH-WMBE = 0.7280` · `段落闭环 = 25%` · `无桥接跳步 = 28.6%` · `总 Token = 88,751` · `耗时 = 46.9s`

**20国保护区周界风险与监测简报**

表列20国的保护区0—5公里周界带合计777.2万平方公里，美国、俄罗斯、加拿大和澳大利亚占72.9%。显绿但侵蚀风险高的周界共220.4万平方公里，其中美国98.5万、俄罗斯35.7万、加拿大27.8万，三国占73.5%。若看风险集中程度，法国最突出。其模型适用域（AOA）内的显绿面积中，84.3%属高风险，达19.3万平方公里。哈萨克斯坦的相应比例也达57.9%。

监测缺口既要看覆盖率，也要看遗漏面积。法国、德国等国的AOA覆盖率超过99%，伊朗仅55.7%，为20国最低，哈萨克斯坦为66.6%。俄罗斯虽覆盖72.9%，域外周界仍达36.6万平方公里，是20国中面积最大的模型盲区。对于这些地段，仅凭现有模型难以判断风险高低。

按已验证正向溢出面积占本国总周界面积计算，新西兰以41.4%居首，澳大利亚为27.3%，加拿大为21.5%，美国和法国分别为5.6%和4.6%。加拿大同时拥有26.8万平方公里已验证正向溢出区和27.8万平方公里显绿高风险区，两类地段需要不同的管理措施。

建议美、俄、加优先核查大片高风险周界，法国重点复核显绿地段，将实地生态状况纳入成效考核。伊朗、哈萨克斯坦应在模型覆盖薄弱的生态类型增设样点，俄罗斯另需按域外面积安排调查力量。新西兰、澳大利亚和加拿大可长期跟踪已验证的正向溢出区，检验成效能否持续，再决定哪些管护做法值得推广。

### 挂载 `codex-human-speak`（Treatment）
> **指标：** `ZH-WMBE = 0.9108 (+0.1828)` · `段落闭环 = 100% (+75 pp)` · `无桥接跳步 = 8.3% (-71%)` · `总 Token = 74,025 (-16.6%)` · `耗时 = 46.7s`

美国的显绿高侵蚀风险面积最大，法国的风险最集中。表中20国的保护区周界带（0—5公里）共约777.2万平方公里，美国、俄罗斯、加拿大和澳大利亚合占72.9%。在全部约220.4万平方公里的显绿高侵蚀风险区中，美国占98.5万平方公里，俄罗斯和加拿大分别为35.7万和27.8万平方公里，三国合占73.5%。

法国周界带仅约23.1万平方公里，高风险区却达19.3万平方公里。在模型适用域（AOA）内，法国显绿面积中有84.3%属于高侵蚀风险，美国和澳大利亚分别为48.5%和10.8%。法国应优先在显绿地段实地核查侵蚀，美国和俄罗斯则可按高风险区的范围安排巡查与修复。

监测盲区要兼顾覆盖率和面积。法国的AOA覆盖率达99.6%，伊朗仅55.7%，为20国最低，哈萨克斯坦为66.6%。俄罗斯虽有72.9%的周界带落在适用域内，域外面积仍约36.6万平方公里，为20国最大。伊朗和哈萨克斯坦宜在域外增设样点，俄罗斯则应在巡查已识别风险区的同时，对广阔的域外地带分区补测。

按已验证正向溢出面积占本国周界总面积计算，新西兰以41.4%居首，澳大利亚为27.3%，加拿大为21.5%，美国仅5.6%。加拿大的已验证正向溢出面积约26.8万平方公里，居20国首位。新西兰和澳大利亚可长期跟踪正向溢出地段，加拿大则宜分别跟踪溢出区与高风险区，以判断保护成效在哪些地段持续、哪些地段仍需干预。
