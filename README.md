> 🇧🇷 [Versão em Português](./README.pt-BR.md)

# Leonardo Mendes

**Undergraduate Student & Researcher at the University of São Paulo (USP), Brazil**  
Driven by curiosity and grounded in research, I turn complex technical problems into practical, revenue-minded software and AI systems.

## 🔬 Research

- **Fluorescence Skin Lesion Image Processing ([IFSC-USP](https://github.com/rindote124/ic-processamento-imagens), Prof. Sebastião Pratavieira — Completed, Sep 2025 – Jul 2026):** Distinguishing melanoma from benign nevi in smartphone fluorescence images (*FLUO-SC* dataset) → built mask-guided preprocessing (2D Tukey windowing + 7 thresholding methods) and extracted morphological, texture (GLCM, 24-neighbor LBP, Shannon entropy), and frequency (`FFT2D`, `FINUFFT`) descriptors → quantified shape and texture distributions across 146 segmented lesions (16 melanoma, 130 benign nevi) alongside 10 non-uniform spectral features.
- **Adversarial & Federated Learning for UAV Cybersecurity ([ICMC-USP](https://github.com/rindote124/ic-vants-seguranca-ml), Prof. Kalinka Castelo Branco — In Progress, Aug 2026 – Present):** Detecting GPS jamming and 3 GPS spoofing variants in UAV telemetry → benchmarking a 5-model Stacking Ensemble and 5 neural architectures (`MLP`, `CNN`, `RNN`, `GRU`, `LSTM`) under white-box `FGSM`/`PGD` attacks across centralized Adversarial Training and 3 Federated Learning algorithms (`FedAvg`, `FedProx`, `SCAFFOLD`). *(Ongoing research — private repo)*

## 🚀 Featured projects

| Project | What it does | Stack | Link |
| :--- | :--- | :--- | :--- |
| **Skin Lesion Feature Extraction** | Preprocessing, 7-method thresholding, and morphological/texture/spectral (`FFT2D`, `FINUFFT`) extraction across 146 *FLUO-SC* fluorescence images. | Python, scikit-image, OpenCV, FINUFFT | [`ic-processamento-imagens`](https://github.com/rindote124/ic-processamento-imagens) |
| **Iterative Equilibrium Solver** | Solves static mechanical & buoyancy equilibrium on discretized meshes (`N` up to 80) via **Jacobi** and **Gauss-Seidel** relaxation (`tol = 1e-6`). | Python, NumPy, Matplotlib | [`mini_projeto.py`](https://github.com/rindote124/estudos-disciplinas/blob/main/programacao-computadores-usp/lista-avaliacao-3/mini_projeto.py) |
| **DLA Fractal & Monte Carlo Suite** | Simulates 2D Brownian **Diffusion-Limited Aggregation** (5,000 particles on a `400×400` grid) and 3D **Monte Carlo** integration up to `10^6` samples. | Python, NumPy, Pandas, Matplotlib | [`lista-avaliacao-2`](https://github.com/rindote124/estudos-disciplinas/tree/main/programacao-computadores-usp/lista-avaliacao-2) |

## 🧠 Problem solving

- **[leetcode](https://github.com/rindote124/leetcode)** — Data Structures & Algorithms monorepo organized by topic with time/space complexity notes and automated progress tracking.
- **[estudos-disciplinas](https://github.com/rindote124/estudos-disciplinas)** — 60 Python implementations from USP coursework covering empirical Big-O benchmarking (`O(n)` vs. `O(n^3)`), animated BFS wavefronts, Velocity Verlet orbital dynamics, graph random walks, and numerical solvers.

## 🛠️ Tech stack

- **Languages:** Python
- **ML/AI:** PyTorch, TensorFlow, Keras, KerasTuner, scikit-learn, scikit-image, OpenCV
- **Data:** NumPy, Pandas, SciPy, FINUFFT, Matplotlib, Seaborn
- **Tools:** Jupyter Notebook, Google Colab, CUDA, Joblib, tqdm

## 📫 Contact

- **LinkedIn:** [linkedin.com/in/leonardo-mendes-a880bb2b6](https://www.linkedin.com/in/leonardo-mendes-a880bb2b6/)
- **Email:** [leomdesmaciel@gmail.com](mailto:leomdesmaciel@gmail.com)
