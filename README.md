# Celos Lab — NAP (Project 02) — private repository

**Confidential. Keep this repository PRIVATE.**
NAP (Noise-Aware Probing) checks whether an AI provider is running the model the customer pays for.
This repository is for NAP only. The AI Cell chip (Project 01) has its own private repository.

| File | What it is | Share with |
|---|---|---|
| `NAP_TRUST2027_submission_v4_2.pdf` | The paper as submitted to ACM TRUST 2027. Under double-blind review: do not post publicly or link it to your name | Internal only until the review ends |
| `NAP_supplementary_code.zip` | Code for every NAP experiment (training, scoring, marketplace, adversary and calibration checks), with `README.md`, `run_all.sh` and `CHANGELOG.md` | Reviewers / partners, under NDA |
| `NAP_results_summary.zip` | Raw result files behind the paper's tables and the website demo | Reviewers / partners, under NDA |

## Headline results (1,500 audits per setting, 1% false-alarm target)

| What the provider secretly does | NAP | NAP + secret probes | Plain distance test |
|---|---|---|---|
| int8 weights | 3,759 tokens | 2,488 tokens | Not caught within 4,096 |
| 2% pruning | 3,771 tokens | 2,435 tokens | Not caught within 4,096 |
| FP8 KV cache | 1,799 tokens | 1,440 tokens | Not caught within 4,096 |
| 4-bit weights | 123 tokens | 64 tokens | Caught |

Tested on GPT-2 (124M) on a CPU emulator of GPU serving. Not yet tested on real GPU serving or commercial APIs.

Owner: Daysun Simeon, Founder, CEO & CTO, Celos Lab — daysun@celoslab.com
