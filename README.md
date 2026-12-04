<p align="center"><img src="images/header.svg" alt="Handwritten digit recognition with neural networks (PyTorch)" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/digits-neural-network/blob/main/notebooks/digits_neural_networks.ipynb)

</p>

<h3 align="center">Handwritten digit recognition with neural networks (PyTorch)</h3>

Classifying 8×8 images of handwritten digits and comparing classic ML with a multilayer perceptron and a convolutional neural network written in PyTorch.

<table align="center"><tr>
<td align="center" width="25%"><h2>🎯<br>98.9%</h2><sub>CNN test accuracy</sub></td>
<td align="center" width="25%"><h2>🔍<br>4 / 360</h2><sub>test errors</sub></td>
<td align="center" width="25%"><h2>🧠<br>38k</h2><sub>CNN parameters</sub></td>
<td align="center" width="25%"><h2>📈<br>+3.1 pts</h2><sub>vs classic ML</sub></td>
</tr></table>

<p align="center"><img src="images/samples.png" alt="Samples" width="85%"></p>
**Dataset:** Optical Recognition of Handwritten Digits (UCI, CC BY 4.0), 1,797 images, included in scikit-learn. Stratified split: 1077 train / 360 validation / 360 test.

**Topics:** baselines (logistic regression, random forest) · MLP · CNN (convolution, pooling) · ReLU · BatchNorm · Dropout · AdamW with weight decay · learning-rate scheduling (ReduceLROnPlateau) · early stopping on validation loss · confusion matrix & error analysis.

## 📊 Results
| Model | Validation accuracy | Test accuracy | Test macro-F1 | Parameters |
|---|---|---|---|---|
| Logistic regression | 0.9722 | 0.9583 | 0.9577 |  |
| Random forest | 0.9778 | 0.9583 | 0.9579 |  |
| MLP (2×128, BatchNorm, Dropout) | 0.9917 | 0.9833 | 0.9830 | 26,634 |
| Small CNN (2 conv layers) | 1.0000 | 0.9889 | 0.9887 | 38,378 |

<p align="center"><img src="images/learning_curves.png" alt="Learning curves" width="85%"></p>
## 🔍 Error analysis
The CNN makes 4 mistakes on 360 test images: three thin 8s read as 1 and one 1 read as 2.

<p align="center"><img src="images/errors.png" alt="Errors" width="85%"></p>
## 💡 Key findings
- Neural networks cut the test error from about 4% (classic baselines) to about 1–2%. The CNN, which uses the 2-D structure of the image, is best.
- With only ~1,000 training images, regularization (BatchNorm, Dropout, weight decay) and early stopping on a separate validation set are what keep the networks from over-fitting.
- Next steps: data augmentation (small shifts and rotations) and the same pipeline on full-size MNIST.

## 🗂️ Repository structure
```
notebooks/digits_neural_networks.ipynb  full analysis (executed, with outputs)
images/                                 figures used in this README
results/metrics.json                    metrics
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/digits-neural-network.git
cd digits-neural-network
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/digits_neural_networks.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>
