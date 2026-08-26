# Underwater Hyperspectral and RGB Segmentation

Aalborg University semester project investigating unsupervised underwater image segmentation using hyperspectral and RGB imaging.

The project included custom underwater data collection, spectral-data analysis, RGB segmentation, and a hyperspectral segmentation model based on a 3D convolutional autoencoder. The hyperspectral part of the project later formed the basis of the peer-reviewed OCEANS 2025 paper **“Snapshot Hyperspectral Imaging for Underwater Object Segmentation.”**

![Experimental setup](figures/experimental_setup.png)

## Project scope

- Custom underwater RGB and hyperspectral dataset collection
- Cubert Ultris S5 hyperspectral imaging
- Camera calibration and underwater illumination analysis
- Spectral preprocessing and signal-quality analysis
- Spectral unmixing and endmember analysis
- RGB unsupervised segmentation
- 3D convolutional autoencoder for hyperspectral representation learning
- Clustering-based unsupervised segmentation
- Evaluation against clustering baselines

## Example segmentation results

![Segmentation result](figures/segmentation_example_1.png)

![Segmentation result](figures/segmentation_example_2.png)

## Publication

**Aba Antal, Ulisse Valeriani, Alfred H. Lenk, Ivan Radko, Fredrik F. Sørensen, Jesper Liniger, Christian Mai.**  
*Snapshot Hyperspectral Imaging for Underwater Object Segmentation.* OCEANS 2025 Brest, IEEE, 2025.  
DOI: [10.1109/OCEANS58557.2025.11104586](https://doi.org/10.1109/OCEANS58557.2025.11104586)

The publication lists Aba Antal and Ulisse Valeriani as equal first contributors.

- [Paper PDF](docs/oceans-2025-paper.pdf)
- [Full semester project report](docs/project-report.pdf)

## Repository contents

This repository is primarily a **research/project documentation repository**. The original training and preprocessing source code was not included in the material used to prepare this public package, so the repository does not claim to provide a reproducible software release.

```text
.
├── docs/
│   ├── oceans-2025-paper.pdf
│   └── project-report.pdf
├── figures/
│   ├── experimental_setup.png
│   ├── model_architecture.png
│   ├── segmentation_example_1.png
│   └── segmentation_example_2.png
├── CITATION.cff
└── README.md
```

## Project team

Semester project participants:

- Aba Antal
- Alfred Helmut Lenk
- Ivan Radko
- Ulisse Valeriani

The publication includes additional coauthors and supervision / research contributions as listed in the paper.

## License

No open-source license is applied to the project materials in this repository. The publication and report should be shared only under terms compatible with the authors' and publisher's rights.
