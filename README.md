# TransformDomainContrastAnalysis
# HAAR Wavelet-Based Transform Domain Contrast Enhancement for Medical Images

A Python implementation of a **transform domain contrast enhancement** technique using the **HAAR Wavelet Transform**. The method enhances grayscale medical images by processing wavelet coefficients in the transform domain, improving image contrast while preserving edges and fine structural details.

---

## Overview

Medical images often exhibit low contrast due to imaging conditions, making anatomical structures difficult to visualize. Unlike conventional spatial-domain enhancement techniques, transform-domain methods operate on wavelet coefficients, enabling better preservation of image features and reduced noise amplification.

This project employs the **HAAR Wavelet Transform** to decompose the input image into frequency sub-bands. Contrast enhancement is applied to the approximation coefficients while preserving the detail coefficients, followed by image reconstruction using the inverse wavelet transform.

---

## Features

- Transform-domain image enhancement
- HAAR Wavelet decomposition and reconstruction
- Preserves edges and structural information
- Improves local and global image contrast
- Supports grayscale medical images
- Easy-to-understand Python implementation

---

## Algorithm Workflow

1. Read the grayscale medical image.
2. Apply **HAAR Discrete Wavelet Transform (DWT)**.
3. Decompose the image into four sub-bands:
   - LL (Approximation)
   - LH (Horizontal Details)
   - HL (Vertical Details)
   - HH (Diagonal Details)
4. Enhance the approximation (LL) component.
5. Preserve or refine the detail coefficients.
6. Perform inverse HAAR Wavelet Transform.
7. Generate the enhanced image.
8. Save and display the results.

---

## Project Structure

```text
HAAR-Transform-Contrast-Enhancement/
│
├── main.py
├── haar_enhancement.py
├── wavelet_utils.py
├── metrics.py
├── requirements.txt
├── README.md
│
├── input_images/
│   ├── CT/
│   ├── MRI/
│   └── Xray/
│
├── output_images/
│
└── sample_results/
```

---

## Requirements

- Python 3.9+

### Required Libraries

```text
numpy
opencv-python
pywavelets
matplotlib
scikit-image
scipy
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

or

```bash
pip install numpy opencv-python pywavelets matplotlib scikit-image scipy
```

---

## Input

Supported grayscale medical images:

- CT
- MRI
- X-ray

Supported formats:

- PNG
- JPG
- JPEG
- BMP
- TIFF

---

## Output

The program produces:

- Enhanced image
- Wavelet decomposition coefficients (optional)
- Comparison between original and enhanced images
- Image quality metrics

---

## Wavelet Decomposition

The HAAR Wavelet Transform decomposes the image into four frequency components:

| Sub-band | Description |
|----------|-------------|
| LL | Approximation (Low-Low) |
| LH | Horizontal Details |
| HL | Vertical Details |
| HH | Diagonal Details |

Only the approximation component is enhanced, while the detail coefficients preserve edge information.

---

## Evaluation Metrics

Performance can be evaluated using:

- Entropy
- PSNR
- SSIM
- AMBE
- RMSE
- MSE
- Standard Deviation
- Edge Preservation Index (EPI)
- Contrast Improvement Index (CII)

---

## Running the Project

Execute:

```bash
python main.py
```

or

```bash
python haar_enhancement.py
```

---

## Applications

- Medical image preprocessing
- CT image enhancement
- MRI enhancement
- Chest X-ray enhancement
- Biomedical image analysis
- Computer-Aided Diagnosis (CAD)
- Computer vision preprocessing

---

## Processing Pipeline

```text
Input Medical Image
          │
          ▼
HAAR Wavelet Transform
          │
          ▼
LL, LH, HL, HH Sub-bands
          │
          ▼
Enhancement of LL Component
          │
          ▼
Inverse HAAR Wavelet Transform
          │
          ▼
Enhanced Medical Image
```

---

## Future Improvements

- Adaptive enhancement of wavelet coefficients
- Multi-level wavelet decomposition
- Hybrid HAAR + CLAHE enhancement
- Wavelet-SVD enhancement
- Deep learning-assisted wavelet enhancement
- GPU implementation for real-time processing

---

## Citation

If you use this repository in your research, please cite the associated publication or acknowledge this project.

---

## License

This project is intended for academic and research purposes. You are free to modify and use the code with appropriate attribution.

---

## Author

**Mrs. Sanhita Manna**



**Research Interests**

- Medical Image Processing
- Biomedical Signal Processing
- Image Enhancement
- Wavelet Transform
- Computer Vision
- Artificial Intelligence
