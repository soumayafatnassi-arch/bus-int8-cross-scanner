# INT8 quantization of breast ultrasound classifiers across scanners

Code for the article *INT8 quantization and the cross-scanner behaviour of breast ultrasound classifiers: ranking largely survives, operating points do not* by Soumaya Fatnassi (Applied College, King Faisal University), submitted to *Computer Methods and Programs in Biomedicine*.

The study trains ResNet-50, MobileNetV3-Large, MobileNetV2 and ShuffleNetV2 on one public breast ultrasound dataset at a time, converts every model to FP16 and to three INT8 variants (post-training quantization calibrated on source images or on unlabelled target images, and quantization-aware training), and compares each variant with its FP32 parent in-domain and on four datasets from other scanners.

## Running the notebooks

Every notebook was written for Google Colab and keeps its files in Google Drive: `MyDrive/BUS_crossscanner` holds the images and lesion crops, and `MyDrive/BUS_quantization` holds weights, predictions and results. Open a notebook, choose the runtime in the table, then *Runtime → Run all*. Each notebook reuses the files of the earlier ones, so they must run in this order.

| Notebook | Runtime | What it does | Paper |
| --- | --- | --- | --- |
| `data_preparation/01_data_preparation.ipynb` | CPU | Downloads Curated BUSI, BUS-BRA and BUS-UCLM and writes `index.csv` | 3.1 |
| `data_preparation/02_despeckle_crops.ipynb` | CPU | Lesion crops at 256 × 256; only the unfiltered `none` version is used here | 3.1 |
| `notebooks/Q01_train_fp32_fp16_qat.ipynb` | GPU (T4), about 1 h | Splits, FP32 training with three seeds, FP16 inference, quantization-aware training; writes `analysis_plan.md` | 3.2–3.4 |
| `notebooks/Q02_int8_evaluate_stats.ipynb` | CPU | INT8 models (PTQ-src, PTQ-tgt, QAT), metrics, patient-clustered bootstrap, Holm correction | 3.4–3.5, 4.1–4.4 |
| `notebooks/Q03_extra_external_targets.ipynb` | CPU | Adds BUSI-WHU and BrEaST as external targets; writes `analysis_plan_ext.md` | 3.2, 4.3 |
| `notebooks/Q04_two_more_architectures.ipynb` | GPU (T4) | MobileNetV2 and ShuffleNetV2 under the same protocol; writes `analysis_plan_arch.md` | 4.5 |
| `notebooks/Q05_latency_kernels.ipynb` | CPU | Latency with the x86 and oneDNN kernels, per-layer timing of ShuffleNetV2 | 4.6 |
| `notebooks/Q06_stats_second_cpu.ipynb` | CPU, 2–3 h | Statistics with 20,000 resamples, signed H1 test, pooled replication, own-threshold endpoint, rebuild of the INT8 models on a second CPU | 3.6, 4.3–4.6, Table S1 |

Notebook 02 also builds four despeckled versions of each crop for a separate study; they are not needed here.

## Data

The five datasets are public and are not redistributed in this repository: Curated BUSI, BUS-BRA, BUS-UCLM, BUSI-WHU and BrEaST (references 14–20 of the article). Notebooks 01 and Q03 download them from their original sources.

## Plans and splits

`plans/` holds the analysis plan, written and dated before any INT8 result existed, and its two dated extensions (external targets and architectures). `splits/` holds the patient-grouped splits of the source datasets and the calibration and evaluation pools of the external targets, so that every reported number can be recomputed on exactly the same images.

## Software

PyTorch 2.14.1 and torchvision 0.29.1 as installed on Colab, with eager-mode static INT8 quantization and the x86 back end; `requirements.txt` lists the other packages. INT8 predictions can differ slightly between processors and kernel libraries (Section 4.6 of the article).

## Licence

MIT (see `LICENSE`).
