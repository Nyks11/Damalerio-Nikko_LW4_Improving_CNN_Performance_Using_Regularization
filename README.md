# Damalerio-Nikko_LW4_Improving_CNN_Performance_Using_Regularization

[Google Colab Link](https://colab.research.google.com/drive/1l92FVc7iV-gZBS_MiV9P0gbrVUUaPvj-?usp=sharing)

## Activity 2 Part 7 Analysis (Grad-CAM Interpretation)

Based on the generated Grad-CAM heatmap and overlay, here is a simple observation check:

1. Highlighted region is the correct object:
The model seems to follow the plant area, but the focus is broad instead of very precise.

2. Highlighted region is the background:
Some highlighted parts still appear outside the main object, so there is still background influence.

3. Scattered heatmap:
The heatmap looks spread and not concentrated in one strong region, which matches weak feature learning behavior.
