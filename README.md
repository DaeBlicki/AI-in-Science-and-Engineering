# AISE project HS2026

## 💡 Description

This project consists of three main tasks -- *Visualizing Loss Landscapes: PINNs vs. Data-Driven*, *Training an FNO to approximate a dynamical system*, and *Geometry-Aware Operator Transformer (GAOT)* -- and contains the source code and a detailed report for each task.

## ⚙️ Getting Started

The project was written on *Ubuntu* (version 22.04.5) in *Visual Studio Code* (version 1.108.1) using *Jupyter Extension* (v2025.9.1). The Jupyter notebook kernel `aise-project` was used to solve the PINN (`task01.ipynb`) and FNO (`task02.ipynb`) problems. The GAOT task (`task03.ipynb`) used the kernel `env-gaot`. The requirements were stored in the corresponding `.txt` files.

## ✏️ Authors
David Blickenstorfer, **D-MATH**, *davidbl@student.ethz.ch*

## 🔗 Licence
This project is part of the Lecture *AI in Science and Engineering* [401-4656-21L] and was developed at ETH Zurich.

## 💖 Acknowledgments

The author thanks Shizheng-Wen and Raonic Bogdan, the Teaching Assistants, for their reference code, support and teaching. The author also thanks Rebecca, Stackoverflow user, for it support in the community and observed that [**xarray must be imported before h5py**](https://stackoverflow.com/questions/63142417/python-xarray-and-h5py-incompatibility).

## 📚 References
* [Tutorial 3 - PINN Training (Solutions)](https://colab.research.google.com/drive/1d3C1nMYLacEgTVOx0Wfc4RVj0Mb7rRBl#scrollTo=HgRzd8_wfQxK)
* [Tutorial 4 - Fourier Neural Operator (Solutions)](https://colab.research.google.com/drive/1DBZW3AYwzQaxUoXjRxNQml7ClUQFJCR9?usp=sharing)
* [Tutorial 6 - Tutorial 6 - Operator Learning - Time-Dependent  Convolutional Neural Operator (Solutions)](https://colab.research.google.com/drive/1HjZinZK5dE2iUINfAergezmaK1HCKgWY?usp=sharing#scrollTo=kBMhh_Kzh2uT)
* [Tutorial 9 - Geometry Aware Operator Transformer (Solutions)](https://colab.research.google.com/drive/1-Yr1nwka82zpT1TRRWY1f0xWl5BOTe4P?usp=drive_link)
* [Zongyi Li et al., "Fourier Neural Operator for Parametric Partial Differential Equations", *2020*](https://doi.org/10.48550/arXiv.2010.08895)
* [Shizheng Wen et al., "Geometry Aware Operator Transformer as an Efficient and Accurate Neural Surrogate for PDEs on Arbitrary Domains", *2025*](https://doi.org/10.48550/arXiv.2505.18781)