<p align="center">
  <img src="assets/banner.png" width="100%" alt="Brain Tumor Detection System. Master's thesis: a U-Net that outlines lower-grade glioma in MRI, pixel by pixel. 3,929 MRI slices, 110 patients, 14.9 million parameters. The picture shows a FLAIR slice with the tumor outlined by an expert.">
</p>

# Brain Tumor Detection System using Machine Learning & Deep Learning

![Master's thesis](https://img.shields.io/badge/Project-Master%27s%20thesis-e76624?style=flat-square)
![Python 3.10](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow and Keras](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Kaggle T4 GPU](https://img.shields.io/badge/Kaggle-T4%20GPU-20BEFF?style=flat-square&logo=kaggle&logoColor=white)

Outlining a brain tumor on an MRI scan is slow, careful work that has to be repeated slice after slice. This master's thesis project trains a **U-Net**, a convolutional neural network designed for medical images, to draw that outline automatically.

The model reads one MRI slice and gives every pixel a probability of being tumor. It learns from 3,929 slices of 110 patients with lower-grade glioma, each paired with a mask approved by a board-certified radiologist.

| At a glance | |
|:--|:--|
| **Task** | Binary segmentation: tumor or background, for every pixel |
| **Data** | 3,929 MRI slices from 110 patients (TCGA-LGG collection) |
| **Model** | Five-level U-Net with 21 convolutional layers and 14.9M parameters |
| **Training** | 150 epochs on an NVIDIA T4 GPU, about 5 hours |
| **Built with** | Python, TensorFlow / Keras, OpenCV, pandas, scikit-learn, Matplotlib |

**Jump to:** [Dataset](#dataset) | [Method](#method) | [Results](#results) | [Limitations](#limitations-and-next-steps) | [Run it](#run-it) | [References](#references)

## Dataset

<p align="center">
  <img src="assets/dataset-samples.png" width="100%" alt="Top row: one MRI slice shown as pre-contrast, FLAIR and post-contrast images, then with the expert mask, where tumor covers 3.6% of the pixels. Bottom row: four more FLAIR slices, two with tumor covering 4.2% and 0.9% of the pixels, and two with no tumor.">
</p>

Each slice is a 256 × 256 image whose three channels hold three MRI sequences: pre-contrast, FLAIR and post-contrast. The same tumor looks different in each one, and the network sees all three at once.

The orange areas are the expert masks that come with the dataset, not model output. Even in slices with a tumor, it fills only a few percent of the image, and many slices have none. That imbalance matters when reading the results.

## Method

1. **Prepare.** Scale each slice to values between 0 and 1. Turn its mask into 1 for tumor and 0 for background.
2. **Train.** Feed the U-Net random batches of 32 slices and adjust it so its output matches the masks.
3. **Predict.** Get a probability map for a slice and mark pixels above 0.5 as tumor.
4. **Evaluate.** Compare the result with the expert mask using Dice, IoU, precision, sensitivity and specificity.

### Network

<p align="center">
  <img src="assets/unet-architecture.png" width="100%" alt="U-Net diagram. The encoder goes from 256 by 256 pixels with 32 channels down to 16 by 16 with 512 channels, then pools to 8 by 8. The decoder mirrors it back up to 256 by 256. Skip connections join each encoder level to the matching decoder level. A final 1 by 1 convolution with sigmoid gives the tumor probability per pixel.">
</p>

The left side shrinks the slice step by step while learning *what* a tumor looks like. The right side scales it back to full size to show *where* the tumor is. Skip connections copy the fine detail straight across, so the outline stays sharp.

### Training

<p align="center">
  <img src="assets/training-curves.png" width="100%" alt="Two line charts over 150 epochs. Loss falls from about 0.04 to 0.0025 for training and 0.0027 for validation. Dice rises from about 0.07 to 0.921 for training and 0.920 for validation.">
</p>

| Setting | Value |
|:--|:--|
| Loss | Binary cross-entropy |
| Optimizer | Adam, learning rate 0.00001 |
| Batch size | 32 slices |
| Length | 150 epochs of 150 steps |
| Best checkpoint | Epoch 149, lowest validation loss |

Loss keeps falling and Dice keeps rising through all 150 epochs. The training and validation curves overlap because both draw from the same pool of slices, as explained below. The saved log is missing epoch 8, so the lines join epochs 7 and 9 directly.

## Results

Scores on the 393-slice test split, as recorded in the notebook:

| Metric | Score | What it measures |
|:--|--:|:--|
| **Dice** | **0.847** | Overlap between predicted and expert tumor area, using probabilities |
| IoU | 0.738 | A stricter measure of the same overlap |
| Precision | 0.900 | Of the pixels marked as tumor, how many really are |
| Sensitivity | 0.847 | Of the real tumor pixels, how many were found |
| Specificity | 0.999 | Of the background pixels, how many were left alone |
| F1 score | 0.871 | Balance of precision and sensitivity, at the 0.5 threshold |
| Pixel accuracy | 0.998 | Share of all pixels labelled correctly |

> [!NOTE]
> **These are not scores on unseen patients.** In this run the training generator drew from all 3,929 slices, so the test slices were also seen during training. The scores show how well the network learned this dataset. A split by patient is the first item under [next steps](#limitations-and-next-steps).

### Why Dice and not accuracy

<p align="center">
  <img src="assets/accuracy-vs-dice.png" width="100%" alt="Line chart of validation scores over 150 epochs. Pixel accuracy is flat, from 0.990 to 0.999. Dice climbs from 0.08 to 0.920. During epochs 1 to 7 the model finds no tumor pixel, yet accuracy is already 0.99.">
</p>

About 99% of all pixels are background, so a model that marks nothing at all still scores 0.99 on accuracy. That is exactly what happened in the first seven epochs of this run. Dice compares only the tumor areas, so it rises only as the prediction gets closer to the expert mask.

## Limitations and next steps

This is a research project, not a medical device. It marks where a tumor is, but it does not classify the tumor's type or grade.

1. **Split by patient.** Make the generator use the split it is given, and keep all slices of one patient on the same side. This turns the scores above into a fair test.
2. **Load images one way.** Training reads slices with OpenCV and the test cell reads them with Keras, which swaps the first and third MRI sequences. One shared loader removes the mismatch.
3. **Test on more data.** All patients come from one public collection of lower-grade gliomas. Other tumor types and scans from other sources are untested.
4. **Show predictions.** Publish the trained weights with side-by-side predictions on unseen patients.

## Run it

The notebook is written for Kaggle, where the data and a free GPU are available.

1. Create a new Kaggle notebook from the [LGG MRI Segmentation dataset](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation).
2. Import [`brain-mri-segmentation-lgg-dataset.ipynb`](brain-mri-segmentation-lgg-dataset.ipynb) into it.
3. Turn on a T4 GPU and run the cells in order. Full training takes about 5 hours.

The code was written for Python 3.10 and Keras 2. In a fresh session the plotting cell may stop with `KeyError: 'mean_io_u_3'`. If it does, change that name to `mean_io_u`, because Keras numbers the metric differently each session.

To run it elsewhere, download the dataset and change the Kaggle paths in the notebook.

## References

- M. Buda, A. Saha, M. A. Mazurowski. [Association of genomic subtypes of lower-grade gliomas with shape features automatically extracted by a deep learning algorithm](https://doi.org/10.1016/j.compbiomed.2019.05.002). *Computers in Biology and Medicine*, 2019. Source of the dataset and masks.
- N. Pedano et al. [The Cancer Genome Atlas Low Grade Glioma Collection (TCGA-LGG)](https://doi.org/10.7937/K9/TCIA.2016.L4LTD3TK). The Cancer Imaging Archive, 2016. Source of the MRI scans.
- O. Ronneberger, P. Fischer, T. Brox. [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597). MICCAI, 2015.
- The data generator used for evaluation is adapted from [zhixuhao/unet](https://github.com/zhixuhao/unet).

The results shown here are based upon data generated by the [TCGA Research Network](https://www.cancer.gov/tcga).

## License

This project is licensed under the **MIT License**. The MRI images come from the TCGA-LGG collection and keep their original terms of use.
