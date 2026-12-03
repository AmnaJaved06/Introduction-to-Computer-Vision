Theek hai, limitations chhoti kar di hain aur ek naya "Code Overview" section add kiya hai jo notebook ka code explain karta hai.

---

# ViT vs. CNN on CIFAR-10

Deep Learning & Computer Vision, Lab 13 | Name: Amna Javed | Reg. No: FA23-BAI-014

This project compares a standard 3-layer CNN with a Mini Vision Transformer (Mini-ViT) on a 4-class subset of CIFAR-10. Both models are tested on the normal test images and on a patch-shuffled version of the same images, to see which one depends more on spatial layout.

The full code and all outputs are in `Lab_13_Vision_Transformer__ViT__vs_CNN.ipynb`. Every number in this README is copied from that notebook's outputs.

## 1. Personal Settings

The random seed comes from the registration number FA23-BAI-014. The last two non-zero digits are d1 = 1 and d2 = 4, and the seed is (d1 × 10) + d2 = 14. Python, NumPy and PyTorch are all seeded with this value.

| Item | Value |
|---|---|
| Dataset | CIFAR-10 (downloaded with torchvision) |
| Classes | Airplane, Automobile, Bird, Cat |
| Training images | 2,000 |
| Test images | 500 |
| Normalisation | mean 0.5, std 0.5 per channel |
| Optimizer | Adam, learning rate 1e-3 |
| Loss | Cross-entropy |
| Training | 10 epochs, batch size 32 |

## 2. How to Run

Install the required libraries with `pip install torch torchvision numpy pandas jupyter`, then open the notebook with `jupyter notebook Lab_13_Vision_Transformer__ViT__vs_CNN.ipynb` and run all cells from top to bottom. The first run downloads CIFAR-10 (about 170 MB) automatically. A GPU is optional, and the results below were produced on a CUDA GPU.

## 3. Code Overview

The notebook is written in PyTorch and runs from top to bottom in the order below.

| Part | What it does |
|---|---|
| Setup | Imports the libraries, computes the seed from d1 and d2, sets the random seeds and selects the GPU if one is available. |
| Dataset | Downloads CIFAR-10, applies `ToTensor` and normalisation, and keeps only the first 2,000 training and 500 test images of the four target classes. Data is loaded with `DataLoader` (batch size 32). |
| `StandardCNN` | Model A. Three Conv, ReLU and MaxPool blocks followed by one linear layer. |
| `MiniViT` | Model B. Builds patches, embeds them, adds the class token and position embeddings, and runs them through the Transformer encoder. |
| `train_model` | Trains a model with Adam and cross-entropy loss and returns the total training time. |
| `evaluate_accuracy` | Computes test accuracy. It can take a transform function, which is how the shuffled test set is evaluated. |
| `patch_shuffle_batch` | Cuts each image into a 4 × 4 grid of patches, shuffles them randomly and puts the image back together. |
| Experiment cell | Trains both models, evaluates them on the original and shuffled test sets, and prints the final results table with pandas. |

**How the Mini-ViT works in code.** The `forward` function first uses `unfold` twice to cut each 32 × 32 image into 4 × 4 patches, then reshapes them into a sequence of 64 vectors of 48 values. A linear layer (`patch_embed`) projects each vector to 32 dimensions. The learnable class token is placed in front of the sequence, and the learnable position embedding is added. PyTorch's `nn.TransformerEncoder` (2 layers, 2 heads, feed-forward size 128) processes the sequence, and the output of the class token goes to the final linear layer.

**How the shuffle test works in code.** `patch_shuffle_batch` loops over every image in the batch, collects its 16 patches in a list, shuffles the list with Python's `random.shuffle`, and writes the patches back into a new image tensor. This runs only at evaluation time, so the models are never trained on shuffled images.

## 4. Method

**Model A: Standard CNN.** Three blocks of Conv2d (3 × 3, padding 1), ReLU and MaxPool (2 × 2) with 16, 32 and 64 filters shrink the feature map from 32 × 32 to 4 × 4. The resulting 1,024 values go into one linear layer with 4 outputs.

**Model B: Mini-ViT.** Each image becomes 64 patches of 48 values, projected to 32 dimensions, with a class token and position embeddings added. Two Transformer encoder layers with two attention heads follow, and a linear head classifies from the class-token output.

The parameter counts were checked by hand and match the notebook output:

| Model | Breakdown | Total |
|---|---|---|
| CNN | conv1 448 + conv2 4,640 + conv3 18,496 + linear 4,100 | 27,684 |
| Mini-ViT | patch embedding 1,568 + class token 32 + position embedding 2,080 + encoder 25,408 + head 132 | 29,220 |

**Patch-shuffled evaluation.** Each test image is cut into a 4 × 4 grid of 8 × 8 pixel patches that are placed back in random order. Colour and local texture are kept, but the global layout is destroyed.

## 5. Results

The two models have almost the same size, so the comparison is about architecture rather than capacity.

| Metric | Model A (CNN) | Model B (Mini-ViT) |
|---|---|---|
| Trainable parameters | 27,684 | 29,220 |
| Training time (10 epochs) | 7.87 s | 9.17 s |
| Accuracy, original test set | 72.80% | 65.40% |
| Accuracy, patch-shuffled test set | 47.80% | 58.80% |
| Accuracy drop | 25.00% | 6.60% |

The CNN is ahead on the original images by 7.40 points. After shuffling, the Mini-ViT is ahead by 11.00 points.

## 6. Discussion

On clean images the CNN is clearly better, with 72.80% against 65.40%. Under patch shuffling the picture reverses: the CNN loses 25.00 points while the Mini-ViT loses only 6.60. Both models stay above the 25% chance level for four classes, so colour and local texture still carry useful information.

A likely reason, which is a hypothesis and was not tested in the notebook, is the difference in inductive bias. A CNN prefers local neighbourhoods and fixed positions, which helps it learn from only 2,000 images but breaks when patches are moved. The Mini-ViT has less built-in spatial bias, so it learns less from small data, but self-attention can compare any two patches, so it is less affected by the shuffle.

## 7. Limitations

The results come from one run with one seed and 500 test images, so small differences should be read carefully. No validation set or hyperparameter tuning was used, and the two models were tested on different random shuffles. Training time was measured only once, so the 1.3 second gap is not reliable.

## 8. AI Usage

AI tools were used for help with the code and explanations. The code was read, run and checked in the notebook.

| Prompt (one line) | What I changed | How I checked the result |
|---|---|---|
| (write your prompt here) | Put my registration number FA23-BAI-014, read every line, wrote my own text answers | Printed parameter counts (27,684 and 29,220) and matched them with the hand calculation |

Course: Deep Learning & Computer Vision | Dataset: CIFAR-10

