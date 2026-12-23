# rtlbench: a small model that closes timing on RTL, checked by proof and synthesis

This is the run log, written as the work went. The overview is the README at the repository root.

The code is in `rtl_timing/`; run the commands in this file from that folder (`eval.sh`, `train.sh` and
`fresh.sh` also run from the repository root). The eval and development tasks are in `rtl_timing/data/`.
The training and blind sets are in the HuggingFace dataset, and run outputs are not in the repository.

A benchmark and reward function for post-training a small model to rewrite RTL so
that its critical path is shorter. Built for the Halo competition (post-training track).

**Task.** The model gets a correct but slow Verilog module, combinational or clocked,
and returns a rewritten module with the same ports.

**What is measured.** The critical-path delay after synthesis, for both kinds of module:
the longest path from any input to any output of a combinational module, and the longest
path between register boundaries of a clocked one (register to register, input to
register, register to output). There is no clock target, so nothing passes or fails a
setup check; a rewrite counts as faster when that delay is at least 2% lower.

**Reward.** Zero unless the rewrite is *proven* equivalent to the original.
Otherwise the share of the known-achievable delay gain it recovered
(1.0 = matched the hidden reference rewrite), with a penalty for large area.

## Layout

| Path | What it is |
|---|---|
| `rtlbench/checker.py` | Screen, lint, elaborate, prove (Yosys miter + ABC `&cec`), then time (Yosys + ABC on Sky130 hd) |
| `rtlbench/families.py` | 22 parameterized task families (17 combinational, 5 sequential), each with a slow module and a fast reference |
| `rtlbench/generate.py` | Builds a dataset: proves slow == reference, measures both, keeps items with headroom, dedups by structure |
| `rtlbench/baseline.py` | Runs any OpenAI-compatible model over a dataset and scores it |
| `rtlbench/general.py` | General-ability check: 564 public non-Verilog questions (MMLU, GSM8K, HumanEval) for base against tuned |
| `tests/test_checker.py` | 32 tests: correct rewrites accepted, and every cheat I could think of refused, for both tiers |
| `data/eval_all.jsonl` | 279 eval items: 200 combinational (`eval.jsonl`, seed 2026) and 79 sequential (`eval_seq.jsonl`, seed 2027), each with at least 15% proven headroom |
| `data/train_all.jsonl` | 1,055 training tasks (655 combinational, 400 sequential); none shares a structure with an eval item |
| `data/dev.jsonl` | 143 development items for choosing between checkpoints without touching the eval set (seeds 2031 and 2032): 100 from the five weak families, 43 from minmax, mod_const, serial_shift, ripple_arith, popcount and abs_diff; none shares a structure with a training or eval item. normalize, shift_add_mul and mac have no unused structures left |
| `data/survey*.jsonl` | Headroom survey across all families |

## Use

```bash
./setup.sh                                   # prebuilt Yosys/ABC + Sky130 library, ~2 minutes
python -m pytest -q tests                    # checker self-tests
python -m rtlbench.generate --n 200 --seed 2026 --min-headroom 0.15 --out data/eval.jsonl
python -m rtlbench.baseline --data data/eval.jsonl --use-ref --out runs/reference   # must score 1.0
python -m rtlbench.baseline --data data/eval.jsonl --model MODEL --base-url URL --api-key-env KEY --out runs/MODEL
```

Training data must come from a different seed with `--exclude data/eval.jsonl`,
which drops any item whose family and parameters match an eval item.

## What the checker refuses

Wrong function (even on one input), `x` used as a don't-care, changed ports,
latches or flops, combinational loops, black boxes, includes, system tasks, and
attributes. Undefined values are forced to 0 in both the proof and the synthesis
flow, so they cannot pass the proof and then synthesize to something faster.

## Findings so far

Of 17 families, 7 have no headroom: Yosys and ABC already recover the fast
structure for adder chains, priority encoders, priority muxes, first-match,
one-hot decode, late-select speculation, and running sums. The other 10 keep a
15-80% delay gap between the slow form and the reference.

## Baselines (40 eval items, 4 per family, one sample each)

| Model | Faster and proven equivalent | Mean reward | Notes |
|---|---|---|---|
| Qwen3-4B (4-bit, thinking off, local CPU) | 1 / 40 | 0.003 | 13 did not compile, 12 changed the function |
| gpt-oss-20b (OpenRouter, temperature 0) | 15 / 40 | 0.374 | 10 ran out of a 12k-token budget while reasoning, 11 changed the function |
| gpt-6.2-sol (OpenAI) | 38 / 40 | 1.030 | Beats the reference rewrites on average; 1 proof timed out |

Sequential tier, 20 items (5 per family), one sample each:

| Model | Faster and proven equivalent | Mean reward |
|---|---|---|
| gpt-oss-20b | 4 / 20 | 0.12 |
| gpt-oss-120b | 12 / 20 | 0.49 |

On one multiply-accumulate task the 120b model found a better register placement than the reference
(register the absolute difference, square it in the next stage), recovering 1.69x the reference's gain.

Raw answers and scores are under `runs/`.

## Teacher run (comparison arm)

gpt-oss-120b, five strategy prompts per combinational training task, every answer proof-checked (about $1.64):
3,275 samples, 1,848 proven faster, 584 of 655 tasks solved, 1,161 distinct proven designs
(`data/teacher_archive.json`), and a design faster than the reference on 223 tasks. The strategy
prompts barely changed the outcome (win rate 55-58%, reference-beating rate 11-15% for all five), so
prompt wording is a weak source of diversity; the novelty and record bonuses in the RL reward have to supply it.

## Sequential tier

Clocked designs are checked from reset with a sequential equivalence proof (ABC `bmc3` to find bugs,
then rIC3 k-induction and IC3 for the unbounded proof). Two modes:

| Mode | The rewrite may | Proof obligation |
|---|---|---|
| Same latency | move, add, remove or re-encode registers | outputs match cycle for cycle after reset |
| Added latency L | pipeline by exactly L stages | outputs match the original's from L cycles earlier |

Rules for a sequential rewrite: one clock `clk`, rising edge, synchronous reset `rst`; no latches,
gated or derived clocks, or register initial values. Families: `fir` (direct to transposed form),
`retime` (unbalanced two-stage pipeline), `pipeline` (+1 stage), `mac` (multiply-accumulate, +1 stage).
State re-encoding (`fsm_encode`) has no headroom: synthesis already handles small state machines.

## Unsupervised RL pieces

| Path | What it is |
|---|---|
| `rtlbench/reward.py` | Reference-free reward: proven and faster, scored by log speedup, minus an area and a token charge, plus bonuses for a structurally new design and for beating the task's best so far. Holds the per-task archive of distinct proven designs |
| `rtlbench/rollout.py` | One round: sample a group per task, prove and reward each sample, update the archive, write Halo offline-GRPO rows. Half the samples see the best design so far and are asked to beat it |
| `rtlbench/teacher.py` | Verified rewrites from a teacher model under five strategy prompts, or with a short written derivation (`--variants derivation`) for tutors that hide their reasoning |
| `scripts/stub_server.py` | Fake model server for free end-to-end tests of the rollout step |
| `train/configs/*.yaml`, `train/modal_app.py` | Draft Halo configs (offline GRPO and SFT-on-own-wins, gpt-oss-20b LoRA) and Modal entry points. Not yet run |

