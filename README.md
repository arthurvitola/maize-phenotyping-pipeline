# Maize Phenotyping Pipeline

A Python-based automated image processing pipeline for high-throughput maize ear phenotyping, kernel counting, and yield estimation. 

This project is a Python adaptation and reimplementation of the digital imaging workflow originally proposed by **Makanza et al. (2018)**, moving the pipeline from ImageJ/macro-based environments to a modern, scriptable Python stack using OpenCV, Scikit-Image, and Pandas.

---

## Features

- **Automated Ear Detection:** Segments and isolates individual maize ears from background images using advanced morphological cleaning.
- **Grain-Level Analysis:** Applies adaptive binarization (Sauvola thresholding) and Watershed algorithms to isolate individual kernels, calculate circularity, and extract major/minor axes.
- **Yield & Weight Estimation:** Implements linear regression models to predict total kernel counts, average kernel weight, and total plot weight from digital images.
- **Batch Processing:** Iterates through an entire folder of images, outputs diagnostic visualization grids, and exports a consolidated summary table to CSV.

---

## Tech Stack

- **Python 3.x**
- **OpenCV (`cv2`):** Image loading, CLAHE, unsharp masking, and thresholding.
- **Scikit-Image (`skimage`):** Sauvola local thresholding, watershed segmentation, distance transforms, and region properties.
- **SciPy / NumPy:** Matrix operations and binary morphology.
- **Pandas & Matplotlib:** Data tabulation and pipeline diagnostic plot generation.

---

## Project Structure

```text
maize-phenotyping-pipeline
├── main.py                     # Entry point for batch processing
├── processor.py                # Core image processing and regression pipeline
├── requirements.txt            # Project dependencies
├── reduced-dataset/            # Input folder containing ear images (user-provided)
└── output/                     # Generated diagnostic plots & summary CSV
```

# Getting Started
Prerequisites

Ensure you have Python 3 installed. Install the required dependencies:
```Bash
pip install -r requirements.txt

```
## Sample Dataset

If you want to test the pipeline right away, you can use the sample dataset of maize ear images provided via Zenodo:

* **Repository / Source:** [Zenodo Record 7796696](https://zenodo.org/records/7796696)

## Running the Pipeline

1. Clone the repository:
```Bash
git clone [https://github.com/SEU-USUARIO/maize-phenotyping-pipeline.git](https://github.com/SEU-USUARIO/maize-phenotyping-pipeline.git)
cd maize-phenotyping-pipeline
```

2. Place your maize ear images inside a folder named ./reduced-dataset (or modify the path in main.py).

3. Run the script:
```Bash
python main.py
```
4. The script will process the images, generate visual diagnostic debugging plots in ./output/, and export a summary spreadsheet named maize_phenotyping_results.csv.

## Reference & Methodology

This pipeline is based on the methodologies and regression models described in the following scientific paper:

Makanza, R., Zaman-Allah, M., Cairns, J. E., Eyre, J., Burgueño, J., Pacheco, Á., Diepenbrock, C., Magorokosho, C., Tarekegne, A., Olsen, M., & Prasanna, B. M. (2018).
High-throughput method for ear phenotyping and kernel weight estimation in maize using ear digital imaging.
Plant Methods, 14, 49. https://doi.org/10.1186/s13007-018-0317-4
