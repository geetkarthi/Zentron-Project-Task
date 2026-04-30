# Zentron-Project-Task
This is the final repository containing all the code files and the README for the Zentron Plum classification task

**African Plum Defect Classification using Deep Learning**
**Overview**

This project builds an end-to-end deep learning pipeline to classify African plum images into six categories:

bruised
cracked
rotten
spotted
unaffected
unripe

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

Image Preprocessing was done using tf.keras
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
Model	       Accuracy	      Balanced Accuracy
Focal Loss	 ~60%	          ~0.49
Two-Stage	   ~65%	          ~0.52


**Error Analysis**

Key failure modes:

Cracked → Rotten (texture similarity)
Bruised → Spotted (color overlap)
Minority classes underperform due to imbalance


Challenges

Severe class imbalance
Fine-grained visual differences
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


Performance Metrics have been uploaded as separate images.



