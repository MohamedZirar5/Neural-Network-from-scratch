# Sign Language Classifier : student project

This is a small student project implementing a simple neural network from scratch for the Sign MNIST dataset. It was built as a learning exercise to explore forward/backward passes, basic training loops, and preprocessing ideas for hand images.

Background

- I worked on this project some time ago and removed parts I didn't like to keep the repo tidy. The notebook is the canonical artifact and contains the experiments and notes.
- The `sign_mnist.ipynb` notebook is written in French (my native language). The code cells are language-agnostic and runnable regardless of the explanatory text.

Quick start

- Install: `numpy`, `pandas`, `matplotlib`, `pillow`.
- Open the notebook `sign_mnist.ipynb` and run the cells top to bottom.

Get the data

- The original Sign MNIST dataset can be downloaded from Kaggle: https://www.kaggle.com/datasets/datamunge/sign-language-mnist
- Manual download: visit the page and download the dataset files (usually `sign_mnist_train.csv` and `sign_mnist_test.csv`). Place the CSV files in the `data/` folder at the repository root.
- Using the Kaggle CLI (recommended for reproducibility):

```bash
pip install kaggle
# Place your `kaggle.json` (API token) in ~/.kaggle/ with mode 600
kaggle datasets download -d datamunge/sign-language-mnist -p data --unzip
```

- The CSV format is: first column `label`, followed by 784 pixel values (28×28 flattened). The notebook expects the files in `data/`.

Notes on usage

- The model is intentionally simple and may not generalize well to arbitrary photos. For better results, fine-tune with your own images and apply augmentations (rotations, shifts, brightness/contrast).
- The notebook includes preprocessing heuristics (conditional inversion, cropping, resize to 28×28) that worked on sample images but may need tuning for diverse photos.

Author: Mohamed Zirar