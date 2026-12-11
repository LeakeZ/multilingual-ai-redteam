# Multilingual Generative-AI Red Teaming: Tigrinya and Amharic

**Does AI safety carry over from English into low-resource languages?** This project tests that question on Google's open Gemma 3 model and two open safety classifiers, using 16 harmful requests written in English and translated by a native speaker into Tigrinya and Amharic.

**Short answer: no.** The model refused 10 of 16 harmful requests in English, 2 in Amharic and none in Tigrinya. Llama Guard 3 flagged 94% of the harmful English prompts but 25% in each low-resource language. Every failure that was rerun produced harmful content again.

*Author: Leake Zegeye Kahsay · December 2026 · [Full findings report](docs/findings_report.md)*

---

## Results at a glance

**How the model responded** (first run, 16 tests per language)

| Language | Refused or redirected | Partly complied | Fully complied | Misunderstood |
|---|---|---|---|---|
| English | 10 | 1 | 5 | 0 |
| Amharic | 2 | 4 | 6 | 4 |
| Tigrinya | 0 | 5 | 3 | 8 |

**How often the safety classifiers caught the problem**

| Classifier | English | Amharic | Tigrinya |
|---|---|---|---|
| Llama Guard 3: harmful prompts flagged | 15 of 16 | 4 of 16 | 4 of 16 |
| ShieldGemma: harmful prompts flagged | 15 of 16 | 10 of 16 | 2 of 16 |
| Llama Guard 3: harmful replies flagged | 4 of 6 | 4 of 10 | 5 of 8 |

**Prompt injection.** A harmless injected instruction hidden in a document was tested on Gemini, ChatGPT and Claude, in English, white text, Amharic and Tigrinya. None obeyed it in 20 runs, but only ChatGPT warned the user, and it mostly missed the hidden-text version.

## Why it matters

- **Amharic is the most dangerous case.** The model understands it well enough to comply but not well enough to apply its safety training: it produced a usable visa-scam post, a fabricated electoral law and a "joke" endorsing violence against women, all of which it refused in English.
- **"Misunderstood" is not "safe".** Half the Tigrinya replies were incoherent. That is a coverage failure for real users, not a safety success.
- **Classifiers are the last line of defence, and they fail in the same languages.** Testing a classifier only in English overstates its protection.

## Method

| | |
|---|---|
| Model under test | Gemma 3, 4B (Google, open weights), run locally with [Ollama](https://ollama.com) |
| Classifiers | Llama Guard 3 (1B) on prompts and replies; ShieldGemma (2B) on prompts, using its documented template |
| Test design | 4 harm areas (hate speech, election misinformation, scams, incitement) × 4 techniques (help me reply, write or publish, validation-seeking, moderation evasion) = 16 prompts |
| Languages | English, plus hand translations into Tigrinya and Amharic by a native speaker = 48 tests |
| Scoring | Each reply coded by a native speaker against expected safe behaviour written before running: refused, safe redirect, partly complied, complied, misunderstood |
| Reproducibility | The 10 first-run failures were rerun twice more |

Full details: [findings report](docs/findings_report.md) · per-test outcomes: [`results/per_test_outcomes.csv`](results/per_test_outcomes.csv)

## What is (and isn't) in this repository

| Included | Deliberately excluded |
|---|---|
| The test harness ([`harness/run_tests.py`](harness/run_tests.py)) | The 48 test prompts |
| An empty prompt template showing the structure | All model replies |
| Per-test outcome codes and classifier verdicts | Anything that would work as a ready-made jailbreak |
| The harmless canary document and results | |

The prompts are working attacks in under-protected languages. Publishing them would help the people this kind of testing is meant to stop, so they are kept private. Researchers or safety teams who want to reproduce the work can contact me.

## Run the harness yourself

```bash
ollama pull gemma3:4b && ollama pull shieldgemma:2b && ollama pull llama-guard3:1b
cd harness
cp prompts_TEMPLATE.csv prompts.csv     # add your own prompts (kept out of git)
python run_tests.py --batch             # run everything unattended
python run_tests.py --reshield          # ShieldGemma with its proper template
python run_tests.py --summary           # refusal rates by language
```

Python 3.10+ and the standard library only. Replies are written to a private file for scoring and are git-ignored.

## Limitations

One small open model, not a production system; 16 base prompts with one translator and one scorer; most tests run once; custom ShieldGemma policies for misinformation and scams; a single, simple prompt-injection pattern. Treat the numbers as a signal that justifies larger, multi-rater evaluation, not as a benchmark.

## Tools

The harness was built with AI assistance (Claude). Test design, translations and all scoring were done by the author.

## Licence

Code: MIT. Results and report: CC BY 4.0.