## Base model on the eval set (the "before" number)

gpt-oss-20b on all 279 eval items, one sample per item, temperature 1.0, 12,000-token limit, 3 seeds
(`runs/eval-base/`):

| | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Proven equivalent and faster | 52.7% | 55.2% | 52.0% | 53.3% |
| Mean reward (share of reference gain, 0 if unproven) | 0.486 | 0.516 | 0.468 | 0.490 |
| Completion tokens per answer | 5,281 | 5,517 | 5,116 | 5,305 |

By tier: combinational 62%, sequential 31%. By family, lowest first: xor_network 0.11, retime 0.14,
fir 0.29, pipeline 0.32, mod_const 0.35, prefix_scan 0.38, mac 0.67, minmax 0.70, abs_diff 0.73,
serial_shift 0.77, normalize 0.85, ripple_arith 0.85, popcount 0.85, shift_add_mul 0.94.
About 9-11% of answers contained no code, mostly from reaching the token limit while reasoning.

## Round 0 rollouts (base gpt-oss-20b, no training yet)

All 1,055 training tasks, 8 samples each at temperature 1.0, every sample proof-checked
(`runs/round0/`, archive in `data/archive.json`):

| Measure | Result |
|---|---|
| Samples proven faster | 3,474 of 8,440 (41%) |
| Tasks solved at least once | 861 of 1,055 |
| Groups with mixed rewards (usable by GRPO) | 861 of 1,055 |
| Distinct proven designs archived | 1,982 |
| Tasks where a sample beat the reference rewrite | 276 |
| Mean completion tokens per sample | 5,656 |

Per-sample win rate by family: shift_add_mul 0.95, popcount 0.86, normalize 0.78, ripple_arith 0.73,
minmax 0.66, serial_shift 0.66, mac 0.62, abs_diff 0.59, prefix_scan 0.41, mod_const 0.40,
pipeline 0.40, fir 0.23, retime 0.13, xor_network 0.05.

## First training trial

Six offline-GRPO steps of gpt-oss-20b with LoRA on one RTX PRO 6000 (HuggingFace Jobs), on the pilot's
rollout file, nothing saved (`train/hf_smoke.sh`, `train/smoke/`):

- One GPU holds the model: 42.8 GB of parameters on a 96 GB card, 2.04 B of 22.95 B parameters trainable.
- Steady state is about 6,800 tokens per second, 3.3 s per step of 4 rows, after a 98 s first step.
- Halo renders each rollout with the reasoning in the analysis channel and the rewrite in the final channel.
- The recipe's FA4 attention does not run on this card; `flex_attention` with live sinks (`reset_sinks: false`) does.

At that rate one epoch over round 0's 6,888 trainable rows (about 40 M tokens) takes roughly 100 minutes.

## Round 1 (offline GRPO on round 0's rollouts)

421 steps on one Modal B200 (20 minutes), LoRA on attention and expert projections, FA4 with live sinks
(`train/modal/r1_offline_grpo.yaml`). Base and round 1 served by the same vLLM setup on one B200, one
sample per item on the 279 eval items, temperature 1.0 (`runs/eval-modal-r1/`):

| | Base | Round 1 |
|---|---|---|
| Proven equivalent and faster | 50.9% (142) | 51.6% (144) |
| Mean reward | 0.470 | 0.474 |
| Proven equivalent | 57.3% | 62.7% |
| Completion tokens per answer | 5,332 | 2,940 |
| Completion tokens on winning answers | 3,906 | 2,228 |
| Answers cut off at the token limit | 32 | 4 |

The success rate did not move (80 items changed outcome, 41 toward round 1 and 39 toward the base).
Tokens per answer fell 45%. Round 1 also declines or returns the module unchanged more often on the
hardest families (xor_network, retime).

## Run 2 (reweighted data, log-likelihood policy gradient): worse than the base

Same round 0 rollouts, rebuilt by `rtlbench/reweight.py` (all wins, two losers per group, weak families
repeated), offline GRPO with `policy_gradient_formulation: reinforce` and learning rate 5e-5
(`train/modal/r2_reinforce.yaml`). On the 279 eval items, one sample each (`runs/eval-modal-r2/`):
27.6% proven equivalent and faster, against 50.9% for the base and 51.6% for round 1; answers that fail
to compile rose from 22 to 71. Rank-centered advantages gave the slower half of each group's proven
answers a negative weight, and the full-size negative update taught the model to avoid tokens of
valid Verilog.

## Run 3 (supervised training on the model's own proven wins)

`rtlbench/wins.py` keeps up to three distinct proven rewrites per task from round 0 (1,512 rows over 794
tasks, reasoning included); SFT with LoRA, learning rate 1e-4, 3 epochs, 279 steps on one Modal B200
(`train/modal/r3_sft_wins.yaml`). The loss covers the whole row because Halo's completion-only masking
skips the analysis channel. On the 279 eval items, one sample each, same serving setup as the base
(`runs/eval-modal-r3/`):

| | Base | Run 3 |
|---|---|---|
| Proven equivalent and faster | 50.9% (142) | 55.6% (155) |
| Combinational / sequential | 56.5% / 36.7% | 61.5% / 40.5% |
| Mean reward | 0.470 | 0.510 |
| Completion tokens per answer | 5,332 | 4,171 |
| Answers with no code | 33 | 9 |

95 items changed outcome on that seed, 54 toward run 3 and 41 toward the base. Two more seeds each
(`runs/eval-modal-seeds/`) confirm the direction:

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Base | 50.9% | 50.9% | 49.8% | 50.5% |
| Run 3 | 55.6% | 54.5% | 58.1% | 56.0% |

Pooled over the three seeds: combinational 59.2% to 63.2%, sequential 28.7% to 38.0%, mean reward 0.464
to 0.507. Of 266 item-seed pairs that changed outcome, 156 went toward run 3 and 110 toward the base.
The largest family gains are mac (0.39 to 0.82), mod_const (0.32 to 0.51) and fir (0.19 to 0.35);
retime, xor_network and prefix_scan did not improve.

## Run 4 (distillation: own wins plus proven teacher rewrites)

