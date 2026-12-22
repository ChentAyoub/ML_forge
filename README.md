# ML_forge
 
Hands-on machine learning labs: training, evaluating and comparing models on real datasets with scikit-learn.
 
| # | Lab | Task | Model | Test accuracy |
|---|-----|------|-------|---------------|
| 01 | Breast cancer detection | Binary classification | KNN (k=5) + StandardScaler | 95.6% |
| 02 | Iris species | Multi-class classification | Decision tree | 97.8% |
 
---
 
## 01 - Breast cancer detection
 
**Data:** scikit-learn Breast Cancer dataset, 569 tumors, 30 features (10 cell nucleus measurements, each as mean, error and worst value).
Classes: 357 benign (62.7%), 212 malignant (37.3%).
 
**Split:** 80/20 stratified (455 train / 114 test), `random_state=42`.
 
**Results:**
 
| Model | Test accuracy | Errors (out of 114) |
|-------|---------------|---------------------|
| Baseline (always "benign") | 62.7% | 43 |
| KNN, k=5, no scaling | 91.2% | 10 |
| KNN, k=5, StandardScaler | 95.6% | 5 |
 
Scaling alone cut the errors in half. Without it, large-valued features (mean area up to about 2500) dominate the distance, and small ones (mean smoothness up to about 0.16) are ignored.
 
---
 
## 02 - Iris species
 
**Data:** scikit-learn Iris dataset, 150 flowers, 4 features (sepal and petal length and width, in cm), 3 balanced classes (50 setosa, 50 versicolor, 50 virginica).
 
**Split:** 70/30 stratified (105 train / 45 test), `random_state=42`.
 
**Results:** decision tree (`random_state=0`), test accuracy **97.8%** (44 of 45 correct).
 
Effect of `max_depth`:
 
| max_depth | Train accuracy | Test accuracy |
|-----------|----------------|---------------|
| 1 | 66.7% | 66.7% |
| 2 | 97.1% | 88.9% |
| 3 | 98.1% | 93.3% |
| 4 | 99.0% | 97.8% |
| 5 to 10 | 100% | 97.8% |
 
The train score reaches 100% from depth 5, while the test score stays at 97.8% from depth 4: going deeper only memorizes the training data. Depth 4 is the best trade-off.
 
**New flower predictions:**
 
| Measurements (sepal L, sepal W, petal L, petal W) | Prediction |
|---------------------------------------------------|------------|
| 5.1, 3.5, 1.4, 0.2 | setosa |
| 6.7, 3.0, 5.2, 2.3 | virginica |
| 6.0, 2.9, 4.9, 1.7 | virginica |
 
---
 
