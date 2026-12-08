# PyTorch Deep Learning Notebooks

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

A hands-on collection of Jupyter notebooks for learning deep learning with PyTorch. The repository progresses from basic neural networks to image classification, recurrent models, transfer learning, residual networks, reinforcement learning, and Transformer-based sentiment classification.

## Notebooks

| Topic | Example | Technologies |
| --- | --- | --- |
| **ANN** | Handwritten digit classification with MNIST — [`01-ANN/ANN_Digit_Classification.ipynb`](01-ANN/ANN_Digit_Classification.ipynb) | PyTorch, MNIST, NumPy, Matplotlib |
| **CNN** | Image classification with CIFAR-10 — [`02-CNN/cnn.ipynb`](02-CNN/cnn.ipynb) | Convolutional Neural Networks, CIFAR-10 |
| **RNN** | Sine-wave sequence prediction — [`03-RNN/rnn.ipynb`](03-RNN/rnn.ipynb) | Recurrent Neural Networks, time-series data |
| **LSTM** | Next-word prediction using sample product reviews — [`04-LSTM/lstm.ipynb`](04-LSTM/lstm.ipynb) | LSTM, text tokenization |
| **Transfer Learning** | Flower classification with pretrained MobileNetV2 on Oxford Flowers 102 — [`05-Transfer-Learning/transfer_learning.ipynb`](05-Transfer-Learning/transfer_learning.ipynb) | MobileNetV2, transfer learning |
| **ResNets** | CIFAR-10 classification with residual networks — [`06-ResNets/resnets.ipynb`](06-ResNets/resnets.ipynb) | ResNet architecture, residual connections |
| **Deep Q-Learning** | DQN agent for Gymnasium's CartPole-v1 environment — [`07-DQL/dql.ipynb`](07-DQL/dql.ipynb) | Gymnasium, experience replay, target network |
| **Transformers** | Sentiment classification using a custom text dataset — [`08-Transformers/transformers.ipynb`](08-Transformers/transformers.ipynb) | Multi-head self-attention, Transformer Encoder, BCELoss |

## What You Will Learn

- Prepare data, define models, train networks, and evaluate results with PyTorch.
- Apply ANN and CNN architectures to image classification problems.
- Explore RNN and LSTM models with sequential and text data.
- Adapt pretrained weights to a new task using transfer learning.
- Use residual connections to train deeper convolutional networks.
- Understand Deep Q-Networks, epsilon-greedy exploration, and experience replay.
- Build a Transformer-based model for binary text sentiment classification.

## Getting Started

Open a notebook in Jupyter Notebook, JupyterLab, or Google Colab and run the cells in order.

Install Python 3 and the common dependencies:

```bash
python -m pip install torch torchvision numpy matplotlib scikit-learn seaborn tqdm jupyter
```

Install Gymnasium to run the deep reinforcement learning notebook:

```bash
python -m pip install gymnasium
```

## Usage

Clone the repository and start JupyterLab:

```bash
git clone https://github.com/omerbzk/pytorch-deep-learning-notebooks.git
cd pytorch-deep-learning-notebooks
jupyter lab
```

The notebooks can also be opened directly in Google Colab. They download datasets or pretrained weights when required.

A CUDA-capable GPU is optional. The examples use a GPU when available and otherwise run on the CPU. For GPU setup, see the [official PyTorch installation guide](https://pytorch.org/get-started/locally/).

## Suggested Learning Path

ANN → CNN → RNN → LSTM → Transfer Learning → ResNets → Deep Q-Learning → Transformers

Each notebook builds toward progressively more advanced topics, moving from core neural networks to image classification, text processing, reinforcement learning, and Transformer architectures.

## Notes

- These notebooks are educational examples. Training time and results may vary depending on hardware, package versions, and random seed values.
- Some examples require internet access to download datasets or pretrained models.
- The DQN notebook trains for 250 episodes and plots CartPole-v1 episode durations.
- The Transformer notebook uses a custom dataset of approximately 390 positive and negative text examples and reports training and test accuracy after 100 epochs.
