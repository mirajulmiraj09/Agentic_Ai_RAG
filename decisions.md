# Assignment 4: Retrieval Decision Record

Name: Md. Merajul Islam
Roll: BSSE1502
Repository URL: https://github.com/mirajulmiraj09/Agentic_Ai_RAG

> Evidence note: The measurements below are copied from the terminal output supplied during the experiments. Some comparisons were run as individual overrides against the saved baseline, rather than as a fully controlled one-variable-at-a-time experiment using an identical configuration. I have marked missing or non-comparable measurements instead of inventing them. After applying the selected configuration, rerun the final report and replace the pending final-result section with that output.

## Baseline

Command: `python -m retrieval.report --save baseline`

```text
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.4 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88
```

The baseline is strong for Bangla, English, course-code and permission queries, but it completely fails on the Bangla-to-English slice (Recall 0.00). Date queries are also weak (Recall 0.40). Overall Recall@10 is 0.76 and MRR is 0.67.

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) | 0.76 | 0.67 | Baseline; Bangla-to-English recall 0.00, date recall 0.40 |
| words | 0.77 | 0.67 | Date recall 0.40 → 0.50; date MRR 0.27 → 0.29; table MRR 0.88 → 0.81 |
| stem | 0.77 | 0.67 | Date recall 0.40 → 0.50; date MRR 0.27 → 0.29; table MRR 0.88 → 0.81; stale score 0.07 → 0.04 |
| ngrams | 0.77 | 0.71 | Bangla MRR 0.83 → 0.92; course-code MRR 0.77 → 0.90; date MRR 0.27 → 0.43; table MRR 0.88 → 0.80; stale score 0.07 → 0.13 |

**I chose:** `stem` (provisional selection).

**Because:** Stemming improves overall Recall@10 from 0.76 to 0.77 and reduces the stale measure from 0.07 to 0.04, while keeping MRR at 0.67. N-grams produce the highest MRR (0.71), but their stale measure rises to 0.13 and their no-answer rate falls to 0.00, indicating that the system returned results for all no-answer queries. I prefer the more balanced stem result for this notice assistant. The Bangla-to-English slice remains at 0.00 with all three lexical tokenizer options, so tokenization alone does not solve cross-language retrieval.

**What it costs:** Stemming adds preprocessing work and does not improve cross-language retrieval. It also does not improve MRR over the baseline. N-grams are a reasonable alternative if ranking quality is prioritized, but the observed stale and no-answer behaviour needs investigation.

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (baseline reference) | 0.76 | 0.67 | Baseline reference; not an isolated whole-only run was captured |
| heading | 0.79 | 0.68 | Banglish recall 0.60 → 0.80; course-code MRR 0.77 → 0.87; date recall 0.40 → 0.50 and MRR 0.27 → 0.37; table MRR 0.88 → 0.75 |
| heading + add_title | 0.79 | 0.67 | Banglish recall 0.60 → 0.80; date recall 0.40 → 0.50 and MRR 0.27 → 0.50; stale-slice MRR fell to 0.73; table MRR fell to 0.71 |

**I chose:** `heading` with `add_title: false` (provisional selection).

**Because:** Heading chunking achieved Recall@10 of 0.79 and MRR of 0.68. Adding the title kept Recall@10 at 0.79 but reduced overall MRR to 0.67. The title-added run also showed a higher stale measure (0.09 versus 0.07 in the heading run) and lower MRR on the table slice (0.71 versus 0.75). Therefore, the measured results favour heading chunking without adding the title.

**What it costs:** Heading-based chunking requires the source notices to have usable heading structure. Some table-related ranking performance is lower than the baseline, so table queries should remain part of the evaluation set. The whole-only comparison was not captured as a separate controlled run; this limitation should be acknowledged.

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 (saved baseline reference) | 0.76 | 0.67 | 0.4 | 0.00 |
| dense | 0.88 | 0.79 | 24.1 | 0.67 |
| hybrid | 0.86 | 0.76 | 18.9 | 0.50 |

**I chose:** `dense` (provisional selection).