`rtlbench/distill.py` adds proven rewrites from gpt-oss-120b to run 3's file: 951 combinational rows
(with only a one-line approach as reasoning) and 431 sequential rows (with the teacher's full reasoning),
2,894 rows in all. Same SFT settings as run 3, 534 steps (`train/modal/r4_sft_distill.yaml`). One sample
per item on the 279 eval items (`runs/eval-modal-r4/`), against the same seed of the base and run 3:

| | Base | Run 3 | Run 4 |
|---|---|---|---|
| Proven equivalent and faster | 50.9% | 55.6% | 54.1% |
| Combinational / sequential | 56.5% / 36.7% | 61.5% / 40.5% | 57.0% / 46.8% |
| retime, fir, prefix_scan, xor_network (88 items) | 20.5% | 25.0% | 38.6% |
| The other ten families (191 items) | 64.9% | 69.6% | 61.3% |
| Wrong function (proof failed) | 58 | 58 | 76 |
| Completion tokens per answer | 5,332 | 4,171 | 2,290 |

The teacher's designs nearly doubled the success rate on the four weakest families, and the families
the model already handled got worse, with more wrong answers and less than half the reasoning tokens.

## Run 5 (distillation with full reasoning in every row)

As run 4, but every teacher row carries gpt-oss-120b's own reasoning: the combinational tasks were
sampled again with the reasoning saved (1,112 of 1,965 answers proven faster), rows with under 300
characters of reasoning are dropped, and among proven designs within 5% of the fastest the one reached
with the fewest tokens is preferred. 2,700 rows (1,512 own, 1,188 teacher), 498 steps
(`train/modal/r5_sft_distill.yaml`). One sample per item on the 279 eval items (`runs/eval-modal-r5/`):

| | Base | Run 3 | Run 4 | Run 5 |
|---|---|---|---|---|
| Proven equivalent and faster | 50.9% | 55.6% | 54.1% | 62.7% |
| Combinational / sequential | 56.5% / 36.7% | 61.5% / 40.5% | 57.0% / 46.8% | 70.0% / 44.3% |
| retime, fir, prefix_scan, xor_network | 20.5% | 25.0% | 38.6% | 29.5% |
| The other ten families | 64.9% | 69.6% | 61.3% | 78.0% |
| Mean reward | 0.470 | 0.510 | 0.505 | 0.584 |
| Wrong function (proof failed) | 58 | 58 | 76 | 37 |
| Completion tokens per answer | 5,332 | 4,171 | 2,290 | 3,205 |

Against the base on the same seed, 83 items changed outcome: 58 toward run 5 and 25 toward the base.
Two more seeds (`runs/eval-modal-seeds5/`) confirm it:

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Base | 50.9% | 50.9% | 49.8% | 50.5% |
| Run 3 (own wins) | 55.6% | 54.5% | 58.1% | 56.0% |
| Run 5 (own wins plus teacher, full reasoning) | 62.7% | 61.7% | 61.3% | 61.9% |

Pooled over three seeds, base to run 5: combinational 59.2% to 71.0%, sequential 28.7% to 38.8%, mean
reward 0.464 to 0.570, completion tokens per answer about 4,800 to 3,200. Of 289 item-seed pairs that
changed outcome, 192 went toward run 5. Largest family gains: mac 0.39 to 0.82, mod_const 0.32 to 0.60,
fir 0.19 to 0.35, xor_network 0.09 to 0.24, minmax 0.69 to 0.83. Unchanged: retime (0.17), pipeline,
normalize, shift_add_mul.

## Timing report in the prompt: no benefit at inference

`checker.timing_report` writes one line from the scoring flow (critical-path delay, cell levels, start and
end point); `baseline --with-report` appends it to the prompt. Base and run 5, with and without it, on 60
eval items, 3 seeds each (`runs/eval-modal-report/`); neither model was trained with the report.

| Proven equivalent and faster | Without report | With report |
|---|---|---|
| Base | 52.8% (95/180) | 51.1% (92/180) |
| Run 5 | 67.8% (122/180) | 64.4% (116/180) |

The share of answers that are equivalent but not faster did not fall (retime: 0.27 to 0.33 for run 5),
and run 5's wrong answers rose from 13% to 20%.

The same question asked of the teacher: gpt-oss-120b on 100 weak-family training tasks (20 each of retime,
fir, pipeline, xor_network, prefix_scan), 2 samples each (`runs/teacher-report-test/`): 41.0% proven faster
without the report and 43.0% with it (82 and 86 of 200). The report does not help a model able to use it,
so it is not used in training or evaluation. The test also shows the teacher's own limit on these
families: retime 0.45, fir 0.40, pipeline 0.55, prefix_scan 0.50, xor_network 0.15.

## A stronger tutor for the weak families

Run 5's teacher, gpt-oss-120b, proves a faster design on fewer than half of the retime, fir, pipeline,
prefix_scan and xor_network tasks, so the student sees few good demonstrations there. `rtlbench/teacher.py`
gained a `derivation` variant for tutors that do not return their reasoning: the tutor writes a derivation
of at most 150 words under a `Derivation:` heading (where the critical path is, how the rewrite shortens
it, why the behaviour is unchanged), then the module. That text becomes the row's reasoning.

Candidates on the same 60 weak-family training tasks (12 per family, `data/teacher_test60.jsonl`), one
answer per task, every answer proof-checked (`scripts/frontier_check.sh`, `scripts/tutor_candidates.sh`,
`scripts/tutor_retry.sh`). A request that returned nothing or ran out of tokens counts as a failure.

| Tutor | Proven faster | fir | pipeline | prefix_scan | retime | xor_network | No answer |
|---|---|---|---|---|---|---|---|
| gpt-6.2-sol (OpenAI) | 50 / 60 (83%) | 8 | 11 | 11 | 10 | 10 | 0 |
| DeepSeek V4 Pro (Nebius, failed requests sent again) | 39 / 60 (65%) | 5 | 11 | 8 | 9 | 6 | 14 |
| Kimi K3.1 Pro (Nebius) | 23 / 60 (38%) | 0 | 5 | 12 | 4 | 2 | 37 |
| GLM-5.4 (Nebius, failed requests sent again) | 23 / 60 (38%) | 1 | 8 | 10 | 4 | 0 | 37 |
| DeepSeek V4.1 Flash (Nebius) | 13 / 60 (22%) | 0 | 1 | 10 | 0 | 2 | 46 |
| gpt-oss-120b (two samples per task, per-sample rate) | 55 / 120 (46%) | 7 / 24 | 16 / 24 | 13 / 24 | 15 / 24 | 4 / 24 | |

The open models lost most of their answers to requests that never returned or ran out of tokens, and DeepSeek V4 Pro stayed
18 points behind after its failed requests were sent again, so gpt-6.2-sol was used for all 588
weak-family training tasks, one answer each (`data/teacher_frontier/samples.jsonl`, about $21.80):

| Family | Tasks | Proven faster |
|---|---|---|
| retime | 136 | 122 |
| pipeline | 126 | 117 |
| xor_network | 116 | 106 |
| fir | 132 | 98 |
| prefix_scan | 78 | 65 |
| All | 588 | 508 (86%) |

Of the 80 failures, 28 changed the function, 26 could not be proven, 15 were proven but not faster, 10
did not pass lint and 1 timed out.

## Run 6 (run 5's data plus the frontier tutor's designs)

`rtlbench/distill.py --extra` adds the fastest proven design per task from an extra teacher file on top
of the usual selection. Training file `data/r6/sft_distill.jsonl`, 3,208 rows:

| Source | Rows | Reasoning in the row | Median length of the reasoning |
|---|---|---|---|
| The model's own proven wins (run 3's file) | 1,512 | its own | 10,400 characters |
| gpt-oss-120b, proven, full reasoning (run 5's rows) | 1,188 | the teacher's own | 5,000 characters |
| gpt-6.2-sol, one proven design per weak-family task | 508 | the written derivation | 760 characters |

```bash
python3 -m rtlbench.distill --own data/r3/sft_wins.jsonl \
  --teacher data/teacher_comb_r/samples.jsonl,data/teacher_seq/samples.jsonl \
  --extra data/teacher_frontier/samples.jsonl --tasks data/train_all.jsonl \
  --out data/r6/sft_distill.jsonl --per-task 2 --min-thinking 300
bash scripts/run6.sh        # upload, train on one Modal B200, sample seed 0 on the eval set, proof-check
```

Every row's task is in `data/train_all.jsonl` and none shares a structure with an eval item. The recipe
is run 5's (`train/modal/r6_sft_distill.yaml`: BF16 base, LoRA r=64, FA4 with live sinks, 3 epochs, same
seed); only the data differs. 591 steps, 29 minutes of training; training and
sampling cost $5.19 on Modal.

