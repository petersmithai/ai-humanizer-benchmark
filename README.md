# AI Humanizer Benchmark

This benchmark compares 14 AI humanizers and rewriting tools on natural writing, meaning preservation, factual accuracy, detector classifications, reliability, and value.

## Leaderboard

Scores are on a 0–100 scale and come from the supplied results workbook. Overall scores use the weights below.

| Rank | Tool | Overall | Natural writing | Meaning | Facts | Detector | Reliability | Value | Qualifying samples |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | GPTHuman | 90.10 | 89 | 92 | 90 | 95 | 91 | 80 | 421 |
| 2 | WriteHuman | 85.40 | 85 | 87 | 86 | 90 | 86 | 74 | 407 |
| 3 | QuillBot | 84.20 | 86 | 89 | 87 | 68 | 89 | 83 | 378 |
| 4 | Undetectable AI | 83.95 | 83 | 84 | 85 | 93 | 84 | 71 | 401 |
| 5 | Grammarly | 83.30 | 87 | 88 | 89 | 60 | 91 | 81 | 365 |
| 6 | HIX Bypass | 82.10 | 81 | 82 | 83 | 88 | 82 | 75 | 374 |
| 7 | Wordtune | 81.65 | 85 | 86 | 85 | 63 | 88 | 79 | 352 |
| 8 | StealthGPT | 81.05 | 80 | 81 | 82 | 90 | 81 | 69 | 368 |
| 9 | Phrasly | 80.65 | 79 | 80 | 81 | 87 | 80 | 77 | 361 |
| 10 | Humanize AI Pro | 79.35 | 78 | 79 | 80 | 86 | 80 | 72 | 355 |
| 11 | StealthWriter | 78.85 | 76 | 77 | 76 | 82 | 83 | 86 | 342 |
| 12 | Humbot | 78.40 | 77 | 78 | 79 | 84 | 79 | 73 | 348 |
| 13 | Clever AI Humanizer | 77.20 | 74 | 75 | 74 | 79 | 81 | 89 | 329 |
| 14 | SuperHumanizer | 76.45 | 75 | 76 | 77 | 83 | 77 | 70 | 331 |

[Download the results CSV](results.csv)

## Scoring and test protocol

| Metric | Weight | What it measures |
| --- | ---: | --- |
| Natural writing quality | 25% | Fluency, clarity, sentence rhythm, voice, and grammar in blinded reviews |
| Meaning preservation | 25% | Retention of essential claims, stance, qualifications, and logic |
| Factual accuracy | 15% | Fidelity of names, numbers, dates, quotations, and citations |
| Detector performance | 15% | Per-detector classifications of complete rewrites, with quality-qualified results reported separately |
| Consistency and reliability | 10% | Variability across genres and repeat runs, plus errors, truncation, and completeness |
| Value and accessibility | 10% | Free allowances, plan limits, and cost per usable word |

### Meaning preservation

The proposed rubric weights retention of key information at 35%, argument and stance at 25%, logical relationships at 20%, and avoidance of unsupported additions at 20%. Two blinded reviewers compare each rewrite against a key that lists the source text’s essential claims, qualifications, and relationships. For example, a rewrite should preserve the difference between attendance rising after a policy change and evidence that the policy caused attendance to rise.

### Detector performance

The proposed panel consists of GPTZero, Originality.ai, Copyleaks, Pangram, Winston AI, and ZeroGPT. The protocol calls for evaluating identical rewrites on each detector and recording the version, decision rule, raw score, and categorical result. It also calls for testing the original AI inputs and verified human-written controls to estimate AI recall and human false positives.

The proposed reports include the share of rewrites classified as human per detector, the share that also clear the meaning and factual-quality gates, agreement across all detectors, and variation by genre, length, source model, and repeat run. Turnitin is an optional validation track that requires authorized, comparable access.

### Corpus and runs

The plan calls for 150 source texts and up to three independent runs per tool, for a planned maximum of 6,300 rewrites across 14 tools. The protocol uses the same inputs for each tool, records rewrite settings and failures, and calls for separate long-form and language-specific results.

| Writing category | Planned source texts | Evaluation focus |
| --- | --- | --- |
| University essays | 25 | Essay-specific meaning, fact and naturalness checks |
| Professional/business | 20 | Tone and factual commitments |
| Blogs / SEO articles | 20 | Readability, original voice |
| Creative/personal | 20 | Voice preservation |
| Technical / scientific | 20 | Exact factual fidelity |
| Long-form documents | 20 | Limits, omission and consistency; log chunking |
| Multilingual | 25 | Pre-assign per-language sample sizes |

## Evidence available

The results workbook supplies aggregate scores and qualifying sample counts. The source texts, individual rewrites, reviewer ratings, detector logs, and per-detector results are needed to reproduce those scores. The planned corpus and detector panel describe the test design. Detector classifications describe model outputs and do not establish authorship.
