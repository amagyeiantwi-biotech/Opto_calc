# Opto_calc: Ophthalmic Clinical and Research Toolkit

Opto_calc is a Python-based library designed to bridge the gap between clinical ophthalmology and data science. It provides standardized tools for refractive data processing, essential for building clean datasets in translational neuroscience and ophthalmic biotech.

## Scientific Context
In clinical research, refractive data is often recorded in inconsistent formats, such as Plus versus Minus cylinder notation. This repository automates the standardization of these variables, which is a critical preprocessing step for training machine learning models or performing statistical analysis on Electronic Medical Record (EMR) data.

## Features

### 1. Refractive Standardization
* **Spherical Equivalent (SE) Calculation:** Reduces complex prescriptions to a single numeric value (SE = Sphere + Cyl/2), allowing for simplified statistical analysis of refractive error.
* **Toric Transposition:** Seamlessly converts between Optometric (Minus Cyl) and Ophthalmic (Plus Cyl) notations while maintaining optical integrity.

### 2. Biometry and IOL Estimation
* **SRK II Formula:** Implements the SRK II regression model to estimate Intraocular Lens (IOL) power for cataract surgery.
* **Axial Length Adjustments:** Includes logical branching to adjust constants based on globe length (High Myopia versus Hyperopia), demonstrating an understanding of ocular biometry.



## Usage

```python
# Example: Standardizing a prescription
from opto_calc import transpose_prescription

# Input: Sphere -2.50, Cylinder -1.00, Axis 90 (Minus Cyl)
sphere, cyl, axis = transpose_prescription(-2.50, -1.00, 90)

# Output: Transposed Rx: -3.50 +1.00 x 180 (Plus Cyl)
print(f"Transposed Rx: {sphere:.2f} +{abs(cyl):.2f} x {axis}")
