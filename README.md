# SSL_Video_CoCLR

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI-MOTS clips (speed / yaw probe) |
| Verdict | **pass** - converged, probe below random-init error |
| Metric | clip-probe test MSE (speed, yaw rate; std units) = **0.6198** (reference: chance / trivial baseline = 0.6285) |
| Training loss, first 10 % → last 10 % | 3.4593 → 0.38039 |
| Compute | 0.028 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

CoCLR (Han et al. 2020) reduced: RGB encoder and frame-difference encoder (Workshop substitute for TV-L1 flow); stage 1 (first half): InfoNCE per modality (tau 0.1, queue 2048); stage 2: the RGB encoder's positives are extended by the 5 nearest queue entries in the frame-difference space (multi-instance InfoNCE), and vice versa; probe on the RGB encoder; 4000 steps x 32 clips; probe 1333 / 640 clips; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ssl_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ssl_b.py --model coclr
python - <<'EOF'
import json; print(json.load(open("runs/sslb_coclr/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
