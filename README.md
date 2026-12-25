# Nepali Handwritten Text Recognition (HTR) Dataset

## Overview

This project focuses on building a clean and reliable Nepali Handwritten Text Recognition (HTR) dataset by combining and evaluating multiple Nepali handwriting datasets.

The goal is to identify incorrect transcriptions, unreadable handwriting samples, and inconsistencies between images and their labels before preparing the final dataset for model training.

## Dataset Sources

1. **Kaggle:** [Handwritten Labeled Dataset for Text Recognition](https://www.kaggle.com/datasets/sweekardahal/handwritten-labeled-dataset-for-text-recognition)
2. **Hugging Face:** [Nepali OCR Dataset](https://huggingface.co/datasets/thegauravgiri/nepali-ocr-dataset)
3. **Ekamind Labs:** [Nepali OCR Dataset](https://ekamind.com.np/research/nepali-ocr-dataset) — public release pending privacy review.

## Technologies

- Python
- Pandas
- Hugging Face Datasets
- Pillow
- Glyph OCR
- ONNX Runtime
- JavaScript
- Git and GitHub

## Project Workflow

1. Dataset collection and organization.
2. Dataset structure inspection.
3. Manual image and transcription verification.
4. OCR-based transcription evaluation.
5. Character Error Rate (CER) calculation.
6. Incorrect label identification and correction.
7. Unreadable image identification.
8. Dataset consolidation and metadata preparation.
9. Training, validation, and testing dataset preparation.

## Repository Structure

```text
nepali-htr-dataset/
├── notebooks/
├── scripts/
├── reports/
├── data/
├── models/
├── third_party/
├── README.md
└── .gitignore
```

Large datasets, model weights, and third-party source files are kept outside this public repository.

## Note

Original dataset labels are preserved during the cleaning process. OCR predictions are treated as suggestions and are not considered ground truth without manual verification.

## License

Dataset licenses and model licenses remain those of their respective owners. This repository does not redistribute the original datasets or model weights.
