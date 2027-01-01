# Extension of the analysis plan (written 2026-12-05 08:33 UTC, before any prediction on the new targets)

Added after the Q02 results, because the external targets were too small for precise intervals.
New external targets: BUSIWHU, BREAST (public datasets; benign and malignant lesion images only).
Everything else is the Q02 analysis without change: same lesion crops, 25 % unlabeled calibration pool /
75 % evaluation split per target (grouped by patient where known), same FP32, PTQ-src, PTQ-tgt and QAT models,
same metrics, seed-ensemble delta AUC with patient-clustered paired bootstrap (2000 resamples), H1, H2, H3.
FP16 is not evaluated on the new targets (needs a GPU). Holm correction is reported for the new comparisons
alone and for the whole extended family. Results are reported whatever their direction.
