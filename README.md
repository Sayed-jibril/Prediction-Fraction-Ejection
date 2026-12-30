<div align="center">

# Cardiac Ejection Fraction Prediction
### Full-Stack Clinical Machine Learning Application

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Healthcare AI](https://img.shields.io/badge/Clinical_AI-Ejection_Fraction-10B981?style=for-the-badge)

</div>

---

### Overview

**Cardiac Ejection Fraction Prediction** applies supervised machine learning to clinical cardiac data to estimate ejection fraction and assist cardiovascular risk screening. The repository separates reproducible **ML modeling**, a **backend inference API**, and a **frontend web interface** for end-to-end clinical demonstration.

---

### System Architecture

<div align="center">
  <img src="./assets/architecture.svg?v=2" alt="Ejection Fraction Prediction Architecture" width="100%" />
</div>

---

### Repository Structure

```text
Prediction-Fraction-Ejection/
├── modeling/   # Exploratory analysis, preprocessing, training & evaluation notebooks
├── backend/    # Model serving API and prediction endpoints
└── frontend/   # User-facing web interface for clinical parameter input & results
```

---

### Key Highlights

- **Clinical Feature Preprocessing:** Handles missing clinical measurements, feature scaling, and outlier diagnostics.
- **Model Evaluation:** Benchmarks predictive models with transparent error metrics and feature-importance checks.
- **Full-Stack Serving:** Connects trained predictive artifacts in `modeling/` to live API inference (`backend/`) and a clean web UI (`frontend/`).
