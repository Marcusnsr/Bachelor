# Cellular Cartography

**Finding inflammation in tissue samples from patients with inflammatory bowel disease.**

My bachelor's project in Machine Learning and Data Science at the University of Copenhagen, June 2024: *Cellular
Cartography: Navigating the Histological Terrain of IBD with AI*. Supervisor: Bulat Ibragimov.

<p>
  <img src="figures/cover.png" height="300" alt="Cover image of the project">
  <img src="figures/neutrophil_heatmap.png" height="300" alt="Heatmap of neutrophils in a tissue tile">
</p>

*Right: a tissue tile where the model has marked the neutrophils.*

## Overview

Doctors judge how severe inflammatory bowel disease (IBD) is partly by looking at tissue samples under a microscope, for
example with the Nancy index. Neutrophils, a type of immune cell, are one of the main signs of active inflammation. Finding
them by hand in a whole slide takes time, and two people don't always agree.

This project builds a pipeline that takes a whole-slide image, finds the cells, decides which ones are neutrophils, and
draws a heatmap of where they are.

## Pipeline

1. Select the tissue in the whole-slide image and split it into tiles of 256x256 pixels.
2. Remove tiles that are mostly background.
3. Segment every cell with a fine-tuned [StarDist](https://github.com/stardist/stardist) model.
4. Cut out each cell and classify it as neutrophil or not with a ResNet-34.
5. Map the cells back to the slide and draw the heatmap.

## Results

| Step | Result |
|---|---|
| Cell segmentation (StarDist, IoU 0.5) | Precision 0.68, recall 0.64, F1 0.66 on 115,087 cells |
| Neutrophil classification (balanced test set of 1,017 cells) | Accuracy 92.5 %, sensitivity 0.91, specificity 0.94 |

A full slide took about 30 minutes to process.

<img src="figures/classifier_confusion_matrix.png" width="420" alt="Confusion matrix of the neutrophil classifier">

## Repository

| Path | Contents |
|---|---|
| `1_stardist_segmentation.ipynb` | Fine-tuning and evaluating StarDist |
| `2_neutrophil_classifier.ipynb` | Extracting cell patches and training the classifier |
| `3_segmentation_and_classification.ipynb` | Both models together on single tiles |
| `4_whole_slide_pipeline.ipynb` | The full pipeline on a whole-slide image, with heatmaps |
| `experiments/` | Earlier attempts, mainly U-Nets with different encoders |
| `figures/` | Figures and training logs |
| `slides/` | Short project overview (in Danish) |

## Data

The models were trained on about 5,000 tiles from the [CoNIC challenge](https://conic-challenge.grand-challenge.org/). The
data and the model weights are not included, so the notebooks need your own copies and paths to run.

## Built with

Python, StarDist (TensorFlow), PyTorch Lightning, fastai, timm and OpenSlide.
