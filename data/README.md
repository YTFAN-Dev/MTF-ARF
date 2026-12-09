# Datasets Preparation

This document provides the official download links for the public benchmark datasets used in our paper. 

**Please note:** We do not host the raw datasets in this repository due to their large file sizes. Please download them from their official sources and organize them as described below.

### 1. CIFAR-10 & CIFAR-100
*   **Description:** Standard benchmark datasets for image classification with 10 and 100 classes.
*   **Download Link:** [https://www.cs.toronto.edu/~kriz/cifar.html](https://www.cs.toronto.edu/~kriz/cifar.html)
*   **Usage:** Download the **"CIFAR-10 python version"** and **"CIFAR-100 python version"**. Extract the downloaded `.tar.gz` files. Place the extracted folders here (`./data/cifar-10-batches-py/` and `./data/cifar-100-python/`). 
*   *Note: The synthetic long-tailed (CIFAR-LT) and noisy datasets are generated dynamically using the scripts provided in our code.*

### 2. Clothing1M
*   **Description:** A large-scale real-world dataset with noisy labels, containing 1 million images of clothing.
*   **Download Link:** [https://github.com/Xiaobing-Han/Clothing1M](https://github.com/Xiaobing-Han/Clothing1M) (Please refer to the official instructions to obtain the data).
*   **Usage:** Extract the images and organize them into this folder as `./data/clothing1M/`.

### 3. Animal-10N
*   **Description:** A real-world dataset containing 50,000 images across 10 animal classes with human-annotated noise.
*   **Download Link:** [https://github.com/DISLab/ANIMAL-10N](https://github.com/DISLab/ANIMAL-10N) 
*   **Usage:** Extract the images and place them here as `./data/animal10n/`.

### 4. WebVision (mini)
*   **Description:** A large-scale dataset of real web images with noisy labels.
*   **Download Link:** [https://data.vision.ee.ethz.ch/cvl/webvision/dataset2017.html](https://data.vision.ee.ethz.ch/cvl/webvision/dataset2017.html)
*   **Usage:** We use the first 50 classes (mini version). Please download the images and annotations, and organize them here as `./data/webvision/`.
