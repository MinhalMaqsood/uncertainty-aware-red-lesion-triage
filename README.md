# Uncertainty-Aware Small Red Lesion Detection for Diabetic Retinopathy Referral Triage

Lesion-level uncertainty, calibration and budget-constrained referral triage for microaneurysms and hemorrhages in fundus images.

MS thesis project, Department of Computer Science, Bahria University Karachi Campus.

> **Status: thesis proposal stage.** No experimental results exist yet. Code and results will be released after the experiments are completed, and findings will be reported whether positive, negative or inconclusive.

## Motivation

Small red lesions (microaneurysms and hemorrhages) are the earliest visible signs of diabetic retinopathy (DR), but they are tiny, low in contrast and inconsistently annotated, even by senior retinologists. Deep segmentation models usually return a single prediction without indicating when it should not be trusted. This project studies whether lesion-level confidence is reliable and whether it can direct a limited human-review budget. Pakistan has one of the highest reported diabetes burdens worldwide, which motivates the need for scalable screening support.

## Research Questions

- **RQ1:** How do lesion class (merged small red lesion vs. separate microaneurysm and hemorrhage) and lesion size affect lesion-level detection?
- **RQ2:** How reliable is lesion-level uncertainty against detection errors and annotator disagreement, and is it well calibrated near lesions and by size?
- **RQ3:** At the same human-review budget, does uncertainty-guided triage find more wrong referral decisions (R1 vs. R2 or higher) than a tuned baseline?

## Planned Contents

1. **Data preparation:** MAPLES-DR preprocessing, lesion extraction, lesion-size strata, cross-validation splits.
2. **Detector baseline:** UNet++ (focal + Dice loss) as a controlled reference, with a modern-encoder comparison.
3. **Uncertainty and calibration:** deep ensemble and Monte Carlo dropout; lesion-level, neighbourhood and size-stratified calibration (ECE, Brier score, temperature scaling, isotonic regression).
4. **Reliability analysis:** error-retention curves and comparison with annotator disagreement.
5. **Matched-budget triage benchmark:** bounded multi-step policy vs. tuned-threshold, margin, random and oracle-lesion baselines at 10%, 20% and 30% review budgets.
6. **Reviewer-informed recalibration (simulated):** feasibility study of updating lightweight parameters from escalated reviews.

## Data

Only public, de-identified datasets are used. **No datasets are included in this repository.**

| Dataset | Role |
|---|---|
| MAPLES-DR (198 images, built on MESSIDOR) | Primary development and testing |
| Three-reader subset (51 images) | Main annotator-disagreement evidence |
| IDRiD | Secondary robustness check |
| DiaRetDB1 | Secondary ambiguity evidence |

Please obtain the data from the original sources and follow their licences and access conditions.

## Tech Stack (planned)

Python, PyTorch, segmentation_models_pytorch, Albumentations, OpenCV, NumPy, SciPy, scikit-learn, Matplotlib. Experiments run on Google Colab.

## Roadmap

- [x] Thesis proposal
- [ ] Data preparation
- [ ] Baseline detector
- [ ] Uncertainty estimation and calibration
- [ ] Triage benchmark and feedback simulation
- [ ] Evaluation and analysis
- [ ] Code and protocol release

## Disclaimer

This is a retrospective research project. It is **not** a medical device, provides no clinical advice, and makes no claim of clinical benefit. Results on MAPLES-DR cannot be assumed to transfer to other populations or imaging conditions without local validation.

## Author

Minhal Maqsood, MS (Artificial Intelligence), Bahria University Karachi Campus
Supervisor: Dr. Asif Aziz

## License

See the [LICENSE](LICENSE) file.