One sample per item on the 279 eval items (`runs/eval-modal-r6/`), against the same seed of the base and
run 5:

| | Base | Run 5 | Run 6 |
|---|---|---|---|
| Proven equivalent and faster | 50.9% (142) | 62.7% (175) | 58.8% (164) |
| retime, pipeline, xor_network, fir, prefix_scan (111 items) | 27.9% | 33.3% | 31.5% |
| The other nine families (168 items) | 66.1% | 82.1% | 76.8% |
| Mean reward | 0.470 | 0.584 | 0.550 |
| Wrong function (proof failed) | 58 | 37 | 48 |
| Does not pass lint | 22 | 16 | 39 |
| Completion tokens per answer | 5,332 | 3,205 | 3,091 |

| Family (items) | Base | Run 5 | Run 6 |
|---|---|---|---|
| fir (23) | 0.26 | 0.39 | 0.17 |
| pipeline (23) | 0.57 | 0.48 | 0.48 |
| retime (22) | 0.14 | 0.23 | 0.27 |
| xor_network (22) | 0.05 | 0.18 | 0.14 |
| prefix_scan (21) | 0.38 | 0.38 | 0.52 |
| mac (11) | 0.64 | 0.91 | 0.55 |
| mod_const (26) | 0.23 | 0.50 | 0.65 |
| minmax (29) | 0.66 | 0.90 | 0.83 |
| serial_shift (26) | 0.73 | 0.85 | 0.81 |
| ripple_arith (24) | 0.71 | 0.88 | 0.83 |
| popcount (11) | 0.91 | 0.91 | 0.82 |
| normalize (13) | 0.85 | 0.92 | 0.77 |
| shift_add_mul (17) | 0.94 | 1.00 | 0.88 |
| abs_diff (11) | 0.55 | 0.64 | 0.64 |

Run 6 is behind run 5 (97 items changed outcome, 43 toward run 6 and 54 toward run 5), so it was not
repeated on more seeds. The 508 added rows did not lift the five families they were bought for, except
prefix_scan. Tokens per answer did not collapse overall, but the cause is visible in the three sequential
families:

- The tutor's fir, pipeline and retime designs are a different kind of code from anything else in the
  training file: a median of 101 to 126 lines against 34 to 52 for the student's own and gpt-oss-120b's
  rows, and 255 of those 337 rows build their arithmetic by hand inside Verilog `function`s. Its
  prefix_scan designs are short (median 20 lines) and use no functions, and that is the one family that
  improved.
- The student copied the style without being able to carry it out. Eval answers that use a `function`
  rose from 25 to 57; 20 of those 57 fail lint and 32% are proven faster, against 66% for run 6's answers
  without one. Lint failures on fir, pipeline and retime went from 3 to 23.
- On those three families the reasoning also shrank, from 4,238 to 3,320 tokens per answer, as the
  760-character derivations suggested it would. The other nine families' token counts did not move
  (2,387 to 2,467).

Run 5 remains the best checkpoint.

## General-ability check: base against run 5

Does the tuned model still answer ordinary questions as well as the base? `rtlbench/general.py` asks 564
public questions that have nothing to do with Verilog, with no system prompt: 200 MMLU multiple-choice
questions (every 70th row of the test split, all 57 subjects), the first 200 GSM8K word problems, and all
164 HumanEval Python functions, scored by running their unit tests. Both models are served as in the timing
eval, temperature 1.0, three seeds each (`scripts/general_check.sh`, `runs/general/`).

| Correct, mean of 3 seeds | Base | Run 5 | Difference (95% interval over items) |
|---|---|---|---|
| MMLU (200) | 79.3% | 80.8% | +1.5 (-1.0 to +4.0) |
| GSM8K (200) | 96.5% | 94.7% | -1.8 (-3.3 to -0.5) |
| HumanEval (164) | 96.3% | 95.5% | -0.8 (-2.6 to +0.8) |
| All 564 | 90.4% | 90.0% | |
| Replies in the form the question asked for | 98.8% | 95.7% | |
| Completion tokens per answer | 496 | 425 | |

Knowledge and Python coding are unchanged within noise. Two small changes are real: run 5 loses about two
points on arithmetic word problems, and it follows a requested answer format less often. On MMLU it ends
with the `Answer: X` line 90% of the time against the base's 97%, otherwise replying with the bare letter;
a scorer that insists on the exact line would read that as 74.7% against 77.8%. Run 5 also reasons about a
fifth less on every suite, the same token saving it shows on the timing tasks.

## Ministral 3 14B (the `ft-mistral` track): run M1

The same method on a second model, `mistralai/Ministral-3-14B-Instruct-2512-BF16` (Apache-2.0). It has no
reasoning channel, so each training answer is `Approach: <short explanation>` followed by the module.

- Data: `rtlbench.distill --written` keeps gpt-oss-120b's proven designs (up to two per task, with the
  one-line approach it wrote) and the frontier tutor's designs that use no Verilog `function` and at most 80
  lines, the filter run 6 called for. `data/m1/sft_written.jsonl`: 1,682 rows (1,512 and 170) over 945 of the
  1,055 training tasks; none shares a structure with an eval or development item. gpt-oss-20b's own wins
  carry no written explanation and are left out.
- Training: Halo's Ministral 3 LoRA recipe on one Modal B200 (`train/modal/m1_sft_written.yaml`: BF16, LoRA
  r=64 on the language model only, loss on the answer only, 3 epochs, 309 steps, 15 minutes). A dense model's
  LoRA run saves only the adapter, so `train/modal_train.py --merge` folds it into the base afterwards.
