# 🧬 **HNM-Based Biomedical Relation Extraction**

This repository implements **biomedical relation extraction models** with a strong focus on **Hard Negative Mining (HNM)** to improve discrimination between closely related biomedical entities. The project includes **baseline models**, **HNM-enhanced models**, full training pipelines, evaluation notebooks, and pretrained model checkpoints.

---

## 📁 **Data**

* All datasets follow the **BioC JSON** biomedical text format.
* `filtered_data.csv` contains preprocessed samples extracted from BioC files, optimized for training and evaluation.

---

## 🧠 **Models**

### ✔ **Baseline Model**

A standard supervised biomedical relation extraction model trained without specialized sampling.

### ✔ **HNM Model**

An enhanced model using **Hard Negative Mining** and **contrastive learning** to select difficult negative samples, improving relation clustering and classification.

---

## 🏋️ **Training & Evaluation**

1. **Baseline Model Training**

   * Run `Baseline Model Training.ipynb` to train the standard model.

2. **HNM Model Training**

   * Run `HNM Model Training.ipynb` to train the model with Hard Negative Mining.

3. **Sample Prediction & Evaluation**

   * Use `Sample Prediction and Evaluation.ipynb` for predictions and performance analysis.

4. **Test Dataset Evaluation**

   * Use `Test Dataset - Model Evaluation.ipynb` to benchmark final performance on held-out test data.

---

## 🔬 **Approach**

### **Baseline**

A standard neural relation extraction model trained on supervised biomedical data.

### **HNM Model**

The baseline model enhanced with **Hard Negative Mining** using contrastive learning to:

* Identify challenging negative samples
* Improve inter-class separation
* Strengthen relation cluster boundaries

---

## 🧩 **Pipeline Overview**

1. **Data Preprocessing**

   * Parse BioC JSON files
   * Filter and structure entity–relation pairs
   * Create train/val/test splits

2. **Model Training**

   * Train baseline model (`Baseline Model Training.ipynb`)
   * Train HNM model (`HNM Model Training.ipynb`)

3. **Evaluation**

   * Qualitative + quantitative evaluation (`Sample Prediction and Evaluation.ipynb`)
   * Final benchmarking (`Test Dataset - Model Evaluation.ipynb`)

4. **Model Weights**

   * Pretrained `.pth` checkpoints for both models included.

---

## 📊 **Results**

| Model                 | Macro-F1 | Precision | Recall | Clustering ARI |
| --------------------- | -------- | --------- | ------ | -------------- |
| **Baseline**          | 27%      | 25%       | 29%    | Low            |
| **HNM + Contrastive** | 84%      | 82%       | 85%    | High           |

### ✔ Key Insights

* HNM dramatically improves classification performance across all metrics.
* Major gains are observed in detecting **fine-grained biomedical relations**.
* Contrastive learning + HNM leads to clearer relation clusters and far fewer misclassifications.

