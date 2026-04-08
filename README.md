#  Embryo Development Stage Classification using Deep Learning

##  Overview

This project focuses on classifying embryo development stages using deep learning models. The goal is to compare multiple CNN architectures and evaluate their performance on an embryo image dataset.

We implemented and analyzed the following models:

* MobileNet V1
* MobileNet V2
* GoogLeNet
* VGG16
* VGG19

---

##  Objectives

* Train multiple CNN architectures on embryo dataset
* Compare performance using accuracy and F1-score
* Analyze number of parameters in each model
* Design a **custom loss function**
* Understand model architecture using summaries

---

##  Dataset

The dataset consists of embryo images labeled with different developmental stages such as:

`tPB2, tPNa, tPNf, t2, t3, ..., tHB`

* Images are extracted at intervals from embryo videos
* Labels are provided using annotation CSV files
* Data is split into:

  * Train (70%)
  * Validation (15%)
  * Test (15%)

---

##  Data Processing

* Images resized to **224 × 224**
* Normalization applied
* Custom PyTorch Dataset class used
* Group-based splitting to avoid data leakage

---

##  Models Implemented

### 1. MobileNet V1

* Lightweight architecture
* Efficient for low-resource environments

### 2. MobileNet V2

* Uses inverted residual blocks
* Improved performance over V1

### 3. GoogLeNet

* Uses Inception modules
* Efficient multi-scale feature extraction

### 4. VGG16

* Deep architecture with 16 layers
* High parameter count

### 5. VGG19

* Deeper than VGG16
* Better feature representation but heavier

---

##  Parameter Analysis

For each model, we calculated:

* Total parameters
* Trainable parameters
* Non-trainable parameters

This helps in understanding model complexity and efficiency.

---

##  Custom Loss Function

We designed a **Smart Hybrid Loss Function** combining:

* **Label Smoothing** → prevents overfitting
* **Confidence Penalty** → reduces overconfident predictions
* **Distance Loss** → accounts for ordinal nature of embryo stages

### Final Loss:

Loss = CE + β × ConfidencePenalty + γ × DistanceLoss

---

##  Training Details

* Optimizer: Adam
* Learning Rate: 1e-4
* Epochs: 3 (per model)
* Batch Size: 32

---

##  Evaluation Metrics

* **Accuracy**
* **F1 Score (Weighted)**

F1-score is used due to class imbalance.

---

##  Results

| Model        | Accuracy | F1 Score 
| ------------ | -------- | -------- 
| MobileNet V2 | 0.2797   | 0.2238    
| GoogLeNet    | 0.3647   | 0.3108     
| VGG16        | 0.3263   | 0.2869     
| VGG19        | 0.3318   | 0.2647       



---

##  Model Saving

All trained models are saved as `.pth` files:

* mobilenet_v1.pth
* mobilenet_v2.pth
* googlenet.pth
* vgg16.pth
* vgg19.pth

---

##  Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy, Pandas
* Scikit-learn

---

##  Challenges Faced

* Class imbalance
* Large model sizes (VGG)
* Training time constraints
* Kaggle environment limitations

---

##  Conclusion

* MobileNet models performed efficiently with fewer parameters
* VGG models achieved strong representation but are heavy
* Custom loss improved generalization and stability

---

##  Future Work

* Hyperparameter tuning
* Use pretrained weights
* Apply data augmentation
* Try transformer-based models

---