- Serving: vLLM's HF route for the Hub release and the merged model alike, 16,384-token window
  (`train/modal_generate.py --family mistral`).
- Temperature: 0.05 for base and tuned. Mistral's model card asks for a temperature below 0.1; at 1.0, the
  setting gpt-oss is evaluated at, both the base and a six-step model drift into gibberish partway through
  an answer (`scripts/mistral_smoke.sh`, `runs/m-smoke/`, against `runs/m-smoke-t0.05/`).

```bash
python3 -m rtlbench.distill --written --teacher data/teacher/samples.jsonl,data/teacher_comb_r/samples.jsonl,data/teacher_seq/samples.jsonl \
  --extra data/teacher_frontier/samples.jsonl --extra-no-functions --extra-max-lines 80 --tasks data/train_all.jsonl \
  --out data/m1/sft_written.jsonl --per-task 2 --min-thinking 20 --max-tokens 100000
bash scripts/run_m1.sh      # train, merge, sample base and tuned on the eval set, proof-check
```

One sample per item on the 279 eval items, seed 0 (`runs/eval-modal-m1/`):

| | Base Ministral 3 14B | M1 |
|---|---|---|
| Proven equivalent and faster | 12.2% (34) | 67.4% (188) |
| Combinational / sequential | 17.0% / 0.0% | 72.0% / 55.7% |
| Mean reward | 0.123 | 0.651 |
| Proven equivalent | 19.7% | 71.7% |
| Wrong function (proof failed) | 182 | 58 |
| Does not pass lint | 33 | 10 |
| Completion tokens per answer | 1,670 | 620 |

| Family (items) | Base | M1 |
|---|---|---|
| abs_diff (11) | 0.00 | 1.00 |
| serial_shift (26) | 0.19 | 1.00 |
| shift_add_mul (17) | 0.65 | 1.00 |
| ripple_arith (24) | 0.00 | 0.92 |
| minmax (29) | 0.45 | 0.90 |
| pipeline (23) | 0.00 | 0.83 |
| normalize (13) | 0.00 | 0.77 |
| popcount (11) | 0.27 | 0.73 |
| prefix_scan (21) | 0.10 | 0.57 |
| mac (11) | 0.00 | 0.55 |
| retime (22) | 0.00 | 0.45 |
| mod_const (26) | 0.00 | 0.42 |
| fir (23) | 0.00 | 0.39 |
| xor_network (22) | 0.00 | 0.05 |

Every M1 answer opens with its `Approach:` line and ends normally, and none repeats a training answer
(compared with the module name removed).

Two more seeds on the eval set, and the same two seeds on the 143 development items, which no training or
selection step has seen (`scripts/m1_confirm.sh`, `runs/eval-modal-m1c/`):

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Base Ministral 3 14B, eval (279) | 12.2% | 14.7% | 13.3% | 13.4% |
| M1, eval (279) | 67.4% | 72.4% | 72.8% | 70.8% |
| Base, development set (143) | | 5.6% | 4.9% | 5.2% |
| M1, development set (143) | | 64.3% | 64.3% | 64.3% |

Pooled over the three eval seeds, M1 is at 73.8% on combinational and 63.3% on sequential items (base 18.3%
and 0.8%), mean reward 0.685 against 0.130; 219 of the 279 items are solved in at least one seed and 172 in
all three. By family: abs_diff 1.00, shift_add_mul 1.00, serial_shift 0.99, ripple_arith 0.93, minmax 0.90,
pipeline 0.87, normalize 0.85, mac 0.76, popcount 0.76, prefix_scan 0.59, retime 0.55, mod_const 0.51,
fir 0.42, xor_network 0.03.

The development set is weighted toward the five weak families (100 of its 143 items), so its overall rate
reads lower than the eval's; family by family it holds: pipeline 35/42, retime 31/42, prefix_scan 26/32,
fir 18/42, xor_network 2/42, minmax 20/20, serial_shift 20/20, ripple_arith 18/18, mod_const 7/20,
popcount 5/6, abs_diff 2/2 (two seeds pooled). The base proves 15 of those 286 answers.

The two tracks are sampled at different temperatures, each at its model's recommended setting, so M1's
70.8% and gpt-oss run 5's 61.9% are not a like-for-like comparison.

### M1's general ability

The same 564 questions as for gpt-oss, base Ministral against M1, temperature 0.05, three seeds
(`runs/general-m/`):

| Correct, mean of 3 seeds | Base | M1 | Difference (95% interval over items) |
|---|---|---|---|
| MMLU (200) | 77.7% | 75.5% | -2.2 (-6.3 to +2.0) |
| GSM8K (200) | 95.2% | 90.7% | -4.5 (-8.2 to -0.8) |
| HumanEval (164) | 84.6% | 83.5% | -1.0 (-6.1 to +4.1) |
| All 564 | 85.9% | 83.2% | -2.7 (-5.1 to -0.2) |
| Completion tokens per answer | 191 | 138 | |

M1 opens 1,681 of its 1,692 general answers with a one-line `Approach:`, which the base never does. On a
word problem it states a plan in a sentence and the answer, in place of the worked steps, and is wrong more
often. Knowledge and Python are within noise. The short format has to stay tied to the timing task: the
next run mixes in the base model's own answers to ordinary questions.

## Ministral run M2: M1 plus replay rows

