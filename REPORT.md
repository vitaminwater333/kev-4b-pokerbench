# Teaching Kev-4B poker with all of PokerBench

## 1. Summary

**Kev-4B, a 4-billion-parameter decision model, matches the solver's exact move 91.7% of the time pre-flop and 88.1% post-flop on PokerBench.
That is 11.6 points above the benchmark paper's own fine-tuned model, at half its size.**

- **Far ahead of the PokerBench paper:** 91.7% / 88.1% exact match, against 80.1% / 76.5% for its fine-tuned Llama-3-8B.
- **Best in its class:** the highest PokerBench score under 14B parameters we know of. The only higher scores we found are from Qwen3-14B
  fine-tunes, which are 3.5 times larger (section 5).
- **Fast, and always legal:** one forward pass, about 41 ms on an RTX 5090, choosing only among the legal options.
- **Cheap:** about 6 GPU-hours on rented consumer cards.
- **A first:** to our knowledge, this and [kev-4b-poker](https://github.com/vitaminwater333/kev-4b-poker) are the first public poker models built on Kev.

## 2. Setup

**Model.** [Kev-4B](https://huggingface.co/jaredpalmer/kev-4b): a LoRA adapter (r=16, all linear layers) plus a pointer head on
`Qwen/Qwen3.5-4B-Base`. It reads a structured state and a list of options and returns a probability for each option.

**Data.** All 550,040 training spots left after holding out validation from [PokerBench](https://huggingface.co/datasets/RZ412/PokerBench)
(Zhuang et al., 2025): 60,040 pre-flop and 490,000 post-flop, 6-max cash at 100 bb, with solver labels. `src/make_poker.py` turns each prompt
into structured fields (street, position, cards, board, action so far, pot) with the solver's available moves as options.

**Training.** Continued from `jaredpalmer/kev-4b` with Kev's own training code: lr 2e-5, batch 8, bf16, seed 42, one epoch. It ran in two halves
on one continuous schedule: 3.6 hours on an RTX 4090 and 2.5 hours on an RTX 5090.

## 3. Results

| | Pre-flop exact | Pre-flop action | Post-flop exact | Post-flop action |
|---|---|---|---|---|
| Kev-4B, untrained on poker | 45.8 | 46.5 | 44.4 | 45.2 |
| After half the data | 92.7 | 92.9 | 84.5 | 84.9 |
| **All the data (kev-4b-pokerbench)** | **91.7** | **92.0** | **88.1** | **88.5** |
| PokerBench paper, Llama-3-8B fine-tuned | 80.1 | 82.3 | 76.5 | 79.1 |

The official test sets: 1,000 pre-flop and 10,000 post-flop spots. Post-flop by street: flop 87.1, turn 88.0, river 88.3.

Validation exact match on 2,000 held-out spots:

| Spots seen | 50k | 100k | 150k | 200k | 250k | 300k | 350k | 400k | 450k | 500k | 550k |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Exact match | 76.6 | 81.2 | 83.0 | 85.8 | 86.1 | 87.1 | 88.5 | 89.4 | 89.9 | 90.2 | 89.9 |

## 4. Findings

1. **The second half of the data helped post-flop, not pre-flop.** Post-flop rose 3.6 points. Pre-flop had already levelled off.
2. **A smaller model can win on this task.** It beats an 8B text-generating model trained on the same benchmark by 11–12 points, in part because it
   can only choose among the legal options.
3. **It plays only the stack depth it was trained on.** All-in is never a PokerBench pre-flop label, so the model never shoves: 63.3% on Spin & Go
   charts and 77.0% on 6-max push/fold charts. kev-4b-poker fixes that with further training.

## 5. How it compares to other models

PokerBench test sets (1,000 pre-flop, 10,000 post-flop spots). Overall = all 11,000 spots. Exact = same option including bet size;
action = same action type. Scores for other models are as their authors report them. *The PokerBench paper's overall column
(its Table 2) is not the 11,000-spot weighted average used for the other rows; the pre-flop and post-flop columns are directly comparable.

| Model | Size | Overall exact | Pre-flop exact | Post-flop exact | Overall action | Weights public |
|---|---|---|---|---|---|---|
| Qwen3-14B, SFT + DPO ([ianlee1996](https://huggingface.co/ianlee1996/pokerbench-qwen3-14b-lora-dpo-v3)) | 14B | 89.9 | 93.7 | 89.5 | 90.4 | Yes |
| **kev-4b-pokerbench (this work)** | **4B** | **88.4** | **91.7** | **88.1** | **88.9** | **Yes** |
| **kev-4b-poker (this work, also short stacks)** | **4B** | **87.2** | **92.7** | **86.7** | **87.6** | **Yes** |
| Llama-3-8B fine-tuned (PokerBench paper) | 8B | 78.3* | 80.1 | 76.5 | 80.6* | No |
| GPT-4, untuned (PokerBench paper) | – | 53.6* | 55.0 | 52.2 | 65.5* | No |
| Kev-4B, untuned | 4B | 44.6 | 45.8 | 44.4 | 45.3 | Yes |

A 2026 master's thesis (Universidade Federal de Uberlândia) reports a Qwen3-14B with separate pre-flop and post-flop adapters at 93.3%
pre-flop and 91.8% post-flop action accuracy (no exact match reported; weights not released). Our action accuracy is 92.0% and 88.5%.

What sets this work apart from the 14B models:

| | This work | 14B fine-tunes |
|---|---|---|
| Model size | 4B | 14B (3.5 times larger) |
| How it decides | Scores the legal options in one pass; cannot output an illegal or unparseable move | Generates text, which is then parsed |
| Short stacks and Spin & Go | Trained and tested: 97–98% on charts | Not reported |
| Raise sizes | Chosen from the legal options, exact match counts the size | Generated as numbers |

Other public poker models: [PokerJev](https://huggingface.co/parhitm/pokerjev-qwen3-8b-river) (Qwen3-8B, heads-up river decisions only,
reinforcement learning against a solver, 80% agreement with equilibrium) and [SpinGPT](https://arxiv.org/abs/2509.22387) (Spin & Go,
78% agreement with a solver on its own test, weights not public) use different tests, so they are not in the table.

## 6. Limitations

- 6-max No-Limit Hold'em cash at 100 bb only. Use kev-4b-poker for short stacks and Spin & Go.
- PokerBench's solver uses a limited set of bet sizes, so matching it is not the same as perfect play.
- It plays a fixed strategy and does not adapt to opponents.
- One training run with one seed.
- It is for study and research. Many online poker sites ban real-time help during play.

## 7. Reproducing

`src/run_poker.sh` ran the first half and `src/run_second_half.sh` the second. `EVALS.md` covers the evaluation, `logs/EXPERIMENT_LOG.md` is the
record, and `results/data_card.json` has the data hashes.
