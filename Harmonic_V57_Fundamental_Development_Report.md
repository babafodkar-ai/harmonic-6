# Harmonic V57 fundamental development report

## Delivered

The experiment integrates a 317,142-parameter causal GRU, shared token embeddings, a next-action policy, a token decoder and a separate symbolic verification boundary in the main V57 chat. Launch it with `python harmonic_ai_v57.py --intelligence-core v57_intelligence_candidate.pt` from the extracted directory. The standard launch remains available for comparison. The original unified and neural checkpoints were verified against the prior release.

The baseline investigation inventoried 128 Python files, historical engine aliases, typed proof and concept induction pathways, curriculum, document alignment, dialogue, stored checkpoints and training objectives. Eight baseline suites were freshly replayed. The package also includes the source map and the architecture guide.

## Results

| Frozen chat test | Existing V57 | With the core |
| --- | ---: | ---: |
| Exact numeric value and expected unit | 7/12 | 11/12 |
| Negative and insufficient-input controls | 6/6 | 6/6 |
| Document excerpt and citation | 2/4 | 2/4 |
| Follow-up result | 2/2 | 2/2 |
| Continuation produced, mechanical check | 0/3 | 3/3 |

10 checked turns used decoder-generated phrasing around an exact value slot. The negative certificate probe withheld the result and confirmed no change to trusted knowledge. 11 clean-package suites passed. Text continuation remains weak and can lose the prompt's subject or produce incoherent sentences. The mechanical continuation check only tests that a sufficiently long new string was returned. Document transfer remains limited.

## Training

The released joint checkpoint ran 940 optimizer updates on 1,443,840 natural prediction tokens, 22,560 action example presentations and 117,882 prediction targets for verified-response frames. The action and frame counters include repetitions. The distinct training corpus comprised 3,471 deduplicated QuAC passages, and native execution supplied 251 successful demonstrations. The matched plain GRU used the same natural-token budget with the auxiliary losses disabled. Reported natural tokens are this tokenizer's units and include whitespace and an unknown-word token. The earlier vocabulary layout used byte fallback on raw text, so token perplexity from that layout is not directly comparable.

On the same held-out QuAC tokenization, perplexity was 17.16 for the bigram, 10.71 for the plain GRU and 10.94 for the joint GRU. On 219,648 non-Wikipedia CoQA tokens it was 12.54 for the plain GRU and 12.78 for the joint model. The learned actions added executable behavior alongside a modest language-modeling cost. These data measure token prediction, not better comprehension or fluency.

Calibration accepted 309 of 612 action examples and agreed with 309 of those labels. Its curriculum examples can share template structures and its writing cases share request formulations. It is a development measurement. The separate frozen chat results are the reference for demonstrated transfer. [QuAC](https://quac.ai/) · [CoQA](https://stanfordnlp.github.io/coqa/)

## Resources and recovery

The runtime ran on a Ryzen 7 7700X with Python 3.11 and CPU PyTorch. The installed backend exposed no GPU device. In separate ordinary process profiles, unified checkpoint initialization took 51.2 s and 50.7 s, with peak working sets of 1.09 and 1.08 GiB. Median warm times for the benchmark arithmetic prompt were 3.33 ms and 3.99 ms, and for the document prompt were 22.93 ms and 30.04 ms. These are small local timing samples. An efficiency advantage has not been established.

The archive includes both optimizer states and a reproducibility script. A copied run resumed from step 940 and completed the next update. Use the experimental checkpoint for the integrated tests and the plain checkpoint for comparison. Keep the standard checkpoint for regular V57 use. The two modes can be selected without modifying the persisted knowledge store.

## Research boundary

The model learns action choices and prose. Operand binding, formula semantics, document citation rules and claim verification remain programmed and auditable. Data ingestion is bounded to the supplied QuAC files for this recipe. General semantic compilation, learned executable program synthesis across arbitrary tasks, automatic concept acquisition from prose, broad conversational instruction following, adaptive compute at matched quality and dependable open-ended generation have not reached acceptance. The existing V57 concept learning and evidence tools remain usable through their original interfaces.

## Gradient interaction diagnostic

Across 16 sampled batches, the shared-parameter action gradient had a negative cosine with natural language learning in 1 batches. The verified-frame gradient had a negative cosine in 12 batches. This is a local diagnostic at the trained weights. It does not establish the cause of the held-out perplexity difference.

## Additional formula transfer check

An independent Fraction oracle scored 72 generated problems across nine existing formula families. The standard launch solved 56 and the experimental launch solved 72, with equivalent square-centimeter and square-meter answers treated alike. These are new numeric values and request variants within known formula families. The check is evidence of broader access to the existing solver. Run `python audit_intelligence_formula_transfer57.py --core v57_intelligence_candidate.pt`.
