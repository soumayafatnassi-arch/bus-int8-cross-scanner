# Extension of the analysis plan: two more architectures (written 2026-12-30 19:31 UTC, before any model of these architectures was trained)

Added after the Q02 and Q03 results, to test whether the findings hold beyond ResNet-50 and MobileNetV3-Large.
New architectures: mobilenet_v2, shufflenet_v2 (torchvision quantization-ready versions, ImageNet weights IMAGENET1K_V1).
Everything else follows Q01 to Q03 without change: same lesion crops; same source splits (BUS-BRA patient-level,
Curated BUSI image-level); same training recipe (AdamW, lr 1e-4, weight decay 1e-4, cosine schedule, 20 epochs on
BUS-BRA and 30 on BUSI, best epoch on source-validation AUC); seeds [0, 1, 2]; same QAT recipe (4 epochs,
lr 1e-5, BN statistics frozen for the last 2 epochs, observers frozen in the last epoch); same INT8 variants
(PTQ-src calibrated on 256 source training images, PTQ-tgt calibrated on the unlabeled 25 % pool of each target,
QAT converted to INT8); same targets and the same 25 % / 75 % calibration and evaluation split per target; same
metrics; same statistics (seed-ensemble delta AUC versus FP32, patient-clustered paired bootstrap with 2000 resamples),
with H1, H2 and H3 as in analysis_plan.md. Holm correction is applied within the comparisons of these two
architectures and reported separately from the Q02 and Q03 families. These results are a robustness check.

Latency, measured again: CPU, batch of one 224 x 224 image, one thread, FP32 and INT8 PTQ-src for all four
architectures (ResNet-50 and MobileNetV3-Large from Q01, and the two new ones), 20 warm-up runs, then
7 interleaved rounds of 50 timed runs (the order of the models changes in every round).
Reported: median over all timed runs, interquartile range, lowest and highest round median, and the CPU model.