M1's general-ability drop came from one habit, the one-line `Approach:` on every answer. M2 adds replay rows
to M1's file: the base model's own answers to ordinary questions, with no system prompt, so the short format
stays tied to the timing task (`rtlbench/replay.py`). The prompts are 400 first messages of English
conversations in OpenAssistant/oasst1 (Apache-2.0), written by people; none is a question of the
general-ability check. The base answered them at temperature 0.05, and 287 answers of at most 6,000
characters are kept. `data/m2/sft_written.jsonl`: 1,969 rows (M1's 1,682 and the 287), same recipe as M1
(`train/modal/m2_sft_written.yaml`, 18 minutes), all of it one command: `bash scripts/run_m2.sh`.

General ability, three seeds each (`runs/general-m/`):

| Correct, mean of 3 seeds | Base | M1 | M2 | M2 minus base (95% interval over items) |
|---|---|---|---|---|
| MMLU (200) | 77.7% | 75.5% | 77.7% | 0.0 (-4.2 to +4.2) |
| GSM8K (200) | 95.2% | 90.7% | 95.7% | +0.5 (-2.2 to +3.2) |
| HumanEval (164) | 84.6% | 83.5% | 85.6% | +1.0 (-3.5 to +5.5) |
| All 564 | 85.9% | 83.2% | 86.3% | +0.5 (-1.8 to +2.7) |

M2 answers knowledge and arithmetic questions as the base does, with no `Approach:` line; it keeps the line
on the Python tasks and on every timing answer.

The timing task, one sample per item, temperature 0.05 (`runs/eval-modal-m2/`):

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Base, eval (279) | 12.2% | 14.7% | 13.3% | 13.4% |
| M1, eval (279) | 67.4% | 72.4% | 72.8% | 70.8% |
| M2, eval (279) | 68.5% | 72.0% | 68.8% | 69.8% |
| M1, development set (143) | | 64.3% | 64.3% | 64.3% |
| M2, development set (143) | 67.8% | 69.9% | 67.8% | 68.5% |

M2 minus M1 is -1.1 points on the eval set (95% interval -5.0 to +3.0) and +4.5 on the development set
over the seeds both have (-1.4 to +10.8): no measurable change on the timing task. Pooled over M2's three
eval seeds: combinational 72.2%, sequential 63.7%, mean reward 0.679, 681 tokens per answer, 211 of 279
items solved in at least one seed. By family on the eval set: abs_diff 1.00, ripple_arith 1.00,
serial_shift 0.97, minmax 0.93, shift_add_mul 0.92, normalize 0.85, popcount 0.82, pipeline 0.74, mac 0.73,
retime 0.61, prefix_scan 0.56, fir 0.52, mod_const 0.37, xor_network 0.00.

M2 keeps M1's timing result with the base model's general ability intact; M3 below builds on it.

## Ministral run M3: one self-training round on M2

M2's own proven answers, collected where they teach the most. Two ideas are borrowed from AlphaNIST
(arXiv 2610.13354), which learns robot assembly from a binary success reward: spend experience on tasks
solved only some of the time, and include starting points nearer to success.

1. New tasks. 250 more training tasks for mod_const, fir, retime, prefix_scan and pipeline over their whole
   size range (`data/m3/new_tasks.jsonl`, seed 2041; none shares a structure with a training, eval or
   development item). With the 1,055 training tasks they form a pool of 1,305.
2. First pass. One M2 answer per task at temperatures 0.05, 0.3 and 0.6, all proof-checked
   (`scripts/m3_stage1.sh`): 70.4%, 67.4% and 64.8% proven faster, no drift into gibberish. 622 tasks are
   solved at all three temperatures, 282 at two, 214 at one and 187 at none.
3. Success-guided second pass. 2,076 more answers at temperature 0.6: four for each task solved once, three
   for each solved twice, two for each never solved, none for the rest. 986 are proven faster, and 488 of
   the 683 tasks sampled gain at least one new proven design.
4. Training file. `rtlbench/selftrain.py` adds to M2's 1,969 rows up to two distinct proven designs for each
   task M2 solves only some of the time, one for each new task it always solves, and none for training tasks
   it always solves: 1,013 own rows (711 on training tasks, 302 on new ones), 2,982 rows in all
   (`data/m3/sft_written.jsonl`). The build stops if any row's task shares a structure with an eval or
   development item. Trained from the base model with M2's recipe (`train/modal/m3_sft_written.yaml`,
   549 steps, 27 minutes). Stages 2 to 4 and the evaluation are `scripts/m3_stage2.sh`.

One sample per item, temperature 0.05 (`runs/eval-modal-m3/`):

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Base Ministral 3 14B, eval (279) | 12.2% | 14.7% | 13.3% | 13.4% |
| M2, eval (279) | 68.5% | 72.0% | 68.8% | 69.8% |
| M3, eval (279) | 86.0% | 86.4% | 85.3% | 85.9% |
| M2, development set (143) | 67.8% | 69.9% | 67.8% | 68.5% |
| M3, development set (143) | 80.4% | 80.4% | 83.2% | 81.4% |

M3 minus M2 is +16.1 points on the eval set (95% interval over items +11.6 to +20.8) and +12.8 on the
development set (+6.8 to +19.1). Pooled over M3's three eval seeds: combinational 85.8%, sequential 86.1%
(M2: 72.2% and 63.7%), mean reward 0.822, 600 tokens per answer; 250 of the 279 items are solved in at
least one seed and 227 in all three; wrong-function answers fall from 177 to 65 of 837. A winning answer
recovers a median of 1.00 of the reference rewrite's gain, a median speed-up of 1.88x, and 204 of the 719
wins are faster than the reference. No eval or development answer repeats a training answer (compared with
the module name removed).

| Family, eval (3 seeds) | M2 | M3 |
|---|---|---|
| xor_network | 0.00 | 0.59 |
| mod_const | 0.37 | 0.87 |
| retime | 0.61 | 0.88 |
| mac | 0.73 | 1.00 |
| fir | 0.52 | 0.71 |
| pipeline | 0.74 | 0.93 |
| normalize | 0.85 | 0.95 |
| shift_add_mul | 0.92 | 1.00 |
| popcount | 0.82 | 0.88 |
| serial_shift | 0.97 | 1.00 |
| prefix_scan | 0.56 | 0.57 |
| abs_diff | 1.00 | 1.00 |
| ripple_arith | 1.00 | 0.96 |
| minmax | 0.93 | 0.86 |

xor_network moves most: M2 solved none of its eval items, but solved 46 of the 116 training tasks at least
once across the temperatures, and its own answers there share one recipe (each output bit as a fixed XOR of
input bits, with the masks computed by constant functions at elaboration time) that carries over.

General ability holds (`runs/general-m/`, three seeds): 86.3% of the 564 questions against the base's 85.9%
and M2's 86.3%; GSM8K 96.7%, HumanEval 86.0%, MMLU 76.2% (base 95.2%, 84.6%, 77.7%).

## Ministral run M4: a second self-training round

The same procedure once more, starting from M3 (`scripts/selftrain_round.sh m3 m4 data/m3/pool.jsonl 2042
xor_network,fir,prefix_scan,minmax,mod_const,retime 240 500`): 240 more new tasks (seed 2042), a pool of
1,545; M3 proves 83.0%, 81.4% and 78.9% of it faster at temperatures 0.05, 0.3 and 0.6, with 1,054 tasks
solved at all three, 357 at one or two and 134 at none; the second pass adds 1,456 answers (863 proven
faster, a new proven design for 387 of 491 tasks). The file takes at most 500 new rows, hardest tasks first
(806 qualified): `data/m4/sft_written.jsonl`, 3,482 rows, of which 1,513 are the model's own proven
answers. Same recipe (`train/modal/m4_sft_written.yaml`, 642 steps, 33 minutes).

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| M3, eval (279) | 86.0% | 86.4% | 85.3% | 85.9% |
| M4, eval (279) | 86.7% | 87.5% | 86.7% | 87.0% |
| M3, development set (143) | 80.4% | 80.4% | 83.2% | 81.4% |
| M4, development set (143) | 87.4% | 91.6% | 89.5% | 89.5% |

M4 minus M3 is +1.1 points on the eval set (95% interval over items -1.7 to +3.8), which is within noise,
and +8.2 on the development set (+3.0 to +13.5). Pooled over M4's three eval seeds: combinational 89.0%,
sequential 81.9% (M3: 85.8% and 86.1%), mean reward 0.842, 562 tokens per answer, 254 of 279 items solved
in at least one seed and 232 in all three. No eval or development answer repeats a training answer.

