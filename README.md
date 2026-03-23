# AI for Medicine Specialization Portfolio

Professional portfolio of completed coursework, implementations, and experiments from the DeepLearning.AI AI for Medicine Specialization on Coursera.

[![Program](https://img.shields.io/badge/Coursera-AI%20for%20Medicine-0056D2)](https://www.coursera.org/specializations/ai-for-medicine)
![Track](https://img.shields.io/badge/Track-Medical%20AI-0A7E8C)
![Focus](https://img.shields.io/badge/Focus-Diagnosis%20%7C%20Prognosis%20%7C%20Treatment-2E7D32)

## Executive Summary

This repository documents practical machine learning work across three core clinical AI domains:

- Diagnosis: medical image understanding and model evaluation.
- Prognosis: survival analysis and risk modeling for patient outcomes.
- Treatment: treatment-effect estimation and model-based personalization.

The content is organized as course-based folders that include notebooks, scripts, and supporting assignment artifacts.

## Table of Contents

- [Program Overview](#program-overview)
- [Learning Outcomes](#learning-outcomes)
- [Repository Map](#repository-map)
- [Course Roadmap](#course-roadmap)
- [How to Run Locally](#how-to-run-locally)
- [Validation and Reproducibility Notes](#validation-and-reproducibility-notes)
- [Completion Certificate](#completion-certificate)
- [Acknowledgment](#acknowledgment)

## Program Overview

- Program: AI for Medicine Specialization
- Platform: Coursera
- Provider: DeepLearning.AI
- Length: 3 courses
- Official page: https://www.coursera.org/specializations/ai-for-medicine

## Learning Outcomes

Key technical capabilities developed through this specialization:

- Clinical dataset preparation and feature engineering
- Medical image modeling workflows (classification and related tasks)
- Survival modeling and risk stratification methods
- Treatment effect estimation using statistical and ML approaches
- Model evaluation using clinically meaningful metrics
- Basic NLP-oriented handling of clinical data contexts

## Repository Map

| Folder | Scope | Typical Contents |
|---|---|---|
| `AI for Medical Diagnosis` | Course 1 work | Notebooks, scripts, assignment outputs |
| `AI for Medical Prognosis` | Course 2 work | Survival/risk modeling exercises |
| `AI For Medical Treatment` | Course 3 work | Treatment-effect estimation and evaluation |

High-level repository structure:

```mermaid
graph TD
    R[AI for Medicine Repository]
    R --> D1[AI for Medical Diagnosis]
    R --> D2[AI for Medical Prognosis]
    R --> D3[AI For Medical Treatment]
    R --> C[COMPLETION CERTIFICATE.png]
```

## Course Roadmap

```mermaid
flowchart LR
    A[Course 1<br/>Medical Diagnosis] --> B[Course 2<br/>Medical Prognosis]
    B --> C[Course 3<br/>Medical Treatment]

    A --> A1[Image-Based Modeling]
    A --> A2[Performance Evaluation]

    B --> B1[Survival Analysis]
    B --> B2[Risk Prediction]

    C --> C1[Treatment Effect Estimation]
    C --> C2[ML for Personalized Benefit]
```

## How to Run Locally

This repository is primarily notebook-driven.

1. Create and activate a Python environment (recommended: Python 3.9+).
2. Install the standard scientific stack used in assignments:
   - `numpy`
   - `pandas`
   - `matplotlib`
   - `scikit-learn`
   - `lifelines`
3. Open the desired notebook in your editor and run cells top-to-bottom.

Example install command:

```bash
pip install numpy pandas matplotlib scikit-learn lifelines
```

## Validation and Reproducibility Notes

- Several assignments rely on course-provided files such as `public_tests.py` and specific datasets.
- For exact grading behavior, run notebooks in the original Coursera lab environment.
- Local execution may require aligning package versions with the course runtime.

## Completion Certificate

Specialization completion certificate:

- Coursera certificate link: https://coursera-certificate-images.s3.amazonaws.com/W2CEVRLE9IJ9

If the image preview does not render in your viewer, open the certificate directly using the link above.

## Acknowledgment

Educational materials and assignment frameworks are from the AI for Medicine Specialization by DeepLearning.AI on Coursera. This repository is maintained as a personal learning portfolio.
