# Handwritten digit recognition with neural networks (PyTorch)

Classifying 8×8 images of handwritten digits and comparing classic ML with a multilayer perceptron and a convolutional neural network written in PyTorch.

![Samples](images/samples.png)

**Dataset:** Optical Recognition of Handwritten Digits (UCI, CC BY 4.0), 1,797 images, included in scikit-learn. Stratified split: 1077 train / 360 validation / 360 test.

**Topics:** baselines (logistic regression, random forest) · MLP · CNN (convolution, pooling) · ReLU · BatchNorm · Dropout · AdamW with weight decay · learning-rate scheduling (ReduceLROnPlateau) · early stopping on validation loss · confusion matrix & error analysis.

## Results
| Model | Validation accuracy | Test accuracy | Test macro-F1 | Parameters |
|---|---|---|---|---|
| Logistic regression | 0.9722 | 0.9583 | 0.9577 |  |
| Random forest | 0.9778 | 0.9583 | 0.9579 |  |
| MLP (2×128, BatchNorm, Dropout) | 0.9917 | 0.9833 | 0.9830 | 26,634 |
| Small CNN (2 conv layers) | 1.0000 | 0.9889 | 0.9887 | 38,378 |

![Learning curves](images/learning_curves.png)

## Error analysis
The CNN makes 4 mistakes on 360 test images: three thin 8s read as 1 and one 1 read as 2.

![Errors](images/errors.png)

## Key findings
- Neural networks cut the test error from about 4% (classic baselines) to about 1–2%. The CNN, which uses the 2-D structure of the image, is best.
- With only ~1,000 training images, regularization (BatchNorm, Dropout, weight decay) and early stopping on a separate validation set are what keep the networks from over-fitting.
- Next steps: data augmentation (small shifts and rotations) and the same pipeline on full-size MNIST.

## Repository structure
```
notebooks/digits_neural_networks.ipynb  full analysis (executed, with outputs)
images/                                 figures used in this README
results/metrics.json                    metrics
```

## Run it

```bash
git clone https://github.com/Aarion90/digits-neural-network.git
cd digits-neural-network
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/digits_neural_networks.ipynb
```

---
*Built while attending the AI Engineering Bootcamp at Big Blue Data Academy — an independent practice project on a public dataset.*
*Author: Angelos Stavrakoglou · [LinkedIn](https://www.linkedin.com/in/angelos-stavrakoglou-768286411) · [GitHub](https://github.com/Aarion90) · License: MIT*