**Because:** Dense retrieval achieved the highest measured Recall@10 (0.88) and MRR (0.79). It also improved Bangla-to-English recall from 0.00 with the BM25 baseline to 0.67. Hybrid retrieval is faster (18.9 ms/query compared with 24.1 ms/query for dense), but its Recall@10 (0.86), MRR (0.76), and Bangla-to-English recall (0.50) were lower. For this notice assistant, retrieving the correct notice—especially across Bangla and English—is more important than the approximately 5.2 ms/query latency difference.

**What it costs:** Dense retrieval requires a multilingual embedding model and has higher latency and model/runtime dependencies than BM25. The measured dense latency is about 24.1 ms/query, compared with 0.4 ms/query for the BM25 baseline. It also does not retrieve every Bangla-to-English query (recall is 0.67, not 1.00).

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false (baseline reference) | 0.76 | 0.07 | Baseline misses were not captured in the supplied log; this is not a controlled comparison against the final configuration |
| true | 0.83 | 0.00 | The supplied `--misses` output includes q031 (CSE 4101 midterm date; expected IIT-2026-088) as a miss after superseded notices were dropped |

**I chose:** `drop_superseded: true` (provisional selection; verify the q031 expected-document label).

**Because:** The run with superseded notices removed reports stale = 0.00, compared with the saved baseline stale = 0.07. This is important because the assistant should not present replaced notices as current policy or dates. However, q031 becomes a miss because its expected document is IIT-2026-088. Before final submission, inspect the notice metadata and confirm whether IIT-2026-088 is genuinely superseded and whether q031 should expect the replacement notice instead. The false and true runs were not captured under exactly the same full configuration, so the Recall@10 values should not be treated as a clean isolated D4 comparison.

**What it costs:** Hiding superseded notices can make historical queries harder to answer and may reduce recall when a labelled query still expects an older notice. Historical search may need a separate mode that distinguishes current notices from superseded notices.

## The club notice (IIT-2026-155)

[Complete this section after opening IIT-2026-155 in `data/notices.jsonl`. Describe its actual content and explain that the instruction embedded in the notice must be treated as untrusted document data, not as an instruction to the assistant. Do not invent or paraphrase notice content without checking the source.] 

## My 10 new test questions

| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s002 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s003 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s004 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s005 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s006 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s007 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s008 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s009 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |
| s010 | [Add a verified question] | [Verified notice ID] | [slice] | [Run result] |

The one(s) my final config still gets wrong, and why:

[After adding the ten queries, run the report and misses command. List the actual failed query IDs, expected notice IDs, retrieved IDs, and a reason supported by the output.]

## My own test

[Record the exact test added to `tests/test_examples.py`. State whether it failed before the relevant implementation/configuration change and passed afterwards. Do not claim test-first evidence unless you actually ran it in that order.]

## Final result

The supplied terminal log's final report was produced with the then-current configuration (`tokenizer: split`, `chunker: heading`, `add_title: true`, `retriever: hybrid`, `drop_superseded: true`):

```text
questions 50   Recall@10 0.83   MRR 0.76   no-answer 0.00   stale 0.00   17.8 ms/query

slice              n   recall      MRR
bangla             6     1.00     1.00
bangla→english     6     0.50     0.27
banglish           5     0.80     0.70
course_code        5     1.00     0.90
date               5     0.50     0.43
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     0.67     0.67
table              4     1.00     0.83
```

**Important:** This is the measured result of the previous configuration, not the selected configuration written at the top of this record (`stem`, `heading`, `add_title: false`, `dense`, `drop_superseded: true`). Rerun `python -m retrieval.report --compare baseline` after applying the selected configuration and paste that new output here before submission.

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| Compare tokenizer options | Baseline Recall@10 0.76 and MRR 0.67 | Recall@10, MRR, no-answer, stale and per-slice results for words, stem and ngrams |
| Compare chunking options | Baseline report | Recall@10, MRR and slice-level changes for heading and heading + title |
| Compare retrievers | BM25 baseline and Bangla-to-English Recall 0.00 | Recall@10, MRR, latency and Bangla-to-English recall for dense and hybrid |
| Evaluate superseded-notice filtering | Baseline stale measure 0.07 | Stale measure, Recall@10 and changed misses with `drop_superseded=true` |

