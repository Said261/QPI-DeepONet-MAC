# QPI-DeepONet-MAC: Scalable and Stable Hybrid Classical-Quantum Physics-Informed Deep Operator Networks

[![arXiv](https://img.shields.io/badge/arXiv-2026-b31b1b.svg)](https://arxiv.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c.svg)](https://pytorch.org/)
[![PennyLane](https://img.shields.io/badge/PennyLane-0.35%2B-00b894.svg)](https://pennylane.ai/)
[![Checkpoints](https://img.shields.io/badge/Checkpoints-Google%20Drive-4285F4.svg)](https://drive.google.com/drive/folders/1Md5Zdm16xm3XZliFirXXtlPcTqTEAeWy?usp=drive_link)

Official repository containing the source code, trained checkpoints, statistical evaluation routines, and visualization scripts for **QPI-DeepONet-MAC** (*Quantum Physics-Informed Deep Operator Network with Multiplicative Ansätze Coupling*), benchmarked against the classical **DeepONet** (`ClassicalDeepONet`) on the 1D diffusive heat equation operator learning problem.

---

## 📂 Repository Structure

```text
QPI-DeepONet-MAC/
├── 01.ipynb                                  # Main training pipeline, model definitions, and quantum entropy safeguards
├── Gráficos QPI-DeepONet-MAC30-11-2026.ipynb # Checkpoint loader, statistical analysis (Welch's t-test), and figure generation
└── README.md                                 # Project documentation

# External Storage (Google Drive):
# └── dados_01/                               # Saved checkpoints (.pt), training logs, and test metrics
#     ├── teste_1_model1/                     # Checkpoints for ClassicalDeepONet & QPI-DeepONet-MAC (Ansatz 1)
#     ├── teste_1_model2/                     # Checkpoints for QPI-DeepONet-MAC (Ansatz 2)
#     ├── teste_1_model3/                     # Checkpoints for QPI-DeepONet-MAC (Ansatz 3)
#     └── teste_1_model4/                     # Checkpoints for QPI-DeepONet-MAC (Ansatz 4)
