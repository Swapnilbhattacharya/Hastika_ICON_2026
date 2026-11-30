# HASTIKA — ICON 2026

Implementation accompanying the paper:

**HASTIKA: Kannada-English Code-Mixed Hate Speech
Detection and Target Classification**


Paper ID: 489

---

Paper Title: HASTIKA: Kannada-English Code-Mixed Hate Speech Detection and Target Classification

Authors: Swapnil Bhattacharya and Alisha Gurudutt Nayak

Manipal Institute of Technology,
Manipal Academy of Higher Education, India.

## Official Shared Task Results

| Task | Rank | Macro-F1 | Accuracy |
|---|---:|---:|---:|
| Task A | 4 | 0.842402 | 0.842432 |
| Task B | 8 | 0.643044 | 0.724747 |

## Experimental Results

| Experiment | Internal Macro-F1 |
|---|---:|
| Task A – Earlier five-model ensemble | 0.8396 |
| Task A – Final ten-model ensemble | 0.8452 |
| Task B – Weighted ensemble with class biases | 0.6253 |

## Notebooks
- [HASTIKA_TaskA_Final.ipynb](notebooks/Task%20A/HASTIKA_TaskA_Final.ipynb): Final ten-model Task A Binary hate speech classification using lexical and transformer   based ensembles.
- [Hastika_TaskA_prev version.ipynb](notebooks/Task%20A/Hastika_TaskA_prev%20version.ipynb): Earlier five-model stacking Task A experiment.
- [HASTIKA_TaskB_Final.ipynb](notebooks/Task%20B/HASTIKA_TaskB_Final.ipynb): Task B Six-category hate speech target classification experiment.

## Reproducibility

The notebooks contain the preprocessing, transliteration,
model configurations, evaluation procedures and recorded
experimental outputs.

Internal evaluation results and official shared-task scores
are reported separately. Historical prediction caches do
not capture all training settings.

For Task B, temperatures were fitted globally before
second-stage cross-validation.

The original dataset must be obtained through the
HASTIKA organizers.

## Dataset Reference

Kavatagi, S. and Rachh, R. (2025).
HASTIKA: hate speech and target identification in
Kannada-English code-mixed text.
Language Resources and Evaluation, 59, 2811–2856.

https://doi.org/10.1007/s10579-025-09836-1
