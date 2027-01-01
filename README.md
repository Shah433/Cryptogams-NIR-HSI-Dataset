# Cryptogams-NIR-HSI-Dataset
This repository provides demonstration code for loading, visualising, and analysing the **Cryptogams Near-Infrared Hyperspectral Imaging (NIR-HSI) Dataset**. The dataset contains proximal NIR-HSI hypercubes acquired from naturally occurring cryptogamic communities, including **chlorolichen, cyanolichen, bryophyte (moss), and bark substrate** classes. The hypercubes were acquired using a **Specim FX17e pushbroom HSI camera** covering the **900–1700 nm NIR spectral range with 224 spectral bands**. The dataset was collected and maintained by the **Waikato Instrumentation and Measurement Research (WAI2M), Hyperspectral Imaging Research Group, University of Waikato, New Zealand**.   
       
Research Group Website: https://hsi.eng.waikato.ac.nz/homehsi/
              
The dataset was used in the conference paper:   
  
@inproceedings{faisal2026near,
  title={Near-Infrared Hyperspectral Imaging and Deep Learning for Semantic Segmentation of Cryptogams With Sparse Annotations},
  author={Faisal, Shah and Ooi, Melanie Po-Leen and Kuang, Ye Chow and Abeysekera, Sanush K and Thawdar, Yaminn},
  booktitle={2026 IEEE 12th International Conference on Smart Instrumentation, Measurement and Applications (ICSIMA)},
  pages={204--209},
  year={2026},
  organization={IEEE}
}

**Conference Paper DOI:** http://dx.doi.org/10.1109/ICSIMA71086.2026.11767172
             
--- 
   
## Dataset Access

The complete dataset is available from the following repository:

**Dataset DOI:** http://dx.doi.org/10.17632/p6pjkjpvxw.1

The dataset file:
 
```
Cryptogams_NIR_HSI_Dataset.h5
```

should be downloaded separately before running the demonstration notebook.

---

## Dataset Structure

The dataset is provided as a single HDF5 (`.h5`) file containing hyperspectral cubes, semantic masks, and wavelength information.

```
Cryptogams_NIR_HSI_Dataset.h5

├── Raw_Cubes
│   └── Shape: (39, 370, 520, 224)
│
├── SNV_Cubes
│   └── Shape: (39, 370, 520, 224)
│
├── FinalMasks
│   └── Shape: (39, 370, 520)
│
└── wavelength
    └── Shape: (224,)
```

### Dataset Variables

| Variable | Description | Dimensions | Data Type |
|---|---|---|---|
| `Raw_Cubes` | Relative reflectance hyperspectral cubes | `(39, 370, 520, 224)` | `float32` |
| `SNV_Cubes` | SNV-normalised reflectance hyperspectral cubes | `(39, 370, 520, 224)` | `float16` |
| `FinalMasks` | Pixel-level semantic masks | `(39, 370, 520)` | `uint8` |
| `wavelength` | Wavelength vector (nm) | `(224,)` | `float32` |

---

## Semantic Label Definition

The pixel-level semantic masks use the following label scheme:

| Label | Class |
|---|---|
| 0 | Background |
| 1 | Chlorolichen |
| 2 | Cyanolichen |
| 3 | Bryophyte |
| 4 | Bark |
| 255 | Unknown / Unlabelled (Ignore) |

The ignore label (255) represents specimen pixels that could not be confidently assigned to a class during annotation and are marked as unlabelled regions.

---

## Repository Contents

```
Cryptogams-NIR-HSI-Dataset/

├── Cryptogams_NIR_HSI_Dataset_Demo.ipynb
├── README.md
├── requirements.txt
└── LICENSE
```
 
---

## Installation

Install the required Python packages:

```bash
pip install -r requirements.txt
```

The notebook requires:

```
numpy
matplotlib
h5py
jupyter
```

---

## Running the Demonstration Notebook

The notebook demonstrates:

1. Loading the HDF5 dataset
2. Inspecting dataset structure
3. Visualising hyperspectral samples and semantic masks
4. Computing dataset statistics
5. Analysing class distribution

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
Cryptogams_NIR_HSI_Dataset_Demo.ipynb
```

---

## Dataset Path Configuration

After downloading:

```
Cryptogams_NIR_HSI_Dataset.h5
```

update the dataset path in the notebook:

```python
# ============================================================
# Dataset Path
# ============================================================

# Update H5_PATH to the location where you downloaded
# 'Cryptogams_NIR_HSI_Dataset.h5' on your computer.

H5_PATH = r"/path/to/Cryptogams_NIR_HSI_Dataset.h5"
```

Replace the path with the actual location of the downloaded dataset.

Example (Windows):

```python
H5_PATH = r"C:\Users\YourName\Downloads\Cryptogams_NIR_HSI_Dataset.h5"
```

Example (Linux/Mac):

```python
H5_PATH = "/home/user/data/Cryptogams_NIR_HSI_Dataset.h5"
```

---

## Dataset Summary

- Number of hyperspectral images: **39**
- Spatial dimension: **370 × 520 pixels**
- Spectral bands: **224**
- Spectral range: **900–1700 nm**
- Annotated images: **29**
- Unannotated images: **10**

---

## Associated Publication

The dataset preparation, annotation strategy, and segmentation methodology are described in:

**S. Faisal et al.** *"Near-Infrared Hyperspectral Imaging and Deep Learning for Semantic Segmentation of Cryptogams With Sparse Annotations."* 
The IEEE 12th International Conference on Smart Instrumentation, Measurement and Applications (ICSIMA 2026). Accepted paper, Paper ID: 1571310702.

---

## Citation

If you use this dataset in your research, please cite the dataset and associated publication.

### Dataset Citation

```
Faisal, Shah; Ooi, Melanie  (2026), “A Proximal Near-Infrared Hyperspectral Imaging Dataset of Cryptogamic Communities”, Mendeley Data, V1, doi: 10.17632/p6pjkjpvxw.1
```

### Paper Citation

```
@inproceedings{faisal2026near,
  title={Near-Infrared Hyperspectral Imaging and Deep Learning for Semantic Segmentation of Cryptogams With Sparse Annotations},
  author={Faisal, Shah and Ooi, Melanie Po-Leen and Kuang, Ye Chow and Abeysekera, Sanush K and Thawdar, Yaminn},
  booktitle={2026 IEEE 12th International Conference on Smart Instrumentation, Measurement and Applications (ICSIMA)},
  pages={204--209},
  year={2026},
  organization={IEEE}
}
```

---

## License

```
Dataset:
Creative Commons Attribution 4.0 International (CC BY 4.0)

Code:
MIT License

```
