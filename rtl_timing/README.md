# rtl_timing

The code for [A 14B model that closes chip timing](../README.md): the benchmark and checker (`rtlbench/`),
the Halo configs and Modal jobs (`train/`), the eval and development tasks (`data/`), and the demo pages
(`demo/`). The README at the repository root describes the project and each path.

```bash
bash rtl_timing/eval.sh <model> <seed>     # score a model: one GPU, the Halo training image
bash rtl_timing/train.sh                   # retrain the released model: 36 minutes on a B200
bash rtl_timing/fresh.sh <seed>            # generate tasks that avoid every circuit used so far
```

The three scripts run from the repository root or from this folder.
