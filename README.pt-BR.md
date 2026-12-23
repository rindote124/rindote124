> 🇺🇸 [English Version](./README.md)

# Leonardo Mendes

**Estudante de Graduação e Pesquisador na Universidade de São Paulo (USP), Brasil**  
Movido por curiosidade e base científica, transformo problemas técnicos complexos em software e sistemas de IA práticos, orientados a resultado de negócio.

## 🔬 Pesquisa (Iniciação Científica)

- **Processamento de Imagens de Fluorescência em Lesões Cutâneas ([IFSC-USP](https://github.com/rindote124/ic-processamento-imagens), Prof. Sebastião Pratavieira — Concluída, Set 2025 – Jul 2026):** Diferenciação entre melanoma e nevos benignos em imagens de fluorescência via smartphone (dataset *FLUO-SC*) → pré-processamento guiado por máscara (janelamento de Tukey 2D + 7 métodos de limiarização) e extração de descritores morfológicos, de textura (GLCM, LBP de 24 vizinhos, entropia de Shannon) e frequência (`FFT2D`, `FINUFFT`) → quantificação das distribuições em 146 lesões segmentadas (16 melanomas e 130 nevos benignos) e 10 descritores espectrais não uniformes.
- **Aprendizado Adversarial e Federado para Segurança de VANTs ([ICMC-USP](https://github.com/rindote124/ic-vants-seguranca-ml), Profa. Kalinka Castelo Branco — Em andamento, Ago 2026 – Presente):** Detecção de GPS jamming e 3 variantes de GPS spoofing em telemetria de VANTs → avaliação de Stacking Ensemble (5 modelos) e 5 arquiteturas neurais (`MLP`, `CNN`, `RNN`, `GRU`, `LSTM`) sob ataques white-box `FGSM`/`PGD`, combinando Adversarial Training centralizado e 3 algoritmos de Aprendizado Federado (`FedAvg`, `FedProx`, `SCAFFOLD`). *(Pesquisa em andamento — repositório privado)*

## 🚀 Projetos em destaque

| Projeto | O que faz | Stack | Link |
| :--- | :--- | :--- | :--- |
| **Skin Lesion Feature Extraction** | Pré-processamento, 7 métodos de limiarização e extração morfológica/textura/espectral (`FFT2D`, `FINUFFT`) em 146 imagens de fluorescência (*FLUO-SC*). | Python, scikit-image, OpenCV, FINUFFT | [`ic-processamento-imagens`](https://github.com/rindote124/ic-processamento-imagens) |
| **Iterative Equilibrium Solver** | Resolve equilíbrio estático mecânico e de empuxo em malhas discretizadas (`N` até 80) via relaxação iterativa de **Jacobi** e **Gauss-Seidel** (`tol = 1e-6`). | Python, NumPy, Matplotlib | [`mini_projeto.py`](https://github.com/rindote124/estudos-disciplinas/blob/main/programacao-computadores-usp/lista-avaliacao-3/mini_projeto.py) |
| **DLA Fractal & Monte Carlo Suite** | Simula **Agregação Limitada por Difusão (DLA)** 2D (5.000 partículas em grade `400×400`) e integração de **Monte Carlo** 3D com até `10^6` amostras. | Python, NumPy, Pandas, Matplotlib | [`lista-avaliacao-2`](https://github.com/rindote124/estudos-disciplinas/tree/main/programacao-computadores-usp/lista-avaliacao-2) |

## 🧠 Resolução de problemas

- **[leetcode](https://github.com/rindote124/leetcode)** — Monorepo de Estruturas de Dados e Algoritmos organizado por tema, com notas de complexidade de tempo/espaço e atualização automática de progresso.
- **[estudos-disciplinas](https://github.com/rindote124/estudos-disciplinas)** — 60 implementações em Python de disciplinas da USP cobrindo benchmark empírico de Big-O (`O(n)` vs. `O(n^3)`), BFS animado, dinâmica orbital via Velocity Verlet, caminhadas aleatórias em grafos e métodos numéricos.

## 🛠️ Tech stack

- **Languages:** Python
- **ML/AI:** PyTorch, TensorFlow, Keras, KerasTuner, scikit-learn, scikit-image, OpenCV
- **Data:** NumPy, Pandas, SciPy, FINUFFT, Matplotlib, Seaborn
- **Tools:** Jupyter Notebook, Google Colab, CUDA, Joblib, tqdm

## 📫 Contato

- **LinkedIn:** [linkedin.com/in/leonardo-mendes-a880bb2b6](https://www.linkedin.com/in/leonardo-mendes-a880bb2b6/)
- **E-mail:** [leomdesmaciel@gmail.com](mailto:leomdesmaciel@gmail.com)
