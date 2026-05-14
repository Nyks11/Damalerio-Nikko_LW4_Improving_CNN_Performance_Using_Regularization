# Damalerio-Nikko_LW4_Improving_CNN_Performance_Using_Regularization

Google Colab Link - [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13DRMnEZLwNTpMM5MLHwjeZO-x8foRBjG?usp=sharing)

## Activity 2 Part 7 Analysis (Grad-CAM Interpretation)

Based on the generated Grad-CAM heatmap and overlay, here is a simple observation check:

1. Highlighted region is the correct object:
The model seems to follow the plant area, but the focus is broad instead of very precise.

2. Highlighted region is the background:
Some highlighted parts still appear outside the main object, so there is still background influence.

3. Scattered heatmap:
The heatmap looks spread and not concentrated in one strong region, which matches weak feature learning behavior.

## Activity 3 Part 1 Analysis (Baseline Quick Review)

### Baseline Output

=== BASELINE QUICK REVIEW ===
Samples: 1055
Classes: 20

Top misclassified classes:
Florida Torreya -> 27 errors
Tamarind Tree -> 25 errors
Norfolk Island Pine -> 25 errors
Cork Oak -> 22 errors
Giant Sequoia -> 21 errors

Class support (min/max): 39 65

Baseline macro metrics:
Precision: 0.7827
Recall: 0.7516
F1-score: 0.7513
AUC: 0.9455

### Simple Interpretation

1. The model is generally doing well, but there are still hard classes with repeated mistakes.
2. Florida Torreya, Tamarind Tree, and Norfolk Island Pine are the top classes with most misclassifications.
3. Class support ranges from 39 to 65, so there is mild imbalance across classes.
4. Macro Precision, Recall, and F1 are in the mid 0.75 to 0.78 range, which means performance is decent but still has room to improve.
5. AUC is high at 0.9455, so the model can separate classes fairly well overall.

### Part 1 Figures

Add your baseline screenshots in the `images/` folder using these names to display them automatically:

![Activity 3 Part 1 Confusion Matrix](images/activity3_part1_confusion_matrix.png)

![Activity 3 Part 1 ROC Curve](images/activity3_part1_roc_curve.png)

## Activity 3 Part 3 Analysis (Improved Model Re-evaluation)

### Improved Output

Overall AUC Score (Improved): 0.8632

### Confusion Matrix and ROC Observations

1. The improved model correctly predicts many samples in several classes, shown by strong diagonal values.
2. Some classes still confuse with similar classes, so cross-class errors are still present.
3. ROC curves are mostly above the random baseline, which means the model learned useful class boundaries.
4. Per-class AUC is strong for several classes, but some classes are still harder and lower than others.

### Part 3 Figures

Add your screenshots in the `images/` folder using these names to display them automatically:

![Activity 3 Part 3 Confusion Matrix](images/activity3_part3_confusion_matrix.png)

![Activity 3 Part 3 ROC Curve](images/activity3_part3_roc_curve.png)

## Activity 3 Part 4 Analysis (Before vs After)

### Comparison Table

| Metric | Baseline Model | Improved Model |
|---|---:|---:|
| Training Accuracy | 1.0000 | 0.4159 |
| Validation Accuracy | 0.8531 | 0.4370 |
| Precision | 0.8557 | 0.5797 |
| Recall | 0.8568 | 0.4327 |
| F1-score | 0.8530 | 0.4385 |
| AUC Score | 0.9865 | 0.8707 |

### Simple Interpretation

1. In this run, the baseline model achieved higher overall metrics (85.31% validation accuracy) but suffered from severe overfitting (1.0000 training accuracy).
2. The improved model applied strong regularization (dropout + data augmentation), which successfully closed the gap between training and validation accuracy (41.59% vs 43.70%), effectively eliminating overfitting.
3. However, the overall performance dropped significantly to 43.70%. This indicates that the regularization was too aggressive, causing the model to underfit, or the model architecture is not deep enough to learn from the heavily augmented data.
4. The result is still highly valid for analysis because it practically demonstrates the trade-off between variance (overfitting) and bias (underfitting).

## Activity 3 Part 5 Analysis (Visualization of Improvement)

### Improvement Curves

The figure below shows training vs validation accuracy and training vs validation loss across epochs.

![Activity 3 Part 5 Improvement Curves](images/activity3_part5_improvement_curves.png)

### Simple Interpretation

1. The curves show how the model learned over time and where validation behavior started to diverge.
2. This visualization helps check if training is stable or if overfitting starts after certain epochs.
3. The graph supports the quantitative comparison from Part 4 by showing trend behavior, not only final values.

## Guide Questions (Student Explanation and Reflection)

### A. Model Evaluation Analysis

1. Florida Torreya, Tamarind Tree, Norfolk Island Pine, Cork Oak, and Giant Sequoia exhibited the weakest performance, as indicated by the highest misclassification counts in the confusion matrix.
2. Precision, recall, and F1-score demonstrated clear variation by class. Bottlebrush Tree, Sierra Magnolia, and Sumatran Rafflesia achieved strong results, whereas Dwarf Cypress, Japanese Yew, Florida Torreya, and Tamarind Tree performed comparatively weaker. These findings indicate class-dependent performance.
3. Low recall indicates that the model fails to identify many true samples of a given class, resulting in a high number of false negatives. Consequently, instances of the class are frequently misclassified as other classes.
4. The area under the curve (AUC) quantifies the model's ability to distinguish between classes across various thresholds, whereas accuracy reflects the frequency with which the top predicted class matches the true label. A model may achieve a high AUC but exhibit lower accuracy if it ranks predictions well but confuses final class assignments.

### B. Model Improvement

5. In this experiment, data augmentation did not yield an improvement in validation accuracy; the final validation result remained below the baseline.
6. Batch normalization stabilizes training, accelerates convergence, and enhances optimization consistency by normalizing layer activations.
7. Dropout reduces overfitting by randomly deactivating neurons during training, which encourages the model to learn more generalizable features.
8. Early stopping mitigated overfitting by terminating training when validation loss ceased to improve, thereby avoiding unnecessary epochs and preserving optimal model weights.

### C. Performance Comparison

9. The results were mixed; although training control improved, final metrics such as validation accuracy, precision, recall, F1-score, and AUC were lower than the baseline in this experiment.
10. No individual enhancement resulted in a clear overall improvement in this experiment. Early stopping contributed most to training control by preventing further degradation when validation performance plateaued.
11. The train-validation gap decreased significantly. The baseline gap was approximately 14.69% (1.0000 versus 0.8531), while the improved model exhibited a minimal gap of about -2.11% (0.4159 versus 0.4370), indicating that the strong regularization effectively eliminated overfitting but caused severe underfitting.

### D. Explainability (Grad-CAM Integration)

12. Grad-CAM facilitated interpretation by highlighting the regions of input images that the model focused on during prediction, thereby converting model decisions into visual evidence.
13. The improved model did not consistently attend to the most relevant regions. Heatmaps were frequently diffuse and extended beyond the primary object, indicating weak localization in several instances.
14. Explainability is essential in real-world artificial intelligence applications because it enhances trust, transparency, and error diagnosis, and ensures that predictions are based on meaningful features rather than spurious patterns.
