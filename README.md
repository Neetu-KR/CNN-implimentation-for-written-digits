# CNN vs. ANN on MNIST (NumPy & TensorFlow/Keras)

Lab experiment comparing custom NumPy convolution and pooling operations against TensorFlow/Keras Convolutional Neural Network (CNN) and Artificial Neural Network (ANN) models on the MNIST dataset.

## Dataset
- **MNIST** (`keras.datasets.mnist.load_data()`), normalized to `[0, 1]` and reshaped for CNN `(28, 28, 1)` and ANN `(784,)` inputs.

## NumPy Forward-Pass Summary
- **Input:** `5x5` float array; **Kernel:** `3x3` array
- **Convolution (`stride=1, padding=0`, valid):** `3x3` output `[[5., 7., 8.], [9., 8., 6.], [8., 6., 8.]]`
- **Convolution (`stride=2, padding=0`, valid):** `2x2` output `[[5., 8.], [8., 8.]]`
- **Convolution (`stride=1, padding=1`):** `5x5` output `[[2., 7., 3., 4., 4.], [6., 5., 7., 8., 3.], [3., 9., 8., 6., 3.], [3., 8., 6., 8., 5.], [3., 3., 4., 5., 2.]]`
- **Max Pooling (`2x2, stride=2`):** `[[6., 4.], [7., 9.]]`
- **Average Pooling (`2x2, stride=2`):** `[[3.75, 2.25], [4., 6.]]`
- **Dimension Check:** For `Input=5`, `kernel=3`, `stride=1`, `padding=0`, `floor((N + 2P - K)/S) + 1 = 3`.

## Performance Evaluation (CNN Baseline)

| Metric | Obtained value |
| :--- | :--- |
| Training accuracy | 0.9675 |
| Validation accuracy | 0.9855 |
| Testing accuracy / loss | 0.9796 / 0.0625 |
| Training loss | 0.1092 |
| Precision / Recall / F1-score | — / — / — |
| Training time | 84.18 s |

## Comparative Analysis

| Configuration | Accuracy | Loss | Parameters | Observation |
| :--- | :--- | :--- | :--- | :--- |
| CNN baseline | 0.9796 | 0.0625 | 402,442 | Highest accuracy and lowest loss; takes longer to train (84.18 s) |
| ANN | 0.9655 | 0.1075 | 109,386 | Trains much faster (11.49 s) with fewer parameters; slightly lower accuracy |
| CNN alternate settings | — | — | — | Not executed due to runtime limit |

## How to Run (Google Colab)
1. Open the `.ipynb` notebook in Google Colab.
2. Run the cells in order (`Shift + Enter`)—MNIST downloads automatically via Keras.
```[cite: 4]






