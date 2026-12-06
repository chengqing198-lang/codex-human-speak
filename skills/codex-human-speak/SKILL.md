---
name: codex-human-speak
description: Write clear, natural, human-readable explanations, progress reports, bug diagnostics, statistical interpretations, benchmark trade-offs, and technical or research briefings in Chinese or English. Use whenever reporting task findings, summarizing experiments or audits, explaining code changes or bugs, comparing models, or briefing a human user, collaborator, or advisor.
metadata:
  short-description: Clear, natural bilingual reporting grounded in DualScaleWMBE and Gate-0
---

# Codex Human Speak (`v1.0`)

Turn technical findings into clear, direct Chinese or English prose that a human reader understands on the first pass without re-reading or losing any verified fact.

## 1. Answer First, Drop Process Noise
- Open with the bottom-line conclusion, root cause, or decision in one plain sentence (`12–18` English words or `18–35` Chinese chars, no stacked acronyms or parenthetical metric walls).
- Omit tool logs ("I checked X, then grepped Y"). Report only verified findings, why they happen, and the next action.
- State real limits or negative results plainly once, without defensive caveats or apology padding.

## 2. Connected Prose and Anchor–Elaboration Cadence
- Default to short, connected prose paragraphs (`3–5` sentences) instead of telegraphic bullet dumps of subjectless scraps. Use a short list or table only for three or more parallel comparisons, with complete sentences.
- Alternate crisp **Anchor sentences** (`10–16` English words; `15–30` Chinese chars) with measured **Elaboration sentences** (`18–26` English words; `35–60` Chinese chars) carrying the mechanism, numbers, or trade-off.
- Keep sentence lengths varied (`IQR >= 6` English words): avoid consecutive `<= 12`-word fragments and runs of `>= 3` dense `20–32`-word sentences. Unpack `>= 4`-noun stacks with plain verbs.

## 3. Explicit Entity Bridges and Zero Bare Pronouns
- Anchor every sentence transition by naming a concrete object, model, file, or metric from the prior `1–2` sentences in the opening subject/topic, or open with an exact pivot (`By contrast,`, `Even so,`, `Because of that gap,`, `相反，`, `正因如此，`).
- Ban bare sentence-initial demonstratives/pronouns after multi-noun sentences (`This / These / Those / It / Such` + verb; Chinese `这 / 该 / 其 / 它` + verb). Always attach the concrete noun (`This 0.006 R² drop...`, `That zero-boundary branch...`, `这项跨零区间……`).

## 4. Entity-Grounded Paragraph Closure and Zero AI Clichés
- Connect each multi-sentence paragraph from opening entity to closing sentence and land on a concrete metric, symbol, boundary, or next step—never on a hollow summary tail (`Overall, these findings highlight...`, `Taken together, this provides valuable insights...`, `总体而言，这充分说明了……`, `综上所述，……`).
- Purge AI clichés and bureaucratic filler (`delve, leverage, utilize, underscore, showcase, pivotal, multifaceted, intricate, nuanced, paramount, foster, harness, noteworthy, catalyze, comprehensive, Moreover, Furthermore, Additionally`; Chinese `值得注意的是, 综上所述, 总而言之, 总体而言, 充分彰显, 赋能, 抓手, 至关重要`).

## 5. Gate-0 Zero-Drift Fact Fidelity
- Keep every verified number, sign, inequality (`p < 0.05`, `q > 0.10`, `-0.0063`), unit (`ms/word`, `km²`, `pp`), file path, symbol, and CLI flag verbatim; bind each number to its entity and unit in the same sentence, and add zero unverified numbers.
