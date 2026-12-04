<p align="center">
  <img src="docs/images/hero.png" alt="E-san AI: a first CNN on NDVI rasters" width="100%">
</p>

<p align="center">
  <img alt="data" src="https://img.shields.io/badge/data-NDVI%20GeoTIFF-222222?style=flat-square">
  <img alt="model" src="https://img.shields.io/badge/model-CNN-222222?style=flat-square">
  <img alt="framework" src="https://img.shields.io/badge/framework-TensorFlow-222222?style=flat-square">
  <img alt="notebook" src="https://img.shields.io/badge/notebook-Colab-222222?style=flat-square">
</p>

<p align="center">
  <b>Read NDVI rasters, compare scenes, and train a small CNN to separate vegetated from non vegetated areas.</b><br>
  An early experiment in deep learning on satellite indices.
</p>

---

## Why this exists

NDVI tells you how green a place is, but turning a stack of NDVI images into a decision, plant or not, is a classification problem. This notebook was a first attempt at doing that with a convolutional network instead of a fixed threshold.

## How it works

![NDVI GeoTIFFs, compare, label, CNN, sigmoid output. Diagram by the author.](docs/images/pipeline.png)

1. Load four NDVI GeoTIFFs with rasterio and plot them side by side.
2. Look at the change between scenes to separate areas with and without a plant signal.
3. Train a small Keras CNN (two Conv2D and max pooling blocks, flatten, a 64 unit dense layer) with a sigmoid output and binary cross entropy, one prediction per patch.

## Features

- Side by side NDVI visualisation with a shared colour scale.
- A compact CNN that trains quickly on Colab.

## Quickstart

Open `E_san_AI.ipynb` in Google Colab and upload your own NDVI GeoTIFFs when prompted.

## Repository layout

```
E_san_AI.ipynb   notebook
e_san_ai.py      the same code exported as a script
```

## Limitations and next steps

- It predicts one label per patch, so the map is only as fine as the patch size. A segmentation model would give per pixel labels.
- There is no held out evaluation yet.
- Later work on land cover segmentation is in [LandCover_U-Net](https://github.com/Teera235/LandCover_U-Net).

## Credits

Built by Teerathap Yaisungnoen.

## License

No license file yet. All rights reserved until one is added.
