# PneumoScan — Multi-Class Chest X-ray Triage (Web + Mobile)

> **Normal · Pneumonia · Lung Cancer · Tuberculosis**  
> Fine-tuned **DenseNet-121** with an **interpretability-first** renderer (**Panic-film**, no heatmap overlays).  
> One **Flask API** serves both **Streamlit** (web) and **Flutter** (mobile), ensuring identical outputs.

**Live demo:** https://pneumoscan-thelungdiseasedetectionapp.streamlit.app/  
**Repo:** https://github.com/MTalhaSaleem22/pneumoscan  
**Model artifact (.keras):** <Add GitHub Release URL here>

---

## Overview
PneumoScan predicts **Normal / Pneumonia / Lung Cancer / Tuberculosis** from a single chest X-ray.  
The model runs on a 224×224 RGB tensor (DenseNet-121), while visualization keeps the **original-resolution** grayscale to produce a clean **Panic-film** (percentile normalization → CLAHE → mild gamma; desaturated inferno). **Grad-CAM** is used only to localize attention; **no colored overlays** are painted on the film.

## Key Features
- 🧠 **Model**: DenseNet-121 (ImageNet init), 4-way softmax; two-phase fine-tuning  
- 🎞️ **Explainability**: **Panic-film** (not a heatmap), Grad-CAM for localization only  
- 🔌 **Single API**: Flask `/predict` + `/health` → Streamlit & Flutter get **identical** films  
- 🔒 **Privacy**: In-memory only; **no image storage**; sanity checks for non-CXRs  
- 📈 **Test metrics**: Accuracy **0.802**; F1 — **LC 0.917**, **Normal 0.648**, **Pneumonia 0.867**, **TB 0.740**

