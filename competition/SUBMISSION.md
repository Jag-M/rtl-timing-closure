# Submission

<!-- One page at most. This file says in words what submission.yaml says in fields, so keep the two in step:
update this file in the same commit as the manifest, and state no number here that the manifest does not hold. -->

## Track

- Track: ft-mistral
- Model: mistralai/Ministral-3-14B-Instruct-2512-BF16
- Category (optimization tracks): <!-- data-processing | tokenization | sft-step-time | async-rl | weight-sync | other -->
- Reference row (optimization tracks): <!-- the row ID, the same value as extra.reference_row in submission.yaml -->
- Best-use tracks: modal
- Team lead: @Jag-M
- Branch of the public fork that holds the final code: ft-mistral

## What changed and why

Ministral 3 14B is fine-tuned with Halo (SFT, LoRA on the language model, BF16 quantization on one B200) to rewrite slow
chip designs (Verilog modules) into one that is faster after synthesis. An answer counts only when a formal equivalence
proof passes and the critical-path delay drops by at least 2% (the longest input-to-output path of a
combinational module, the longest path between register boundaries of a clocked one), so every timing row
of the training set and every score is checked by proof, not by tests. The work is in `rtl_timing/`: a
checker (Yosys, ABC, rIC3 on Sky130), a task generator over 14 circuit families, the data builders, and the
eval. Training data is built in steps: a teacher model's proven designs; two rounds of the model's own
proven answers, sampled where it succeeds only some of the time; and replay rows, the base model's own
answers to ordinary, coding, tool-calling and rule-following requests, which keep its general behaviour.
Every run and result is in `competition/RTL_TIMING.md`.

## Result

Eval items whose rewrite is proven equivalent and has a critical path at least 2% shorter, percent of 279
items: 13.4 for the base model, 88.9 for the tuned model. One answer per item, temperature 0.05,
12,000-token limit, mean of eval seeds 0, 1 and 2, one B200; training seed 20261210.

- Eval seed 0: 12.2 and 90.7. Seed 1: 14.7 and 86.4. Seed 2: 13.3 and 89.6 (sampled with vLLM).
- Eval seed 0 through `rtl_timing/eval.sh` (transformers sampling): 14.3 and 90.3.
- Combinational items (200): 18.3 and 89.5. Sequential items (79): 0.8 and 87.3.
- Blind set, 299 unseen tasks used for no decision, 3 seeds: 7.2 and 89.7.
- Development set, 143 unseen items, 3 seeds: 5.8 and 87.9. Earlier held-out set, 300 tasks: 5.1 and 88.3.
- General ability, percent correct on 564 non-Verilog questions, 3 seeds: 85.9 and 86.1.
- Instruction following, 72 requests with a checkable rule: 96.3 and 95.8. Tool use, 40 requests: 92.5 and 92.5.
- Retraining the previous run's recipe from a clean checkout gave 88.5 where the first run gave 87.0.

## How to reproduce

```bash
bash rtl_timing/eval.sh JagMaddipatla/ministral3-14b-rtl-timing 0     # any <model> <seed>
```

One GPU and the Halo training image is all that is required. It installs the prebuilt proof tools, samples the 279 eval
items, proof-checks them and prints the score. Measured on one B200: 19 minutes for the tuned model, and
longer for the base model, whose answers are longer. `bash rtl_timing/train.sh` retrains the model, and
`bash rtl_timing/fresh.sh <seed>` generates new tasks that avoid every circuit used so far.

Model: https://huggingface.co/JagMaddipatla/ministral3-14b-rtl-timing. 

Dataset: https://huggingface.co/datasets/JagMaddipatla/rtl-timing-bench. 

Writeup: https://huggingface.co/spaces/JagMaddipatla/rtl-timing-writeup. 

Results and demo: https://huggingface.co/spaces/JagMaddipatla/rtl-timing-closure.

## What it builds on

<!-- Anyone else's published work you reused, with links, or "nothing". The same entries as builds_on. -->

- [OpenAssistant/oasst1](https://huggingface.co/datasets/OpenAssistant/oasst1): 400 general prompts for the
  replay rows; the answers are the base model's own.
- [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) (Yosys, ABC, rIC3): the equivalence proofs
  and synthesis.
- [SkyWater Sky130](https://github.com/google/skywater-pdk) high-density standard-cell library: timing.
- [AlphaNIST](https://arxiv.org/abs/2610.13354), Zhang et al.: the two sampling ideas used in self-training.

## Limits

The tasks come from 14 generated circuit families; the model has not been shown to rewrite arbitrary
designs. Delay is ABC static timing on Sky130 with no wire-load model, at the RTL level. Family rates rest
on few tasks and move between trainings; in this checkpoint the weakest are shift_add_mul (69%) and fir
(70%) on the eval set and retime (78%) on the blind set. The development set and an earlier held-out set
were looked at when choosing between checkpoints; the blind set was not.

## Acknowledgment

<!-- Filled once per participant, after reading the Competition Terms and the README of this branch. -->

- Rules read and accepted by: @Jag-M, 2026-12-02
