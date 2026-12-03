ViT vs. CNN: Inductive Bias on CIFAR-10

A controlled comparison of a standard convolutional neural network and a Mini Vision Transformer (Mini-ViT) on a 4-class subset of CIFAR-10, including a robustness test on patch-shuffled images.

Overview

CNNs build in assumptions about images, such as locality and fixed spatial positions. Vision Transformers make fewer such assumptions and learn relationships between image patches through self-attention. This project measures how that difference shows up in practice.

Two models of nearly equal size are trained under identical conditions and evaluated on two test sets:

Original test set: the unmodified test images.
Patch-shuffled test set: each image is cut into a 4 × 4 grid of patches that are rearranged randomly, which destroys global structure but keeps local texture and colour.
Results
Metric	CNN	Mini-ViT
Trainable parameters	27,684	29,220
Training time (10 epochs, GPU)	7.87 s	9.17 s
Accuracy, original test set	72.80%	65.40%
Accuracy, patch-shuffled test set	47.80%	58.80%
Accuracy drop	25.00%	6.60%

The CNN is more accurate on intact images, while the Mini-ViT is considerably more robust to the loss of spatial structure. Both models remain above the 25% chance level after shuffling.

Models

CNN. Three blocks of Conv2d (3 × 3, padding 1), ReLU and MaxPool (2 × 2) with 16, 32 and 64 filters, followed by a single linear classifier.

Mini-ViT. Images are split into 4 × 4 patches (64 patches), linearly embedded to 32 dimensions, and prepended with a learnable class token. Learnable position embeddings are added, and the sequence passes through two Transformer encoder layers with two attention heads. A linear head classifies from the class-token output.

Experimental Setup
Item	Value
Dataset	CIFAR-10, classes Airplane, Automobile, Bird, Cat
Data size	2,000 training images, 500 test images
Preprocessing	Normalisation to mean 0.5, std 0.5 per channel
Optimizer	Adam, learning rate 1e-3
Loss	Cross-entropy
Training	10 epochs, batch size 32
Random seed	14
Getting Started

Requirements: Python 3.8 or later, with torch, torchvision, numpy, pandas and jupyter.

Installation: run pip install torch torchvision numpy pandas jupyter.

Usage: launch Jupyter, open Lab_13_Vision_Transformer__ViT__vs_CNN.ipynb and run all cells in order. CIFAR-10 (about 170 MB) is downloaded automatically on the first run. A GPU is optional.

Repository Structure
Lab_13_Vision_Transformer__ViT__vs_CNN.ipynb: complete implementation (data loading, models, training, evaluation)
README.md: project documentation
Limitations
Results come from a single run with one seed and a 500-image test set, so small differences should be interpreted with caution.
No validation set was used and no hyperparameters were tuned.
The data subset takes the first matching images, so class balance is not enforced.
The two models were evaluated on different random shuffles of the test set.
Training time was measured once, and the CNN was trained first, so the time difference is not reliable.
The Mini-ViT is far smaller than practical ViTs and is trained from scratch, so conclusions may not generalise to larger models.

