# Enhancing Cytological Staining-free Image Classification with Robust Vision Transformers

![Architecture Overview](images/cello_class.png)

**Hugo S. Oliveira, Pedro C. Carvalho, Raquel L. Monteiro, Daniela Ferreira-Santos, Tania Pereira, Raphaël F. Canadas, Hélder P. Oliveira**  
*IEEE EMBC 2026 (to appear)*  

---

## 📖 Overview

This repository accompanies the paper **“Enhancing Cytological Staining-free Image Classification with Robust Vision Transformers”**, accepted at **IEEE EMBC 2026**.

The work explores how **Vision Transformers (ViTs)** can be adapted to address the unique challenges of **urine cytology**, including:

- High morphological variability  
- Severe class imbalance  
- Limited annotated datasets  

To overcome these limitations, we propose a **DINO–DeiT-III-based framework** enhanced with tailored regularisation strategies, enabling robust and data-efficient classification of staining-free cytological images.

---

## ✨ Key Contributions

- **Self-Supervised ViT Framework for Cytology**  
  Integration of **DINO pretraining** with a **DeiT-III backbone** for improved representation learning in low-data regimes.

- **Stability-Oriented Transformer Modifications**  
  Incorporation of **SERF activation** to improve gradient flow and stabilise deep transformer training.

- **Imbalance-Aware Optimisation**  
  Use of **Asymmetric Loss (ASL)** to handle extreme class imbalance in cytological datasets.

- **Comprehensive Benchmarking**  
  Evaluation across **CELLo (in-house), ISIC 2019, and BTC datasets**, comparing against CNN and hybrid baselines.

---

## 🧠 Method Overview

The proposed framework combines **self-supervised learning** with transformer-based architectures:

- **Backbone:** DeiT-III (Vision Transformer)  
- **Pretraining:** DINO (teacher–student self-distillation)  
- **Enhancements:**
  - SERF activation in MLP blocks  
  - ASL for imbalance handling  
  - Patch-level augmentations  

This design enables the model to learn **robust and transferable representations** without relying heavily on labelled data.

---

## 📊 Results & Insights

- Achieves **consistent improvements across all datasets** over:
  - ResNet-50  
  - ConvNeXtV2  
  - Standard ViT  

- Delivers up to **+5.5 p.p. AUC gain** over the DeiT-III baseline  

- Demonstrates:
  - Better **training stability**  
  - Faster **convergence**  
  - Improved **focus on clinically relevant regions**  

These results highlight the effectiveness of combining **self-supervision, architectural refinement, and imbalance-aware learning** in medical imaging.

---

## 🔬 Datasets

- **CELLo (in-house)** – staining-free urine cytology dataset  
- **ISIC 2019** – skin lesion classification  
- **BTC** – bladder tissue classification  

---

## 🔑 Keywords

- Vision Transformers  
- Self-Supervised Learning  
- Medical Image Classification  
- Urinary Cytology  
- Class Imbalance  

---

## 🛠 Usage & Dependencies

Install dependencies:

```bash
pip install -r requirements.txt