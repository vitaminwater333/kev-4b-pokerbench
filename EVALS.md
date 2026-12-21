# Running the evaluation

`src/eval_poker.py` reads the test files, writes a predictions file per test plus a summary JSON, and prints the scores. `--data_dir` and
`--out` change the folders, and `--n N` runs only the first N spots for a quick check.

## 1. Build the test files

PokerBench's data is not redistributed here. Download `preflop_1k_test_set_game_scenario_information.csv` and
`postflop_10k_test_set_game_scenario_information.csv` from [RZ412/PokerBench](https://huggingface.co/datasets/RZ412/PokerBench), then:

```bash
mkdir -p data
python src/make_poker.py --csv preflop_1k_test_set_game_scenario_information.csv  --out data/test_preflop.jsonl
python src/make_poker.py --csv postflop_10k_test_set_game_scenario_information.csv --out data/test_postflop.jsonl
```

## 2. Run it

Run inside the Kev repo (`uv sync` there first), or set `KEV_DIR` to it:

```bash
uv run python /path/to/kev-4b-pokerbench/src/eval_poker.py --run vitaminwater333/kev-4b-pokerbench --tag check --splits preflop,postflop
```

## Expected scores

| | Spots | Exact match | Action accuracy |
|---|---|---|---|
| Pre-flop | 1,000 | 91.7% | 92.0% |
| Post-flop | 10,000 | 88.1% | 88.5% |

Exact match: the top option is the solver's, including the bet size. Action accuracy: same action type (fold, check, call, bet or raise).
The full record is in `results/after_full_summary.json`.
