# WM_Occupancy_OccWorld (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `prediction.world_dynamics` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **fail**, seed repeats 0/3 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - not better than repeating the last scan
- val IoU of occupied cells, 0.5-2 s ahead: **0.2854** (reference: 0.3949)
- Training loss, first 10 % -> last 10 % of steps: 5.24471 -> 0.0887
- Our setup is a small, simplified benchmark with a fixed budget and no tuning (see the docstring of the
  script in `code/`), so the cause may be our simplification rather than the method.

## Help wanted: making it converge

Have you trained this model successfully, or can you see what our setup is missing? We would be glad to hear
from you. Please open an **issue** or a **pull request** with:

- the settings (learning rate, schedule, batch size, number of steps) or code changes that made it converge,
- the data you used and the result you obtained,
- any known pitfalls of the method.

Contributions that reach a pass will be credited in this README.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI tracking LiDAR sequences, 0.5 s steps |
| Verdict | **fail** - not better than repeating the last scan |
| Metric | val IoU of occupied cells, 0.5-2 s ahead = **0.2854** (reference: chance / trivial baseline = 0.3949) |
| Training loss, first 10 % → last 10 % | 5.24471 → 0.0887 |
| Compute | 0.141 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/3 pass |

![training loss](results/curve.png)

## Notes

OccWorld (Zheng et al. 2023): scene tokenizer (VQ-VAE) and a spatial-temporal transformer that predicts the tokens of the next steps. Workshop: 16 x 16 tokens, 512 codes, all future steps from learned queries with a causal temporal mask; per step [0.32, 0.292, 0.272, 0.257], reference [0.46, 0.401, 0.37, 0.349]; last scan moved with the ego motion 0.4406 (information); 976 train / 484 val windows, 12000 steps, batch 16; peak VRAM 4.3 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/seq4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/seq4.py --model occworld
python - <<'EOF'
import json; print(json.load(open("runs/seq4_occworld/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
