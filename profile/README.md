# pymaitre
This organization is ment to have private tools for research aimed to help medical physicist in delivering tools for clinical usage. 
It is like a Maitre, not visible but present needed for an efficient and agile interaction with clinics. The idea behind is that we can have different maitres, 
with different tecnical profiles and from different institutes helping each other for the same scope.
Link to repositories are public documentation of them, the code is instead private.

![pymaitre_qr_code](https://github.com/pymaitre/.github/blob/main/profile/pymaitre_qrcode.png)

A. Libraries implemented for images (e.g., CT):
  1) **[pydicomlink](https://github.com/pymaitre/pydicomlink)**:
  Python library for DICOM query/retrieve.
  2) **[Pydicom-Toolkit](https://github.com/pymaitre/pydicom-toolkit)**:
  Python toolkit for organising, anonymising, and exporting DICOM medical imaging datasets.
  3) **[resmip](https://github.com/pymaitre/resmip)**:
  Python library for Medical Image Processing (MIP).
  4) **[Densitometry](https://github.com/pymaitre/Densitometry)**:
  Python library for DICOM analysis, extraction of ROI's densitometry histograms and the associated features.
  5) **[libsrdl](https://github.com/pymaitre/libsrdl)**:
  Package for DL librabry applied to medical physics, applications for segmentation.
  6) **[vetr-ai](https://github.com/pymaitre/vetr-ai)**:
  Python library for processing, analyzing, and preparing Whole Slide Images (WSIs) in digital pathology.
  It offers fast I/O, reliable preprocessing utilities, and YOLO-ready tissue segmentation, making it a solid foundation for AI workflows on histology slides.

Use it as a general-purpose WSI toolkit or as a modular API inside research pipelines and applications.

B. Private libraries implemented for databases:
  1) **[SQLHub](https://pymaitre.github.io/SQLHub)**:
  Code dealing with the interaction between analysis in Python and databases stored in SQL servers.
  2) **DBpromod**:
  Python library for database preprocessing.
  3) **DBanalysis**:
  Python library for AI models, optimization and boostrapping tecniques.
  4) **DBoutputs**:
  Python library for saving plots and Excel databases.
  5) **medicalAI**:
  It uses the cited in-house DB codes (B: 1, 2, 3, 4) to preprocess data, select best features (e.g. bootstrap or backward feature selection), 
  run models (logit and more complex AI models), extract plots (e.g., ROC, PR, calibration map) and perform prediction on new data.

REFERENCE PAPERS:
- [Ubeira-Gabellini et al. 2024](https://doi.org/10.3390/cancers16050934) (Cancers 2024, 16(5), 934, doi: https://doi.org/10.3390/cancers16050934) using medicalAI
- [Pavarini et al. 2024](https://doi.org/10.1016/j.radonc.2024.110230) (Radiotherapy and oncology 2024, 195, 110230, doi: https://doi.org/10.1016/j.radonc.2024.110230) using medicalAI
- [G. Palazzo et al. 2026](https://doi.org/10.1016/j.ejmp.2026.107355) (**Vetr-AI: A unified framework for model-agnostic whole-slide image analysis**, *Physica Medica* 153 (2027) 107355, doi: https://doi.org/10.1016/j.ejmp.2026.107355)

NOTES:
The documentation is under construction.
