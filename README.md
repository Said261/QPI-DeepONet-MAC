<div align="center">

# ⚛️ QPI-DeepONet-MAC
### Scalable and Stable Hybrid Classical-Quantum Physics-Informed Deep Operator Networks

[![arXiv](https://img.shields.io/badge/arXiv-2026-b31b1b.svg)](https://arxiv.org/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C.svg?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![PennyLane](https://img.shields.io/badge/PennyLane-0.35%2B-00b894.svg)](https://pennylane.ai/)
[![Checkpoints](https://img.shields.io/badge/Checkpoints-Google%20Drive-4285F4.svg?logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1Md5Zdm16xm3XZliFirXXtlPcTqTEAeWy?usp=drive_link)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](#-license--copyright)

*Official repository containing the source code, trained checkpoints, statistical evaluation routines, and visualization scripts for **QPI-DeepONet-MAC** (Quantum Physics-Informed Deep Operator Network with Multiplicative Ansätze Coupling), benchmarked against the classical **DeepONet** (`ClassicalDeepONet`) on the 1D diffusive heat equation operator learning problem.*

</div>

---

## 📂 Repository Structure & Contents

<div align="center">

| Artifact | Location | Role & Description | Status |
| :--- | :--- | :--- | :---: |
| **Training Pipeline** | [`01.ipynb`](01.ipynb) | Defines `ClassicalDeepONet` and `QPINNDeepONetMAC`, analytical Fourier data generator, PDE residuals via autodiff, quantum entropy safeguards, and checkpoint serialization into `dados_01/`. | ✅ |
| **Analysis & Figures** | [`Gráficos QPI-DeepONet-MAC30-11-2026.ipynb`](Gráficos%20QPI-DeepONet-MAC30-11-2026.ipynb) | Loads trained checkpoints across seeds from `dados_01/`, computes summary statistics (mean, std, relative $L^2$ error, Welch's $t$-tests), and generates publication figures (`Plot1`–`Plot3`). | ✅ |
| **Checkpoints & Logs** | [`dados_01/` (Google Drive)](https://drive.google.com/drive/folders/1Md5Zdm16xm3XZliFirXXtlPcTqTEAeWy?usp=drive_link) | External storage containing `.pt` state dicts, loss trajectories, gradient norms, quantum coherence/entropy logs, and out-of-sample predictions (`teste_1_model1`–`4`). | ☁️ |
| **Documentation** | [`README.md`](README.md) | Complete mathematical formulation, circuit topologies, experimental protocol, and citation guidelines. | ✅ |

</div>

```text
QPI-DeepONet-MAC/
├── 01.ipynb                                  # Main training pipeline & quantum entropy safeguards
├── Gráficos QPI-DeepONet-MAC30-11-2026.ipynb # Checkpoint loader, Welch's t-tests & figure generation
└── README.md                                 # Project documentation

# External Storage (Google Drive):
# └── dados_01/                               # Serialized PyTorch checkpoints & metrics
#     ├── teste_1_model1/                     # ClassicalDeepONet & QPI-DeepONet-MAC (Ansatz 1)
#     ├── teste_1_model2/                     # QPI-DeepONet-MAC (Ansatz 2)
#     ├── teste_1_model3/                     # QPI-DeepONet-MAC (Ansatz 3)
#     └── teste_1_model4/                     # QPI-DeepONet-MAC (Ansatz 4)
