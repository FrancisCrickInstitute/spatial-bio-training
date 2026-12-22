# Spatial Biology Workshop

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/downloads/) [![Built with Pixi](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/prefix-dev/pixi/main/assets/badge/v0.json)](https://pixi.sh) ![GitHub](https://img.shields.io/github/license/FrancisCrickInstitute/spatial-bio-training?color=green&style=plastic)

> **Note:** this workshop is under development. Registration, instructors, venue, slides and the workshop data will be added here as they are finalised.

**Dates:** 25–26 February 2027, with online set-up on 18 February · **Places:** 20–30 · **Bring your own laptop** (see [Preparation](#preparation))

![Microscopy image of cells that changes from left to right: stained cells, then outlined and coloured cells, then lines connecting neighbouring cells](./assets/intro-to-QuPath-hero-2000x1250.jpg)

## Overview

A two-day, hands-on workshop on analysing spatial biology data. **Day 1** uses [QuPath](https://qupath.github.io/) to explore, segment and classify cells interactively. **Day 2** rebuilds the same analysis in **Python**, then goes further with transcripts, segmentation quality control and spatial statistics.

Both days use the same public tissue section, which has multiplex immunofluorescence (protein), H&E and in situ transcript data: a region of 10x Genomics' [Xenium In Situ Gene and Protein Expression data for FFPE Human Renal Cell Carcinoma](https://www.10xgenomics.com/datasets/xenium-protein-ffpe-human-renal-carcinoma), used under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence.

By the end of the workshop you should be able to:

1. Explain how multiplex IF, H&E and in situ transcript data relate on one section, and what each can and can't tell you.
2. Segment nuclei and cells, and measure per-cell marker intensities and transcript counts.
3. Classify cells by marker thresholds (QuPath) and by unsupervised clustering (Python).
4. Describe spatial organisation: neighbourhoods, cell–cell co-location, tissue niches.
5. Move results between QuPath and Python, and judge which tool suits which question.

The workshop will not analyse your own data. Its aim is to give you enough grounding to choose the right tools for your data, and to ask the right questions when evaluating new ones.

## Registration

Registration is by application and is not yet open. The application form asks about your research and what you hope to get from the workshop.

## Preparation

You will work on your own laptop throughout: Windows, macOS on Apple Silicon (M1 or later) or Linux, with at least 8 GB of memory. You do not need a GPU.

Before the workshop, follow the [installation instructions](Pages/Installation-Instructions.md) to install QuPath and the Python environment, check that everything works, and download the workshop data. There is an online set-up session on 18 February, 14:00–15:00.

## Programme

### Before the workshop: Thursday 18 February (online)

| Time | |
|---|---|
| 14:00–15:00 | Pre-workshop set-up |

### Day 1: spatial biology in QuPath (Thursday 25 February)

| Time | |
|---|---|
| 09:00–09:30 | Registration |
| 09:30–10:00 | Welcome and introduction |
| 10:00–11:00 | **Session 1:** Digital images and an introduction to spatial biology |
| 11:00–11:15 | Coffee break |
| 11:15–11:30 | Pre-session talk: Quality control |
| 11:30–13:00 | **Session 2:** H&E workflow: tissue detection, region classification, cell detection |
| 13:00–14:00 | Lunch |
| 14:00–14:15 | Pre-session talk: TBC |
| 14:15–15:45 | **Session 3:** Multiplex IF workflow: cell segmentation with InstanSeg, cell classification, phenotypes |
| 15:45–16:00 | Coffee break |
| 16:00–16:15 | Pre-session talk: TBC |
| 16:15–17:45 | **Session 4:** Spatial analysis in QuPath, and exporting results for Day 2 |
| 18:00 onwards | Socialising |

#### What each session covers

Day 1 starts from the basics: you don't need any experience of QuPath or image analysis. Select a session to see more.

<details markdown="block">
<summary><b>Session 1: Digital images and an introduction to spatial biology</b></summary>

What spatial biology methods measure, and how to find your way around the images they produce.

- What multiplex immunofluorescence (IF), H&E and in situ transcript data each tell you, and what they can't
- The basics of digital images: pixels, channels, histograms, metadata and image pyramids
- Finding your way around QuPath, creating a project and importing the workshop images
- Exploring the kidney cancer section: choosing channels and adjusting how they are displayed

</details>

<details markdown="block">
<summary><b>Session 2: H&E workflow</b></summary>

Going from a stained tissue section to regions and cells you can count.

- Separating the haematoxylin and eosin stains (colour deconvolution)
- Marking areas of tissue, by hand with the annotation tools and automatically with a threshold
- Training a machine-learning pixel classifier to label regions of the tissue
- Detecting cells, measuring them within each region, and exporting the measurements
- Comparing your regions with a set of pathology annotations

</details>

<details markdown="block">
<summary><b>Session 3: Multiplex IF workflow</b></summary>

Finding cells in a 35-channel image and working out what they are.

- Segmenting nuclei and cells with InstanSeg, a deep-learning model
- Measuring the intensity of each marker in each cell, and adding further measurements to help tell cells apart
- Classifying cells with thresholds, and by training a machine-learning classifier
- Combining markers into phenotypes, such as CD8+ T cells and macrophages

</details>

<details markdown="block">
<summary><b>Session 4: Spatial analysis and export</b></summary>

Asking where the cells are, and preparing your results for Day 2.

- Mapping where cells are concentrated, with density maps
- Measuring distances between cells and regions
- Connecting neighbouring cells with Delaunay triangulation
- Exporting your classified cells, which you will use again in session 7

</details>

### Day 2: spatial omics in Python (Friday 26 February)

| Time | | Notebook |
|---|---|---|
| 09:00–10:30 | **Session 5:** From QuPath to Python: Jupyter notebooks | [05](https://github.com/FrancisCrickInstitute/spatial-bio-training/blob/main/notebooks/05_from_qupath_to_python.ipynb) |
| 10:30–10:45 | Coffee break | |
| 10:45–11:00 | Pre-session talk: Data interpretation and statistical significance | |
| 11:00–12:30 | **Session 6:** The SpatialData data model, transcripts, deep-learning cell segmentation and quality control | [06](https://github.com/FrancisCrickInstitute/spatial-bio-training/blob/main/notebooks/06_segmentation_and_qc.ipynb) |
| 12:30–13:30 | Lunch | |
| 13:30–15:00 | **Session 7:** Cell types: clustering and comparison | [07](https://github.com/FrancisCrickInstitute/spatial-bio-training/blob/main/notebooks/07_cell_types.ipynb) |
| 15:00–15:15 | Coffee break | |
| 15:15–16:45 | **Session 8:** Spatial organisation, niches, and where to go next | [08](https://github.com/FrancisCrickInstitute/spatial-bio-training/blob/main/notebooks/08_spatial_and_next_steps.ipynb) |

#### What each session covers

Select a session to see more. Each one is a Jupyter notebook. Most of the code is already written, with short exercises for you to complete.

<details markdown="block">
<summary><b>Session 5: From QuPath to Python</b></summary>

Repeating a Day 1-style analysis in Python, on a small part of the same image, to see what happens at each step.

- A short introduction to Jupyter notebooks
- Opening the images and annotations you used in QuPath
- Finding nuclei with automatic thresholds, separating those that touch, and growing them into cells
- Measuring markers and classifying cells with simple rules
- **Main exercise:** how much do your segmentation choices change the biological conclusions?

</details>

<details markdown="block">
<summary><b>Session 6: SpatialData, segmentation and quality control</b></summary>

Bringing images, transcripts and cells together, and asking how far to trust a segmentation.

- SpatialData: one container for images, transcripts, cell outlines and tables
- Segmenting cells with InstanSeg in Python, using Sopa
- Counting the transcripts in each cell
- Comparing segmentations (10x's, InstanSeg's and your own from session 5) with quality metrics from SegTraQ
- **Main exercise:** what do you gain and lose by making the cells larger?

</details>

<details markdown="block">
<summary><b>Session 7: Cell types</b></summary>

Using gene expression to work out what each cell is, and checking the answer against protein.

- Normalising transcript counts and protein intensities
- Clustering cells by their RNA with scanpy, and naming the clusters using marker genes
- Mapping the cell types in the tissue
- Comparing RNA with protein in the same cells, and with phenotypes from QuPath
- **Main exercise:** repeat the analysis on your own cells from session 6 and your phenotypes from Day 1

</details>

<details markdown="block">
<summary><b>Session 8: Spatial organisation, niches and where to go next</b></summary>

Asking which cells are found together, and how to carry on after the workshop.

- Building a graph of neighbouring cells
- Testing which cell types are neighbours more often than expected by chance, and at what distances, with squidpy
- Grouping cells into niches by what surrounds them, and comparing the niches with pathology annotations
- Taking the results back to QuPath
- **Discussion:** how to evaluate new tools, and which ones to look at next

</details>

Completed versions of the notebooks are in [`solutions/`](https://github.com/FrancisCrickInstitute/spatial-bio-training/tree/main/solutions). You'll run the notebooks on your own laptop during the workshop, from the workshop folder you download in [Preparation](#preparation).

## Additional material

- [CellSurvey](https://github.com/FrancisCrickInstitute/CellSurvey): a pipeline that runs the Day 2 analysis end to end, built on [Sopa](https://prism-oncology.github.io/sopa).
- [Introduction to image analysis](https://github.com/FrancisCrickInstitute/introduction-to-image-analysis): our general image-analysis workshop.

## Licence

The workshop material in this repository is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/): you may share and adapt it, with credit, as long as you share your version under the same licence. The dataset is 10x Genomics' and keeps its own licence, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
