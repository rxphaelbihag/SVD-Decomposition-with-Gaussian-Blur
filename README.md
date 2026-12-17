# Image Compression & Reconstruction: SVD with Gaussian Blur

## Overview

This project investigates how Gaussian smoothing affects the low-rank representation of grayscale images using **Singular Value Decomposition (SVD)**. It compares reconstruction quality, estimated storage requirements, and singular-value energy across multiple blur levels and truncated SVD ranks.

The main analysis is implemented in [`svd_image_compression_gaussian_blur.ipynb`](svd_image_compression_gaussian_blur.ipynb).

## Objectives

- Prepare a consistent set of grayscale images for matrix-based analysis.
- Apply Gaussian blur at several smoothing levels.
- Reconstruct images using truncated SVD at different ranks.
- Evaluate reconstruction error using the Frobenius norm and Peak Signal-to-Noise Ratio (PSNR).
- Estimate storage savings and compression ratios for low-rank representations.
- Examine singular-value decay and determine the rank needed to retain a target fraction of matrix energy.

## Images

The notebook downloads three study images from the project's GitHub repository: **Afghan Girl**, **Eiffel Tower**, and **Mona Lisa**. Each image is resized to **500 × 500 pixels** and converted to 8-bit grayscale before the SVD experiments. An internet connection is required when running the data-loading cell.

## Experiment Configuration

| Parameter | Values | Description |
|---|---|---|
| Image dimensions | 500 × 500 | Common size used for all images |
| Gaussian sigma | 0, 1, 2, 3, 4 | Controls smoothing strength; 0 is the unblurred baseline |
| SVD rank | 1, 2, 4, ..., 100 | Number of singular components retained |
| Energy threshold | 0.90 | Target cumulative squared-singular-value energy |

## Evaluation Metrics

### Frobenius Norm Error

The Frobenius norm measures the overall difference between the original image matrix and its reconstruction:

$$
E = \|A-\hat{A}\|_F
$$

A smaller value indicates a closer reconstruction.

### Peak Signal-to-Noise Ratio (PSNR)

PSNR expresses mean squared reconstruction error on a logarithmic decibel scale. The notebook uses a peak grayscale intensity of 255. A higher PSNR indicates lower pixel-wise error.

### Estimated Storage Saved

For an image matrix with height \(H\), width \(W\), and retained rank \(k\), the notebook estimates the number of values in the SVD representation as:

$$
k(H+W+1)
$$

The estimated percentage of storage saved is:

$$
\left(1-\frac{k(H+W+1)}{HW}\right)\times 100
$$

Positive values indicate fewer stored values than the original dense matrix. Negative values indicate that the factor representation is larger.

### Compression Ratio

The estimated compression ratio is:

$$
\frac{HW}{k(H+W+1)}
$$

A larger ratio indicates a smaller estimated representation relative to the original matrix.

### Significant Singular Values

The required rank is the smallest number of leading singular values whose cumulative squared energy reaches the selected threshold:

$$
\frac{\sum_{i=1}^{k}s_i^2}{\sum_i s_i^2}\geq 0.90
$$

This is an energy-retention criterion, not a direct guarantee of visual quality.

## Notebook Sections

1. **Data Wrangling** — imports dependencies, downloads and standardizes images, displays the originals, converts them to grayscale, examines intensity histograms, and creates NumPy matrices.
2. **Evaluation Metrics and Helper Functions** — defines the Frobenius error, truncated SVD reconstruction, storage estimate, energy-based required-rank calculation, and compression ratio.
3. **Experiment Configuration** — sets Gaussian sigma values, tested ranks, and the images included in the experiment.
4. **Compression Error vs. Rank** — compares reconstruction error across ranks and blur levels.
5. **PSNR vs. Rank** — compares reconstruction quality using PSNR.
6. **Estimated Storage Saved** — plots theoretical storage savings at each rank.
7. **Singular Value Decay** — visualizes singular-value spectra on a logarithmic scale.
8. **Required Rank** — reports the rank needed to retain 90% of singular-value energy.
9. **PSNR vs. Compression Ratio** — visualizes the relationship between estimated compression and reconstruction quality.
10. **Interpretation and Limitations** — explains how to interpret the results and identifies methodological limitations.

## Requirements

The notebook uses Python and the following packages:

- NumPy
- pandas
- Matplotlib
- Pillow
- requests
- SciPy
- tqdm
- Jupyter Notebook or JupyterLab

Install the dependencies with:

```bash
pip install numpy pandas matplotlib pillow requests scipy tqdm jupyter
```

## How to Run

1. Clone or download the repository.
2. Open a terminal in the project directory.
3. Install the required packages.
4. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `svd_gaussian_annotated.ipynb`.
6. Run the notebook cells from top to bottom.

The notebook downloads the study images from GitHub during execution, so ensure that the image URLs are reachable.

## Important Interpretation Note

Each reconstruction is generated from a **Gaussian-blurred image**, but Frobenius error and PSNR are computed against the **original unblurred image**. These metrics therefore reflect both information lost through Gaussian smoothing and information lost through truncating the SVD to rank \(k\).

This is appropriate when evaluating the combined blur-plus-compression pipeline. To isolate SVD truncation error, compare each reconstruction with its corresponding blurred input instead.

The storage-saving and compression-ratio calculations are theoretical element-count estimates. They are not measured compressed image-file sizes and do not account for numeric precision, encoding, or metadata.

## Repository Structure

```text
.
├── README.md
├── svd_gaussian_annotated.ipynb
└── study_images/
    ├── AfghanGirl.jpg
    ├── EiffelTower.jpg
    └── MonaLisa.jpeg
```

The `study_images/` directory represents the expected source-image organization. The notebook currently retrieves the images from the configured GitHub raw URLs.

## License and Image Attribution

The notebook does not specify license or attribution information for the source images. Add the appropriate licenses and image credits before redistributing the project.
