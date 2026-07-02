# Multilingual OCR Text Extraction Engine

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python Version](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://python.org)
[![Category](https://img.shields.io/badge/Category-Computer%20Vision-brightgreen.svg)]()

This repository contains the complete implementation and artifacts for the **Multilingual OCR Text Extraction Engine** project. 

## 📖 Overview
A desktop OCR solution that allows users to extract, edit, and export text from local images. Features custom OpenCV image pre-processing layers (denoising, binarization) to boost Tesseract OCR extraction accuracy across both Arabic and English inputs.

---

## 🔍 Problem Statement & Objectives
* **Problem Statement:** Unprocessed scanned documents suffer from low OCR extraction accuracy due to noise, shadows, and low contrast, especially for multilingual scripts like Arabic.
* **Objective:** Build a desktop computer vision application that applies advanced image thresholding and noise filtering prior to Tesseract text extraction to maximize accuracy.

---

## 🛠 Tech Stack & Methodology
* **Dataset Used:** Standard document scans and image text samples (PNG/JPEG format).
* **Primary Technologies:** Python, PyQt5, OpenCV, Tesseract OCR, PIL.
* **Key Methods:** Gaussian blurring, Otsu's thresholding, morphological transformations, layout analysis, character-segmentation.

---

## 📈 Results Summary
Created a desktop application with side-by-side original vs pre-processed images, achieving a 15% reduction in OCR character error rate (CER) compared to raw extraction.

---

## 📂 Repository Structure
```text
multilingual-ocr-text-extractor/
├── data/                  # Raw and preprocessed dataset folders (gitignored)
├── docs/                  # Project documentations and specifications
├── images/                # Visualization charts, dashboards, and schematics
├── models/                # Trained serialization model files (.pkl, .h5, etc.)
├── notebooks/             # Step-by-step Jupyter development notebooks
│   └── multilingual-ocr-text-extractor_development.ipynb
├── src/                   # Production-ready Python source code scripts
│   └── src/ocr_engine.py
├── .gitignore             # Standard Python ignore file
├── LICENSE                # MIT Open-source license
├── README.md              # Detailed repository handbook
└── requirements.txt       # Environment dependencies list
```

---

## 🚀 Installation & Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mennaelzayat/multilingual-ocr-text-extractor.git
   cd multilingual-ocr-text-extractor
   ```

2. **Set up virtual environment & install requirements:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the model training or dashboard:**
   ```bash
   python src/ocr_engine.py
   ```

---

## 🎓 Author & Contact
* **Name:** Menna Elzayat
* **Graduation:** June 2026 (IT Graduate, Tanta University)
* **LinkedIn:** [menna-elzayat](https://linkedin.com/in/menna-elzayat-686916272)
* **GitHub:** [mennaelzayat](https://github.com/mennaelzayat)