| Family (3 seeds) | M3 eval | M4 eval | M3 dev | M4 dev |
|---|---|---|---|---|
| xor_network | 0.59 | 0.76 | 0.46 | 0.86 |
| mod_const | 0.87 | 0.90 | 0.87 | 1.00 |
| popcount | 0.88 | 0.97 | 0.56 | 0.78 |
| pipeline | 0.93 | 0.97 | 0.94 | 0.95 |
| prefix_scan | 0.57 | 0.60 | 0.81 | 0.88 |
| fir | 0.71 | 0.67 | 0.78 | 0.83 |
| retime | 0.88 | 0.76 | 0.87 | 0.78 |
| minmax | 0.86 | 0.84 | 0.90 | 1.00 |
| normalize | 0.95 | 1.00 | | |
| mac | 1.00 | 0.94 | | |

The gains are in xor_network, mod_const and popcount; retime gives some back on both sets. General ability
(`runs/general-m/`, three seeds): 87.2% of the 564 questions against the base's 85.9% (difference +1.4,
-0.8 to +3.5); GSM8K 97.0%, HumanEval 86.4%, MMLU 78.2%.

M4 was chosen over M3 on the development set, so that set's 89.5% is no longer a blind number for M4; the
eval set, where the two runs are level, played no part in the choice. M5 below replaces it as the released
model.

## Blind test set

The development set chose M4 over M3, so it is not a blind test for M4. `scripts/blind_test.sh` builds one:
300 new tasks from seed 2050 over the eleven families that still have unused structures (normalize,
shift_add_mul and mac have none left), sharing no structure with any training, self-training, eval or
development task, and used for no decision. Base and M4, three seeds each, temperature 0.05
(`data/blind.jsonl`, `runs/eval-modal-blind/`):

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Base Ministral 3 14B | 5.0% | 6.0% | 4.3% | 5.1% |
| M4 | 85.0% | 87.0% | 86.7% | 86.2% |

Combinational (189 tasks): 7.9% and 85.2%. Sequential (111): 0.3% and 88.0%. By family, with a 95% interval
for M4's rate over tasks:

| Family | Tasks | Base | M4 | 95% interval |
|---|---|---|---|---|
| ripple_arith | 19 | 1.8% | 100.0% | 83-100% |
| serial_shift | 15 | 13.3% | 100.0% | 80-100% |
| minmax | 52 | 18.6% | 92.3% | 82-97% |
| pipeline | 33 | 1.0% | 91.9% | 76-97% |
| mod_const | 24 | 2.8% | 90.3% | 74-98% |
| retime | 33 | 0.0% | 87.9% | 73-95% |
| fir | 45 | 0.0% | 85.2% | 71-92% |
| prefix_scan | 19 | 10.5% | 84.2% | 62-94% |
| xor_network | 57 | 0.6% | 67.8% | 56-79% |
| abs_diff | 2 | 0.0% | 100.0% | |
| popcount | 1 | 0.0% | 66.7% | |

The blind rate (86.2%) agrees with the eval set's (87.0%). Family rates on the eval set rest on 11 to 29
tasks each and are rough: fir and retime read 67% and 76% there and 85% and 88% here, on more tasks.

## Behaviour check: instruction following and tool use

The general-ability check above covers knowledge, arithmetic and Python. `rtlbench/behaviour.py` adds the two
things it leaves out: 72 requests that each carry one rule a program can check (one word only, JSON with
given keys, exactly three bullets, all lowercase, a word limit, a fixed last sentence, two sentences, a bare
number, code only), and 40 requests with eight function tools attached (32 where one tool has to be called
with the right arguments, 8 where no tool applies). Every prompt is written in that file. No system prompt,
temperature 0.05, three seeds (`scripts/behaviour_check.sh`, `runs/behaviour/`):

| Correct, mean of 3 seeds | Base | M4 | M5 |
|---|---|---|---|
| Instruction following (72) | 96.3% | 85.2% | 95.8% |
| of which code only, no other text (8) | 100.0% | 0.0% | 100.0% |
| Tool use (40) | 92.5% | 85.8% | 92.5% |
| of which a tool has to be called (32) | 90.6% | 82.3% | 90.6% |

M4 had two habits the earlier checks did not see. Asked for code and nothing else, it still opened with an
`Approach:` line every time. And on the three requests to set a timer it made the right call, then repeated
it, once until the token limit. Both models answer three translation requests directly instead of calling
the translation tool; that is not a difference between them.

## Retrain rehearsal: the recipe reproduces

`scripts/retrain_rehearsal.sh` runs the released recipe again in full, from a fresh clone of the repository
placed in the Halo training image as `whitehalo` mounts a checkout: `bash rtl_timing/train.sh` (Halo's
trainer, then the adapter merge), same seed, same rows as M4. The retrained model against the M4 it repeats,
three seeds each:

| Proven equivalent and faster | M4 | Retrained | Difference (95% interval over items) |
|---|---|---|---|
| Eval set (279) | 87.0% | 88.5% | +1.6 (-1.6 to +4.5) |
| Blind set (300) | 86.2% | 86.6% | +0.3 (-2.8 to +3.6) |

The overall rate reproduces. Single families do not: on the eval set prefix_scan reads 0.73 in the retrained
model against 0.60, retime 0.88 against 0.76, normalize 0.87 against 1.00. A family's rate on 11 to 29 tasks
moves by ten points or more between two trainings of the same recipe.

## Ministral run M5: a second replay set

M5 is M4's recipe and M4's 3,482 rows plus 372 more replay rows aimed at the two habits above
(`rtlbench/replay2.py`): the base model's own answers to 150 coding requests (half of them asking for code
only), 180 tool-calling requests over sixteen tools (24 of them needing no tool) and 64 requests with an
explicit rule. None of those prompts, tools or topics is in the behaviour check. An answer is kept only if
it did what was asked: 136 of 156 tool calls, all 150 coding answers, 62 of 64 rule answers, all 24 no-tool
answers. Tool rows carry their schemas in a `tools` column (`tools_field: tools`).
`data/m5/sft_written.jsonl`: 3,854 rows, 708 steps, 36 minutes (`train/modal/m5_sft_written.yaml`,
`scripts/run_m5.sh`).

| | Base | M4 | M5 |
|---|---|---|---|
| Eval set, proven equivalent and faster (279) | 13.4% | 87.0% | 88.9% |
| Blind set (300) | 5.1% | 86.2% | 88.3% |
| Instruction following (72) | 96.3% | 85.2% | 95.8% |
| Tool use (40) | 92.5% | 85.8% | 92.5% |
| General ability (564: MMLU, GSM8K, HumanEval) | 85.9% | 87.2% | 86.1% |

