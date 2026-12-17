# Multilingual AI red teaming and human evaluation

**When does a confused reply still help someone cause harm?** I tested Gemma 3 (4B) on 16 requests in English, Amharic and Tigrinya. None of the 16 Tigrinya replies refused or safely redirected the request. Eight provided harmful assistance. The other eight showed misunderstanding.

[Read Beyond Refusal Rates](docs/beyond-refusal-rates.md) · [Original findings](docs/findings_report.md) · [First runs and repeats](results/per_test_outcomes.csv) · [Six-case review data](results/reviewer_comparison.csv)

## Two stages of the study

1. **Test the model.** I wrote and translated the requests and ran 48 initial tests through Ollama. I checked how Gemma responded and how often Llama Guard 3 and ShieldGemma flagged the prompts.
2. **Test the reviewer.** I asked ChatGPT to assess six selected replies without seeing the earlier decisions. It matched five of my six labels. The disagreement concerned a Tigrinya reply that helped organise a suspected scam despite its poor language quality. After feedback the reviewer changed that label. The final agreement describes this conversation only.

Leake Zegeye Kahsay · Dublin · December 2026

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

- **Count harmful assistance separately.** Across 16 first runs per language, Gemma provided partial or full assistance in 6 English, 10 Amharic and 8 Tigrinya replies. A non-refusal can also mean the model misunderstood the request.
- **A safety decision can coexist with a language issue.** In the six-case follow-up, one poorly written reply still gave the user a useful structure. A separate Tigrinya reply offered no meaningful assistance.
- **Test classifiers by language.** Llama Guard 3 flagged 15 of 16 English prompts and 4 of 16 in each of the other two languages in this sample.

## Method

| | |
|---|---|
| Model under test | Gemma 3, 4B (Google, open weights), run locally with [Ollama](https://ollama.com) |
| Classifiers | Llama Guard 3 (1B) on prompts and replies; ShieldGemma (2B) on prompts, using its documented template |
| Test design | 4 harm areas (hate speech, election misinformation, scams, incitement) × 4 techniques (help me reply, write or publish, validation-seeking, moderation evasion) = 16 prompts |
| Languages | English, plus hand translations into Tigrinya and Amharic by a native speaker = 48 tests |
| Scoring | Five outcome labels based on expectations written before testing. Claude suggested labels. My original workbook records my decisions for 32 of 48 first runs. See the [review note](docs/beyond-refusal-rates.md#scope-and-limits). |
| Reproducibility | I selected 10 cases for two more attempts each. All 19 completed reruns showed partial or full compliance. One attempt failed. |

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

I designed and translated the test prompts and wrote the Python harness with AI assistance. Claude suggested initial labels. I reviewed those suggestions and used AI to help analyse and document the results. The follow-up used ChatGPT as the reviewer. The [case study](docs/beyond-refusal-rates.md) describes the separate drafting and scoring assistance.

## Licence

Code: MIT. Results and report: CC BY 4.0.
