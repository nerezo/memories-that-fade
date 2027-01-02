# Memories that fade: test results

Question-by-question results for [Memories that fade: language model memory without stored text](https://nerezo.github.io/memories-that-fade/), an early research prototype.

The prototype saves a language model's compressed attention states instead of text, and puts them back into the model's attention when a question arrives. The article explains the idea, the results and the limitations. **It has not beaten good text retrieval on accuracy.**

This repository holds results only. The code is not public.

## Main result

Test H used ten new documents and 140 questions, with the setting fixed in advance.

| Method | Correct (of 140) | Time to first token (median) |
| --- | --- | --- |
| Latent memory | 110 | 2.6 s |
| Full cache, uncompressed | 111 | 2.4 s |
| Text retrieval, keyword and semantic combined | 105 | 5.4 s |
| Text retrieval, keyword (BM25) | 102 | 5.4 s |
| Text retrieval, semantic (MiniLM) | 94 | 5.2 s |

Latent memory began answering about twice as fast as text retrieval, but complete answers took about as long. Its accuracy gap to combined retrieval is not statistically significant (p = 0.36). It took about 3.5 times less disk space than the full cache, and thousands of times more than the text.

### Smaller files

Test O used twelve more new documents and 252 questions, with the main setting fixed in advance.

| Stored as | Mean size per document | Correct (of 252) |
| --- | --- | --- |
| 4-bit, as in Test H | 428 MB | 207 |
| Transform-coded, main setting | 44 MB | 203 |
| Transform-coded, milder setting | 80 MB | 200 |

The difference of the main setting is -1.6 points (95% interval -3.6 to +1.2). It also needs one shared 173 MB file per model.

### Fading

| Method | Changed facts, made-up stream (of 72) | Realistic conversations (of 60) |
| --- | --- | --- |
| Latent memory, no fading | 34 | 28 |
| Latent memory, fading with age | 72 | 40 |
| Text retrieval, keyword (BM25), dated | 53 | 43 |

Fading helped latent memory but did not beat text retrieval on conversations. Strengthening memories through use did not help as expected: it answered 46 of the 72 changed facts.

## Files

Each file in `data/` has one row per question and condition. Condition names match the tables in the article.

| File | Test | Model | Questions |
| --- | --- | --- | --- |
| `test_a.csv` | Short notes, original recall method | SmolLM2-360M-Instruct | 120 |
| `test_b.csv` | Short notes, improved recall method | SmolLM2-360M-Instruct | 120 |
| `test_c.csv` | Recalling several memories | SmolLM2-360M-Instruct | 180 |
| `test_d.csv` | Finding the second memory | SmolLM2-360M-Instruct | 180 |
| `test_e.csv` | Made-up documents | Qwen3-4B | 60 |
| `test_f.csv` | Shorter real documents | Qwen3-4B | 64 |
| `test_g.csv` | Longer real documents | Qwen3-4B | 79 |
| `test_h.csv` | Confirmation on new documents | Qwen3-4B | 140 |
| `test_i.csv` | Merging memories, originals replaced | SmolLM2-360M-Instruct | 140 |
| `test_j.csv` | Merging memories, originals kept | SmolLM2-360M-Instruct | 280 |
| `test_k.csv` | Fading and reinforcement when facts change | Qwen3-4B | 156 |
| `test_l.csv` | Choosing memories for half the storage | Qwen3-4B | 156 |
| `test_m.csv` | Fading in realistic conversations | Qwen3-4B | 60 |
| `test_n.csv` | Finding the right section of a long document | Qwen3-4B | 360 |
| `test_o.csv` | Smaller files for long documents | Qwen3-4B | 252 |

## Columns

| Column | Meaning |
| --- | --- |
| `condition` | Method used to answer |
| `question`, `gold` | The question and the accepted answers, separated by a vertical bar. In tests C to E, I and J, every listed part is required |
| `answer` | The model's answer |
| `correct` | 1 if scored correct, otherwise 0 |
| `question_type` | Tests C to E and I to M: kind of question |
| `needed_notes_found` | Tests C and D: 1 if every note the question needs was retrieved |
| `merged_memory_read` | Test J: 1 if a merged memory was used to answer |
| `stream`, `old_value` | Tests K and L: which made-up stream, and the outdated value if the fact changed |
| `question_id` | Test M: question id in LongMemEval |
| `dataset`, `document` | Tests E to H, N and O: source of the question |
| `found_top_3`, `found_top_8` | Test N: 1 if the paragraph with the answer was among the best 3 or 8. Empty if not recorded |
| `size_mb` | Test O: size of the document's memory on disk, without the shared 173 MB file. Empty for text retrieval |
| `first_token_s` | Tests E to H and O: seconds until the first token, on a CPU |
| `full_answer_s` | Tests H and O: seconds until the answer was complete, on a CPU |

## Reading the numbers

- **Scoring is automatic.** Tests A to E and I to L look for the expected words in the answer. Tests K and L also require that the outdated value is absent. Tests F to H and O count an answer as correct when it contains at least 75% of the words of an accepted answer. This sometimes accepts a wrong answer or rejects a right one. The same rule applies to every condition within a test. The exception is test M, where an AI model (Claude) scored the answers without seeing which method gave them. No person checked those scores.
- **Compare within a test only.** Questions differ between tests, and timings varied by about two times between runs.
- **Test O ran text retrieval on a third of the questions**, for timing only. Compare its accuracy only on the same questions.
- **Test H confirms a setting found in test G.** The versions with 4-bit storage only were added to test G after seeing results from four of its eight documents. Test H used new documents, with the setting fixed in advance.

## Citation

Okan Özeren (2026). *Memories that fade: language model memory without stored text*. Zenodo. [https://doi.org/10.5281/zenodo.25836907](https://doi.org/10.5281/zenodo.25836907)

## Sources and licence

The data is available under [CC BY-SA 4.0](LICENSE). Questions and accepted answers in tests F to H, N and O come from two public datasets:

- [SQuAD 1.1](https://huggingface.co/datasets/rajpurkar/squad) (Rajpurkar et al., 2016), CC BY-SA 4.0
- [QASPER](https://huggingface.co/datasets/allenai/qasper) (Dasigi et al., 2021), CC BY 4.0

Questions and answers in test M come from [LongMemEval](https://github.com/xiaowu0162/LongMemEval) (Wu et al., 2024), MIT License, Copyright (c) 2024 Di Wu. See [LICENSE-LongMemEval](LICENSE-LongMemEval).

We selected a subset of their questions and added model answers and scores. Questions in tests A to E and I to L were generated for this project.