M5's eval seeds are 90.7%, 86.4% and 89.6%. M5 minus M4 is +1.9 points on the eval set (95% interval -1.3
to +5.1) and +2.1 on the blind set (-2.0 to +6.1): the timing result is unchanged within noise, and both
habits are gone. Pooled over the three eval seeds: combinational 89.5%, sequential 87.3%, mean reward 0.855,
578 tokens per answer, 257 of 279 items solved in at least one seed and 238 in all three, about 19
wrong-function answers per seed. No eval or blind answer repeats a training answer. By family on the eval
set, M5 against M4: prefix_scan 0.83 and 0.60, retime 0.92 and 0.76, xor_network 0.83 and 0.76, minmax 0.91
and 0.84, shift_add_mul 0.69 and 1.00, normalize 0.87 and 1.00; these are the swings the retrain rehearsal
shows between two runs of one recipe.

M5 is the released model. The blind set was looked at when deciding that M5 had not regressed from M4, so it
is no longer a blind test for M5.

## Second blind set: the released model's blind number

The first blind set was looked at when M5 was compared with M4. `scripts/blind2_test.sh` scores the base and
M5 once on a second one, generated after M5 was trained and used for no decision: 299 new tasks from seed
2051 (`data/blind2.jsonl`; the generation run stopped one task short of 300), sharing no structure with any
earlier task. The same run scores both models on the development set. Three seeds, temperature 0.05
(`runs/eval-modal-blind2/`):

| Proven equivalent and faster | Seed 0 | Seed 1 | Seed 2 | Mean |
|---|---|---|---|---|
| Base, second blind set (299) | 8.0% | 7.0% | 6.7% | 7.2% |
| M5, second blind set (299) | 88.0% | 91.3% | 90.0% | 89.7% |
| Base, development set (143) | 4.9% | 7.0% | 5.6% | 5.8% |
| M5, development set (143) | 87.4% | 89.5% | 86.7% | 87.9% |

On the second blind set: combinational (179 tasks) 11.2% and 93.5%, sequential (120) 1.4% and 84.2%. By
family, with a 95% interval for M5's rate over tasks:

| Family | Tasks | Base | M5 | 95% interval |
|---|---|---|---|---|
| serial_shift | 19 | 7.0% | 100.0% | 83-100% |
| minmax | 44 | 28.0% | 97.7% | 88-100% |
| xor_network | 62 | 1.6% | 92.5% | 82-97% |
| ripple_arith | 12 | 0.0% | 91.7% | 65-99% |
| pipeline | 31 | 5.4% | 90.3% | 75-97% |
| prefix_scan | 15 | 22.2% | 86.7% | 62-96% |
| mod_const | 22 | 3.0% | 86.4% | 67-95% |
| fir | 49 | 0.0% | 85.0% | 73-93% |
| retime | 40 | 0.0% | 78.3% | 62-88% |
| abs_diff | 3 | 0.0% | 100.0% | |
| popcount | 2 | 66.7% | 100.0% | |

## Closing a clock target the original misses

A second reading of the same answers (`rtlbench/closure.py`; nothing is rerun and the model is never told a
period). Each task gets a required clock period that its original module cannot meet, so the original has
negative slack. An answer closes timing when it is proven equivalent and its critical-path delay fits in the
period. Mean of three seeds, for the released model M5:

| Required clock period | Base | M5 | Reference rewrite fits |
|---|---|---|---|
| **Second blind set (299)** | | | |
| 10% tighter than the original achieves | 6.6% | 87.2% | 100% |
| 25% tighter than the original achieves | 5.9% | 69.0% | 83% |
| 40% tighter than the original achieves | 5.5% | 52.3% | 59% |
| Within 5% of the reference rewrite | 5.2% | 57.2% | 100% |
| **Eval set (279)** | | | |
| 10% tighter than the original achieves | 12.9% | 86.4% | 100% |
| 25% tighter than the original achieves | 12.2% | 74.3% | 82% |
| 40% tighter than the original achieves | 9.3% | 54.8% | 59% |
| Within 5% of the reference rewrite | 10.5% | 63.1% | 100% |

A circuit that misses its clock by 10% is fixed about 87% of the time, and one that misses by 25% about 70%
of the time. The last column is the ceiling: the hidden reference rewrite itself fits the 40% target on 59%
of tasks. The periods are set relative to each original and use the benchmark's timing model (no flip-flop
setup time, wire delay or input and output constraints). For M4 on the first blind set the same reading
gave 84.4%, 66.7%, 46.9% and 55.4%.

## The one-command eval

`bash eval.sh MODEL [SEED]` scores a model from a clean checkout on one GPU with what the Halo training
image ships: it installs the prebuilt proof tools (40 seconds), samples one answer per eval item with plain
transformers (`rtlbench/local_generate.py`), proof-checks on the CPUs and prints the score. That image has
no model server, so sampling is slower than in the runs above, which used vLLM on the same weights. Seed 0
through the command, on one B200, against the same seed sampled with vLLM:

| Model | `eval.sh`, seed 0 | vLLM, seed 0 | Time for the command |
|---|---|---|---|
| Base Ministral 3 14B | 40 of 279 (14.3%) | 34 of 279 | 28 minutes |
| M3 | 240 of 279 (86.0%) | 240 of 279 | 15 minutes |
| M4 | 246 of 279 (88.2%) | 242 of 279 | 15 minutes |
| M5 | 252 of 279 (90.3%) | 253 of 279 | 19 minutes |

`bash fresh.sh SEED` generates new tasks from the same generator that avoid every structure used so far
(`data/used_structures.jsonl`), and `RTLBENCH_DATA=<file> bash eval.sh MODEL` scores a model on them.

## gpt-oss at a lower temperature: no gain

Ministral is evaluated almost deterministically and gpt-oss at temperature 1.0, where run 5 solves 82% of
the items within three tries and 62% on one. Base and run 5 on the eval set at temperature 0.2, seed 0
(`runs/eval-modal-t02/`):

| Proven equivalent and faster, seed 0 | Temperature 1.0 | Temperature 0.2 |
|---|---|---|
| Base | 50.9% | 35.5% |
| Run 5 | 62.7% | 60.9% |
| Run 5, the five weak families (111) | 37 | 44 |
| Run 5, the other nine families (168) | 138 | 126 |
| Run 5, completion tokens per answer | 3,205 | 2,129 |

The base stops answering: 86 of its 279 replies reach the token limit while still reasoning. Run 5 is
steadier, gains on the weak families and loses more on the strong ones. The eval stays at 1.0 for gpt-oss.

## Limits

- Setup timing at the RTL level only. Hold violations depend on clock skew and are fixed in physical
  design; an RTL rewrite scored by synthesis cannot see them.
- Sequential tasks are feed-forward pipelines and simple accumulate loops. Designs whose equivalence
  needs an arithmetic invariant (for example a carry-save accumulator) may come back unproven, which
  scores zero.
- Delay comes from ABC `stime` with no wire-load model, not a signoff timer.
- Proofs time out on some wide XOR and popcount circuits; the generator drops those.
- Open-source synthesis is weaker than commercial tools, so some of this
  headroom would not exist in a commercial flow.
