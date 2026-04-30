# Zentron-Project-Task
This is the final repository containing all the code files and the README for the Zentron Plum classification task

**African Plum Defect Classification using Deep Learning**
**Overview**

This project builds an end-to-end deep learning pipeline to classify African plum images into six categories:

1. bruised
2. cracked
3. rotten
4. spotted
5. unaffected
6. unripe

The solution explores two modeling approaches:

1. Single-stage classifier (EfficientNet + Focal Loss)
2. Two-stage hierarchical pipeline (Binary + Defect classifier)


**Dataset**

Dataset: African Plum Quality & Defect Assessment

Total images: 4507
Source: Kaggle
Classes are highly imbalanced


**Directory Structure**

data/
 └── african_plums_dataset/
      └── african_plums/
           ├── bruised/
           ├── cracked/
           ├── rotten/
           ├── spotted/
           ├── unaffected/
           └── unripe/


**Packages**

Installed Packages - Kaggle

Used Packages - OS, TensorFlow, Numpy, Collections, Matplotlib, seaborn, sklearn

Image Preprocessing was done using tf.keras.

Both models were built using TensorFlow.


**Training and Evaluation**

For Training, we ran 10/20 epochs due to hardware constraints, and can be done by running the model.compile() code block.

For Model performance evaluation, in both files, the last 3 code blocks are relevant. Running them directly will output all the statistics.


**Model Architectures**

Model 1: EfficientNet + Focal Loss

Backbone: EfficientNetB0 (pretrained)

Loss: Focal Loss (handles imbalance)

Output: 6-class softmax


Model 2: Two-Stage Pipeline

Stage 1:

Binary classifier

Output: defective vs non-defective

Stage 2:

Multi-class classifier (4 defect classes)


**Results Summary**

The following values are the accuracy and the balanced accuracy of both models.

Focal Loss - 60% and 50%

2-stage - 64% and 52%


**Error Analysis**

Key failure modes:

Minority classes underperform due to imbalance


Challenges

Severe class imbalance

Limited dataset size


Improvements Applied

Transfer learning (EfficientNet)

Data augmentation

Class weighting

Fine-tuning deeper layers


Performance (Realistic CPU Setting)

Training done primarily on CPU

Inference time:

~5–6 seconds per image


Performance Metrics:

Focal Loss + EfficientNet Model:


Confusion Matrix:

<img width="552" height="442" alt="Zentron IMG - 2" src="https://github.com/user-attachments/assets/739697ec-7053-498c-a581-b6a54124c0f6" />



Classification Report:

<img width="371" height="197" alt="Zentron IMG - 1" src="https://github.com/user-attachments/assets/e2a64b53-2865-4be0-add4-eb94a773a780" />



2-Stage Model:


Confusion Matrix:

<img width="565" height="475" alt="Zentron Final IMG - 2" src="https://github.com/user-attachments/assets/54f50770-ca4b-4228-8296-d1d438560efe" />


Classification Report:

<img width="368" height="163" alt="Zentron Final IMG - 1" src="https://github.com/user-attachments/assets/7d4dbffe-5872-4198-90d1-21bbbb60962d" />





