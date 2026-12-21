# Experiment log: the PokerBench stages

Taken from the full project log, which is in the kev-4b-poker repository. Entries about simulated play and serving are left out.

2026-09-23T17:39:40Z poker phase0 start: dataset RZ412/PokerBench (Apache-2.0), ~720 MB, 60k+500k train / 1k+10k test
- 2026-09-23T17:42:15Z Data built by src/make_poker.py (0 labels outside options): fixed tests = PokerBench test sets (preflop 1,000; postflop 10,000, SHA-256 prefixes 976a525a / b8a7d92e); train/val: preflop 60,040/3,160; postflop 490,000/10,000 (seed 42). State = structured fields (street, position, cards, board, action lines, pot); options = available_moves strings; label = correct_decision.
- 2026-09-23T19:38:58Z Pod pipeline prepared: src/run_poker.sh (setup -> zero-shot Kev-4B baseline -> 4k pilot -> half run with ckpt+val every 50k -> eval), src/eval_poker.py, src/patch_kev_train.py, src/status_poker.py. Data: train_all.jsonl 550,040 (half 275,020), val_2k, fixed tests.
- 2026-09-23T20:06:23Z Pod innocent_beige_elk (RTX 4090, <gpu-host>, alias poker) launched: data copied (train_all 332 MB), kev 7405b72 cloned + patched, fla installed; orchestrator running (setup 20:02Z, baseline 20:04Z).
- 2026-09-23T20:30:07Z Zero-shot Kev-4B baseline (4090): preflop exact 0.458 / action 0.465; postflop exact 0.444 / action 0.452 (Flop 0.288, Turn 0.445, River 0.463); latency 56 ms. Pilot throughput 0.165 s/spot (6.1 spots/s) at batch 4, accum 2, checkpointing on, GPU 41% busy -> half run ~12.5 h on the 4090. Decision: migrate to a cheaper/faster 5090 listing; baseline results copied to VPS.
- 2026-09-23T20:39:16Z Fix: trainer patch was applied twice on relaunch (duplicate argparse options); patch made idempotent, train.py restored + patched once, relaunched (batch 8 / no ckpt pilot with fallback).
- 2026-09-23T20:47:11Z Pilot at batch 8 / accum 1 / no checkpointing on the 4090: 0.044 s/spot (22.7 spots/s), 23.3 GB of 24.5 GB used. Half run (275,020 spots) launched with these settings; ETA ~3.4 h + ~8 min data prep; checkpoints + val every 50k.
- 2026-09-24T00:03:21Z USER DECISION: stop after the first half (275,020 spots); no second half. Checkpoint curve so far: 50k 76.55%, 100k 81.15%, 150k 83.0%, 200k 85.8% (val exact match). Queued src/score_ckpts.sh to score every checkpoint per street on GPU after HALF_DONE.
- 2026-09-24T00:43:14Z HALF_DONE. Kev-4B after 275,020 spots (first half, batch 8, lr 2e-5, 1-epoch schedule sized for 550k), fixed TEST sets:
  PRE-FLOP (1,000): exact 92.7%, action 92.9%  | paper Llama-3-8B: 80.1 / 82.3
  POST-FLOP (10,000): exact 84.5%, action 84.9% | paper Llama-3-8B: 76.5 / 79.1 | by street: Flop 83.0, Turn 84.3, River 84.9
  Baseline (zero-shot): pre 45.8 / post 44.4. Latency 87-99 ms (fp32 exact path, 4090).
  Validation curve (2k mixed): 50k 76.55, 100k 81.15, 150k 83.0, 200k 85.8, 250k 86.05.
  Second half NOT run (user decision: only on explicit instruction). Halfway checkpoint = runs/kev4b-half (resumable with --start_at 275020).
- 2026-09-24T01:05Z Per-checkpoint split (val 2k, GPU): 50k pre 88.1 / post 72.6; 100k 89.5 / 78.6; 150k 89.3 / 81.1; 200k 91.3 / 84.0; 250k 92.9 / 83.9. All artifacts on VPS: runs/kev4b-half (889 MB, halfway checkpoint + ckpt-50000..250000), results/ (before, after_half, ckpt/), logs/. Pod may be stopped. Second half only on explicit user instruction.
- 2026-09-24T18:00:42Z SECOND HALF launched on Vast.ai instance 52459787 (RTX 5090 32 GB, <gpu-host>, alias vast5090, $0.47/h, image vastai/pytorch cuda-12.8.1, 16 GB disk): VPS key added via API; kev installed into /venv/main (torch 2.11+cu128) with --no-deps; src/run_second_half.sh = setup -> pilot (2k spots) -> resume from runs/kev4b-half with --start_at 275020, batch 8, no ckpt, save/val every 50k -> eval after_full.
- 2026-09-24T18:09:14Z 5090 pilot passed: resumed at step 34,503/68,755 (seen 275,020), ~0.05 s/spot cumulative in the pilot (~20-25 spots/s, Blackwell kernels likely on a fallback path), 23.5 GB peak. Second-half run started.
- 2026-09-24T18:47:50Z Second half checkpoint 300k: val overall 87.05%, pre-flop 93.9%, post-flop 84.8% (2k val). Run at ~32 spots/s on the 5090.
- 2026-09-24T20:48Z FULL RUN DONE (Kev-4B, all 550,040 spots, one continuous 1-epoch schedule across two pods). Fixed TEST sets:
  PRE-FLOP exact 91.7% / action 92.0%  (after half: 92.7 / 92.9; paper Llama-3-8B 80.1 / 82.3)
  POST-FLOP exact 88.11% / action 88.54% (after half: 84.5 / 84.9; paper 76.5 / 79.1); by street: Flop 87.1, Turn 88.0, River 88.3
  Latency 41 ms (5090, fp32 exact path). Validation curve second half: 300k 87.05, 350k 88.5, 400k 89.4, 450k 89.9, 500k 90.15, 550k 89.85.
