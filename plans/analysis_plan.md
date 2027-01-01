# Analysis plan (written 2026-12-04 15:22 before any INT8 result was seen)

Variants per trained model: FP32 (reference), FP16, INT8 post-training static quantization calibrated
on source training images (PTQ-src), INT8 PTQ calibrated on unlabeled images of the target scanner
(PTQ-tgt, one quantized model per target), INT8 quantization-aware training (QAT).
Backend: PyTorch eager mode, 'x86' engine, default per-channel weight / per-tensor activation qconfig.

Primary endpoint: change in AUC versus the FP32 model of the same run (delta AUC), computed on the
seed ensemble (mean probability over seeds) with a patient-clustered paired bootstrap (2000 resamples),
Holm correction over all variant x target comparisons.
H1: |delta AUC| of PTQ-src is larger on unseen-scanner targets than on the in-domain test split.
H2: PTQ-tgt has a smaller AUC loss than PTQ-src on the same target.
H3: QAT keeps AUC within +/-0.02 of FP32 on every target (equivalence: 90% CI inside the margin).
Secondary: balanced accuracy at the threshold chosen on the source validation split (each variant's
own threshold, and the FP32 threshold to measure threshold drift), ECE (15 bins), Brier score,
prediction flip rate versus FP32, mean absolute change in predicted probability.
Thresholds and every other choice use the source validation split only; target labels are never used
for tuning. Target calibration pools (25 %) are excluded from every evaluation.
