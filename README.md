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

## Columns

| Column | Meaning |
| --- | --- |
| `condition` | Method used to answer |
| `question`, `gold` | The question and the accepted answers, separated by a vertical bar. In tests C to E, every listed part is required |
| `answer` | The model's answer |
| `correct` | 1 if scored correct, otherwise 0 |
| `question_type` | Tests C to E: kind of question |
| `needed_notes_found` | Tests C and D: 1 if every note the question needs was retrieved |
| `dataset`, `document` | Tests E to H: source of the question |
| `first_token_s` | Tests E to H: seconds until the first token, on a CPU |
| `full_answer_s` | Test H: seconds until the answer was complete, on a CPU |

## Reading the numbers

- **Scoring is automatic.** Tests A to E look for the expected words in the answer. Tests F to H count an answer as correct when it contains at least 75% of the words of an accepted answer. This sometimes accepts a wrong answer or rejects a right one. The same rule applies to every condition within a test.
- **Compare within a test only.** Questions differ between tests, and timings varied by about two times between runs.
- **Test H confirms a setting found in test G.** The versions with 4-bit storage only were added to test G after seeing results from four of its eight documents. Test H used new documents, with the setting fixed in advance.

## Citation

Okan Özeren (2026). *Memories that fade: language model memory without stored text*. Zenodo. [https://doi.org/10.5281/zenodo.25836907](https://doi.org/10.5281/zenodo.25836907)

## Sources and licence

The data is available under [CC BY-SA 4.0](LICENSE). Questions and accepted answers in tests F to H come from two public datasets:

- [SQuAD 1.1](https://huggingface.co/datasets/rajpurkar/squad) (Rajpurkar et al., 2016), CC BY-SA 4.0
- [QASPER](https://huggingface.co/datasets/allenai/qasper) (Dasigi et al., 2021), CC BY 4.0

We selected a subset of their questions and added model answers and scores. Questions in tests A to E were generated for this project.
