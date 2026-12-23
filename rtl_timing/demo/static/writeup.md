# A 14B model that closes chip timing

Jag Maddipatla (Github @Jag-M)

Team lead: @Jag-M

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

## Background for readers new to chip design

A digital chip works to a clock that can tick billions of times a second; on every tick, signals
leave one row of memory cells, run through logic gates, and have to arrive at the next row
before the following tick.

The slowest of those trips is called the critical path, and it sets the pace for the whole chip (weakest link in the chain). If the
clock ticks every nanosecond and one path needs 1.2 ns, the cell at the end of that path captures a value that
has not settled yet, and the chip computes garbage. That is a timing violation. Fixing every one of them
before a chip is manufactured is called timing closure, and it is one of the slowest, most iterative parts
of finishing a design.

Engineers describe circuits in a language called Verilog, at a level called RTL (acronym for register-transfer level). A tool turns that
description into gates. When a path is too slow, the engineer goes back to the Verilog and reshapes the
logic so that it does the same job in fewer steps. For example, finding the largest of eight numbers by comparing them
one after another takes seven comparisons in a row. However, running them as a tournament bracket takes three
rounds, providing the same answer with less than half the delay. Real fixes are variations on that idea, and intuition for what
fixes apply where is built by human engineers over a period of years.

Two things make this a hard job to hand to a language model. First, "almost right" is worthless. A defective chip that has been 
manufactured cannot be patched easily, so a rewrite that differs from the original on one input in a billion 
is a failed product. Second, language models are very good at producing code that
looks right. What mattered to me was not whether a model is capable of writing plausible Verilog, but whether
it can write Verilog that is provably the same circuit and measurably faster.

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

## Reproduce

```bash
git clone https://github.com/Jag-M/halo && cd halo && git checkout ft-mistral
bash rtl_timing/eval.sh mistralai/Ministral-3-14B-Instruct-2512-BF16 0     # base: about 14%
bash rtl_timing/eval.sh JagMaddipatla/ministral3-14b-rtl-timing 0          # tuned: about 89%
bash rtl_timing/train.sh                                                   # retrain: 36 minutes on a B200
```

Model: [JagMaddipatla/ministral3-14b-rtl-timing](https://huggingface.co/JagMaddipatla/ministral3-14b-rtl-timing).
Dataset: [JagMaddipatla/rtl-timing-bench](https://huggingface.co/datasets/JagMaddipatla/rtl-timing-bench).
Results and demo: [JagMaddipatla/rtl-timing-closure](https://huggingface.co/spaces/JagMaddipatla/rtl-timing-closure).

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

## Platforms used

| Platform | What ran there | How much |
|---|---|---|
| Modal | All training (one B200 per run), all sampling and evaluation, the eval and retrain rehearsals in Halo's image | about $102 of credits |
| OpenRouter | gpt-oss-120b teacher answers; early baselines | about $12 |
| OpenAI | Frontier tutor answers | about $23 |
| Nebius Token Factory | A comparison of open models as tutors | about $7 |
| HuggingFace | Model, dataset and this page; one early six-step trial run on Jobs | |

### How each platform was used

Modal was used to run every task that necessitated a GPU. It runs Halo's public images and keeps files on a volume between jobs, which suited a project made of many short jobs. Each job
is described by a Python file in `rtl_timing/train/`. It starts one B200 for a single training run, a single round
of sampling or a single rehearsal, and the GPU shuts down when that finishes.

- Training: Halo's trainer inside Halo's public training image, pulled unchanged from its registry. M1 to M5 all ran this way. M5 took 36 minutes, with the LoRA merge in the same job.
- Sampling: a vLLM server in Halo's serving image loads a checkpoint on one B200 and answers a whole task
  file. That covers three seeds of every eval, development and blind result here, both self-training rounds
  at three temperatures, and the general-ability, instruction-following and tool-use checks. The proofs and
  synthesis run afterwards on a CPU machine.
- Storage: one Modal volume holds the base model's download alongside every checkpoint and merged model. Every
  batch of answers is also stored here. A sampling job reads the model a training job wrote.
- Rehearsals of the judges' rerun: from a fresh clone of the repository, in the same public image, I ran
  `eval.sh` on the base and tuned models (14.3% in 28 minutes, 90.3% in 19), a six-step `train.sh`, and a
  full retrain.
- Cost: about $102 of credits. Each job's time limit served as the spending cap.

The other platforms did one job each:

- OpenRouter served gpt-oss-120b (the teacher). It attempted the 1,055 training tasks, and its proven
  answers are 1,512 of the 3,854 training rows. The early baselines ran here too.
- OpenAI served the frontier tutor, gpt-6.2-sol. 170 of its proven designs are in the training data.
- Nebius Token Factory ran a comparison of open models as tutors.
- HuggingFace hosts the model, the dataset and this page. One early six-step trial of Halo ran on
  HuggingFace Jobs.

Claude code was used. No model or person judged an answer. Every score in this writeup came from the checker in `rtl_timing/rtlbench/checker.py`, a deterministic program that runs
open-source tools. Yosys and ABC prove a combinational rewrite to be functionally equivalent, rIC3 proves the same for a clocked design. ABC reports the critical-path delay of both circuits on the Sky130 library. An answer it cannot prove
within its time limit counts as a failure.

## Limits and next steps

This is not yet a fully mature tool that can be pointed at an arbitrary design, and for now is limited to the circuit families utilized. The timing is static timing on an open library at the RTL level, with no wire delay, and hold
timing and physical design are out of scope. Faster designs also can come at the expense of area. And about one answer in nine is
still not a proven improvement, so the checker has to stay in the loop.

What convinces me that this can go further is that the reward needs no reference answer. Any synthesizable module can be deterministically checked to be functionally equivalent and measurably faster, so the same self training loop could run
on real open-source hardware instead of generated families. I hope for this to be the next step.
