# A 14B model that closes chip timing

Ministral 3 14B post-trained with [Halo](https://github.com/whitecircle/halo) to write synthesizable, formally
verified Verilog.

[Writeup](https://huggingface.co/spaces/JagMaddipatla/rtl-timing-writeup) · [Results and demo](https://huggingface.co/spaces/JagMaddipatla/rtl-timing-closure) · [Model](https://huggingface.co/JagMaddipatla/ministral3-14b-rtl-timing) · [Dataset](https://huggingface.co/datasets/JagMaddipatla/rtl-timing-bench)

## Summary (tldr)

Ministral 3 14B is a small model that can effortlessly be run unquantized (native FP16/BF16) on one GPU. After post-training with Halo, it takes a Verilog
circuit that violates design timing and rewrites it into one that is faster. Every accepted rewrite
synthesizes to real gates and is formally proven to behave exactly like the original circuit. Before training, it
managed that on 13.4% of circuits it had never seen. After training this jumped to 88.9%. Furthermore, 89.7% was achieved on 299 more chip designs
that I held back until the end. Given a clock target that the original circuit misses by 10%, the post-trained Ministral's rewrite
meets that target 87% of the time.

| | Base Ministral 3 14B | Tuned |
|---|---|---|
| Eval tasks proven equivalent and faster (279, three seeds) | 13.4% | 88.9% |
| Combinational (200) | 18.3% | 89.5% |
| Sequential (79) | 0.8% | 87.3% |
| Blind tasks from a later seed, used for no decision (299) | 7.2% | 89.7% |
| Development tasks from a later seed (143) | 5.8% | 87.9% |
| General ability (564 questions: MMLU, GSM8K, HumanEval) | 85.9% | 86.1% |
| Instruction following (72 requests with a checkable rule) | 96.3% | 95.8% |
| Tool use (40 requests with function tools) | 92.5% | 92.5% |

## Reproduce

```bash
git clone https://github.com/Jag-M/halo && cd halo && git checkout ft-mistral
bash rtl_timing/eval.sh mistralai/Ministral-3-14B-Instruct-2512-BF16 0     # base: about 14%
bash rtl_timing/eval.sh JagMaddipatla/ministral3-14b-rtl-timing 0          # tuned: about 89%
bash rtl_timing/train.sh                                                   # retrain: 36 minutes on a B200
bash rtl_timing/fresh.sh 4242 200 /tmp/fresh.jsonl                         # 200 new tasks, none used before
```

One GPU and the Halo training image (`public.ecr.aws/whitecircle/halo:blackwell-1.3.0`) is all that is
required. `eval.sh` installs the prebuilt proof tools, samples the 279 eval items, proof-checks them and
prints the score. Measured on one B200: 19 minutes for the tuned model and 28 for the base model, whose
answers are longer. No token is needed, and tools and results go under `~/.cache/rtlbench`, not into the
repository.

`train.sh` reads the training set (3,854 rows) from the HuggingFace dataset and merges the LoRA adapter
into the base weights, so the result can be scored with `eval.sh`. A task file from `fresh.sh` is scored
with `RTLBENCH_DATA=/tmp/fresh.jsonl bash rtl_timing/eval.sh <model> 0`.

The checker runs on CPUs alone:

```bash
cd rtl_timing && ./setup.sh          # prebuilt Yosys, ABC, rIC3 and the Sky130 library into ./tools, about 2 minutes
python -m pytest -q tests            # 32 tests of the checker
```

## Repository

This is a fork of [whitecircle/halo](https://github.com/whitecircle/halo) at Halo 1.3.0, made for the White
Circle Halo Competition (December 2026, `ft-mistral` track). The project is in `rtl_timing/` and
`competition/`. Everything else is Halo, unchanged; its own README is [HALO_README.md](HALO_README.md).

| Path | What it is |
|---|---|
| `rtl_timing/eval.sh` | Scores a model: one answer per eval task, each proof-checked and timed |
| `rtl_timing/train.sh` | Retrains the released model with Halo and merges the adapter |
| `rtl_timing/fresh.sh` | Generates new tasks whose family and parameters were used nowhere in this work |
| `rtl_timing/setup.sh` | Installs the prebuilt proof and synthesis tools |
| `rtl_timing/rtlbench/checker.py` | The checker: lint, equivalence proof, critical-path delay |
| `rtl_timing/rtlbench/families.py`, `generate.py` | The circuit families and the task generator |
| `rtl_timing/rtlbench/teacher.py`, `distill.py`, `selftrain.py`, `replay.py`, `replay2.py` | Builders of the training data: teacher designs, the model's own proven answers, replay rows |
| `rtl_timing/rtlbench/general.py`, `behaviour.py`, `closure.py` | General-ability, instruction-following and tool-use checks, and the clock-target results |
| `rtl_timing/rtlbench/reward.py`, `rollout.py`, `reweight.py`, `wins.py` | The earlier reinforcement-learning runs on gpt-oss-20b |
| `rtl_timing/train/` | Halo configs for every run (M1 to M5 and the gpt-oss runs) and the Modal jobs that ran them |
| `rtl_timing/data/` | The 279 eval tasks, the 143 development tasks, and the list of every circuit used |
| `rtl_timing/tests/test_checker.py` | 32 tests of the checker |
| `rtl_timing/demo/` | Source of the demo and writeup pages |
| `competition/` | The competition entry: the manifest, a one-page summary, and the run log (`RTL_TIMING.md`) |

The training set and the blind set are in the [dataset](https://huggingface.co/datasets/JagMaddipatla/rtl-timing-bench). The [writeup](https://huggingface.co/spaces/JagMaddipatla/rtl-timing-writeup) adds a background
section for readers new to chip design and the platforms used.

## How an answer is judged

Every answer goes through a checker with two jobs:

1. **Prove it is the same circuit.** A formal equivalence checker considers every possible input (as opposed to a sample/fuzzing).
   For circuits with memory it proves the two designs match on every clock cycle starting from reset.
2. **Measure whether it is faster.** The original and the rewrite are both synthesized to real gates from
   an open manufacturing library (SkyWater's Sky130), and the tool reports the delay of the critical path.

An answer counts only if the proof passes and the critical path is at least 2% shorter. The same rule
decides what goes into the training data, so the model only ever learns from answers that were proven.

A note for readers who do know hardware: what I measure is critical-path delay, the same way for both kinds
of circuit. For a combinational module it is the longest path from any input to any output. For a clocked
one it is the longest path between register boundaries (register to register, input to register, register
to output). A combinational module has no clock and no setup check of its own; its critical path is what
would limit the clock once it sits between registers. I do not assume a clock period, so the headline score
is about removing delay, not about passing a particular constraint. The section on clock targets below
reads the same results the other way.

## Benchmark

I wrote a generator, `rtlbench`, that produces tasks from 14 families of circuits: ten combinational and
four clocked. Each task is a correct but slow module. Alongside it sits a reference rewrite that the model
never sees, which tells me how much delay there is to recover; tasks with less than 15% to gain are thrown
out. I also surveyed families where the open-source tools already find the fast form on their own (adder
chains, priority encoders and five others) and left those out, because a model cannot improve on them.

The checker is deliberately hard to fool:

- Clocked circuits go through bounded model checking to find bugs quickly, then k-induction and IC3 for a
  proof that holds forever, starting from reset. A rewrite may move, add or re-encode registers, or add a
  stated number of pipeline stages.
- Combinational circuits are checked with a Yosys miter and ABC's equivalence check.
- Undefined values are forced to zero on both sides, so a design cannot pass the proof and then synthesize
  to something faster. Changed ports, latches, combinational loops, black boxes and simulator-only tricks
  are rejected. Thirty-two tests hold the checker to this, including every cheat I could think of.

Scoring a model is one command, `bash rtl_timing/eval.sh <model> <seed>`, which runs on one GPU inside the
Halo training image.

## Training

Everything is supervised fine-tuning with Halo: LoRA at rank 64 on the language model, 16-bit weights,
three epochs on a B200.

- M1 (70.8%) learned from a teacher. A larger open model, gpt-oss-120b, attempted the 1,055 training
  tasks with up to two designs per task (proven answers were kept). Ministral has no hidden
  reasoning channel so each training answer is one line stating the approach followed by the code.
- M2 (69.8%) was geared towards fixing an artifact. M1 answered every question with a one-line "Approach:" and
  a terse answer, and lost 4.5 points on arithmetic word problems because it stopped showing its work.
  Mixing in 287 of the base model's own answers to ordinary questions kept the terse format to this task.
  General ability reappeared and the timing score held.
- M3 (85.9%) trained on Ministral's own proven answers. Sampling at three temperatures showed which tasks
  it solves only some of the time. Those tasks got the most extra attempts, tasks it never solved got a few,
  and tasks it always solved got none. I also generated 250 new tasks; this round added 16 points.
- M4 (87.0%) repeated that round starting from M3. The eval set barely moved, but the development set
  rose from 81.4% to 89.5%.
- M5 (88.9%) is the model I am releasing. When checking M4, two artifacts were uncovered. When asked for code and nothing
  else, it still opened with "Approach:", and on some tool calls it made the right call and then fell into
  repetition. I added 372 more of the base model's own answers to coding requests, tool-calling requests,
  and requests with an explicit rule. Both artifacts ended up disappearing and the timing score held.

The two sampling ideas in M3 come from AlphaNIST (arXiv 2610.13354). Zhang et al. found that it is more fruitful to
spend experience where success is uncertain, and include starting points that are closer to success + are in distribution.
A formalized proof provides an analogous signal.

| Run | Training rows | Eval (3 seeds) | Development set | General ability |
|---|---|---|---|---|
| Base | | 13.4% | 5.8% | 85.9% |
| M1: teacher's proven designs | 1,682 | 70.8% | 64.3% | 83.2% |
| M2: plus replay rows | 1,969 | 69.8% | 68.5% | 86.3% |
| M3: plus one self-training round | 2,982 | 85.9% | 81.4% | 86.3% |
| M4: plus a second round | 3,482 | 87.0% | 89.5% | 87.2% |
| M5: plus a second replay set | 3,854 | 88.9% | 87.9% | 86.1% |

## Model Learnings

- **Functional consistency**
  - The base model changed the circuit's function on 182 of 279 eval tasks. The tuned model does that on about 19, so the circuits maintain functional consistency far more often.
- **It found a novel solution set**
  - CRC-style XOR networks were the hardest family for every teacher I tried, and M2 solved none of them on the eval set. But it solved a few training tasks some of the time, and its own solutions shared an interesting technique: write each output bit as a fixed XOR of input bits, and compute which bits with constant functions the tool evaluates up front. Trained on its own approach, it now applies it to polynomials it has never seen, and that family went from 0% to 83%.
- **Faster designs**
  - A typical winning answer recovers all of the gain of my hidden reference rewrite, a 1.88x speed-up, and about a quarter of the wins are faster than the reference.

  Some categories had limitations. On the eval set: shift-and-add multipliers (69%) and FIR filters (70%). On the larger blind set, retiming (78%).

## Closing a clock target the original misses

The circuits in question have a clock period to meet, but they miss it. Do the rewrites from post-trained Ministral meet it?
I give each task a required period that its original cannot meet; as a result, it starts out violating timing, and I can then
count the answers that are proven equivalent and fit. The actual period is never disclosed to the model.

| Required clock period | Base | M5 | Reference rewrite fits |
|---|---|---|---|
| **Blind set (299)** | | | |
| 10% tighter than the original achieves | 6.6% | 87.2% | 100% |
| 25% tighter than the original achieves | 5.9% | 69.0% | 83% |
| 40% tighter than the original achieves | 5.5% | 52.3% | 59% |
| Within 5% of the reference rewrite | 5.2% | 57.2% | 100% |
| **Eval set (279)** | | | |
| 10% tighter than the original achieves | 12.9% | 86.4% | 100% |
| 25% tighter than the original achieves | 12.2% | 74.3% | 82% |
| 40% tighter than the original achieves | 9.3% | 54.8% | 59% |
| Within 5% of the reference rewrite | 10.5% | 63.1% | 100% |

A circuit that misses its clock by 10% gets fixed about 87% of the time, and one that misses
by 25% about 70% of the time. The last column is the ceiling. My reference rewrite, roughly what an
engineer would write, itself fits the 40% target on only 59% of tasks. The periods are set relative to each
original, and the timing model is the benchmark's as well ( no flip-flop setup time, no wire delay, no input or
output constraints).

## Verifying Results

- Training, eval, development, and blind tasks come from different random seeds, and no two tasks share a
  family and parameters. Each new batch excludes every task generated before it, and the script that builds
  a training file stops if a row's task is also an eval or development task.
- No eval or development answer repeats a training answer.
- Every score is the mean of three seeds. For the final model on the eval set they were 90.7%, 86.4% and
  89.6%.
- The 299 blind tasks were generated after M5 was trained. They give 89.7%, against 7.2% for the base model.
- Per-family rates were somewhat rough. A family has only 11 to 29 tasks on the eval set, and when I trained
  a second time with the same data and settings, single families moved by ten points or more while the
  overall rate held. On the blind set, where the largest families have 40 to 62 tasks, FIR filters score
  85%, retiming 78% and XOR networks 93%.

## What did not work

I started this project on a different model (gpt-oss-20b) and with a different plan. Some of what I
attempted first did not yield favorable results. Here is what was tried initially.

- **Reinforcement learning from the same reward.** Two offline GRPO runs were initialized. One run solely changed the length of the answers,
  while the other taught the model to avoid writing valid Verilog. This resulted in a fall to
  27.6% against a 50.9% base.
- **A much stronger tutor.** Frontier models could prove around 83% of the hardest tasks, so I paid for its answers.
  However, its designs were two to three times longer than the student's and were built from hand-written helper
  functions. The student attempted to copy this style without proper transfer of skill, resulting in a 3x increase of compilation failures.
  From that point onwards, a tutor only helps when the student could have also written that answer.
- **Showing the model a timing report.** Revealing an initial timing report as an input helped neither the student nor the teacher.

gpt-oss-20b, trained the same way through the first stage, reaches 61.9% against a 50.5% base. Those runs
are in the repository too.

## Third-party material

| What | Version | Use |
|---|---|---|
| mistralai/Ministral-3-14B-Instruct-2512-BF16 | Hub release | Base model; its own answers are the replay rows |
| openai/gpt-oss-120b (through OpenRouter) | | Teacher designs |
| gpt-6.2-sol (OpenAI) | | 170 tutor designs |
| OpenAssistant/oasst1 | Apache-2.0 | 400 general prompts for the replay rows |
| MMLU, GSM8K, HumanEval | test splits | General-ability check only, never trained on |
| OSS CAD Suite (Yosys, ABC, rIC3) | 2026-12-01 | Proof and synthesis |
| SkyWater Sky130 high-density library | | Timing |
| Halo | 1.3.0 | Training |

### What is new and what it builds on

Built on others' work: the base model (Ministral 3 14B), Halo for training, Yosys, ABC and rIC3 for the
proofs and synthesis, the Sky130 library for timing, teacher answers from gpt-oss-120b and gpt-6.2-sol,
prompts from oasst1.

New in this project:

- `rtlbench`: a generator of timing tasks in 14 circuit families, each with a hidden reference rewrite, and
  a checker that turns the open-source tools into one verdict (proven equivalent or not, and how much faster).
- A training set whose 3,195 Verilog answers were all proven by that checker. 1,513 of them are the model's
  own, collected by sampling it where it was unsure.
- The post-trained model, which goes from 13.4% to 88.9% on unseen timing tasks and keeps the base model's general
  ability.

## Limits and next steps

This is not yet a fully mature tool that can be pointed at an arbitrary design, and for now is limited to the circuit families utilized. The timing is static timing on an open library at the RTL level, with no wire delay, and hold
timing and physical design are out of scope. Faster designs also can come at the expense of area. And about one answer in nine is
still not a proven improvement, so the checker has to stay in the loop.

What convinces me that this can go further is that the reward needs no reference answer. Any synthesizable module can be deterministically checked to be functionally equivalent and measurably faster, so the same self training loop could run
on real open-source hardware instead of generated families. I hope for this to be the next step.
