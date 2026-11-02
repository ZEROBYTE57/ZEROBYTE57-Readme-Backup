<h1 align="center">Hi, I'm Devisetty Lakshmi Srinivas 👋</h1>

<p align="center">
  <b>AI Engineer / Data Scientist</b> · M.Tech CSE (AI &amp; ML), Amrita Vishwa Vidyapeetham (graduating Dec 2026)<br/>
  I build and evaluate deep learning models in Python and PyTorch across <b>computer vision</b>, <b>graph neural networks</b> and <b>NLP</b>.<br/>
  Open to entry-level <b>AI Engineer · Data Scientist</b> roles · Bengaluru, India
</p>

<p align="center">
  <a href="mailto:srinivas57.dev@gmail.com"><img src="https://img.shields.io/badge/Email-srinivas57.dev-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://linkedin.com/in/srinivas57d"><img src="https://img.shields.io/badge/LinkedIn-srinivas57d-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://github.com/ZEROBYTE57"><img src="https://img.shields.io/badge/GitHub-ZEROBYTE57-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <!-- Portfolio (enable once GitHub Pages is live):
  <a href="https://zerobyte57.github.io"><img src="https://img.shields.io/badge/Portfolio-zerobyte57.github.io-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  -->
</p>

---

## 🧑‍🔬 About

- 🎓 Finishing an **M.Tech in CSE (AI &amp; ML)** at Amrita Vishwa Vidyapeetham (2024–2026). B.Tech CSE (AI), Parul Institute of Engineering &amp; Technology (2020–2024).
- 🔭 Dissertation: a benchmark that tests whether GNN explanations point to real disease signal or to scanner artefacts.
- 🧪 I care about evaluation that holds up: patient- and site-level splits, leakage-free pipelines and robustness under domain shift.
- 🔁 How I work: **data → explore → model → evaluate → explain** (attribution with Captum to check the model learned the right signal).

---

## 🚀 Projects

| Title | What it does | Type | Status |
|---|---|---|---|
| [**CXB: Connectome eXplanation Benchmark**](https://github.com/ZEROBYTE57/GNN-in-Medical-Imaging/tree/main/CXB) | M.Tech dissertation. Plants a known connectivity effect into real ABIDE I fMRI connectomes (848 subjects, 19 hospitals) so explanations can be scored against exact ground truth. A train-only scanner shortcut moves up to **46%** of top explanation edges onto scanner regions while test accuracy drops only 0.04–0.06. Proposes **counterfactual site training (CF-Site)**: **+0.15 AUPRC** disease recovery over plain training, matching the best ComBat variant without harmonising new-site data. | Research | 🚧 In progress |
| [**SMOTE-MVDCNN**](https://github.com/ZEROBYTE57/SMOTE-MVDCNN) | 2.24M-parameter multi-view (CC + MLO) CNN for benign/malignant mammogram classification on CBIS-DDSM, with patient-level splits. A SMOTE-based view-completion method grows complete four-view cases from 105 to 1,223. Best tier: **84.02% accuracy, 92.86% recall, 85.25% F1, 93.24% AUC**. | Research (thesis) | ✅ Completed |
| [**LLM Response Preference Prediction**](https://github.com/ZEROBYTE57/LLM-Classfication-Finetuning) | Kaggle Chatbot Arena: predict which of two LLM answers a human preferred (A / B / tie, log loss) on 57K battles across 64 LLMs. EDA of per-model win/loss/tie rates, a pipeline bug that broke Kaggle scoring found and fixed, and a validated baseline. Now adding TF-IDF text features, then transformer fine-tuning. | Kaggle | 🚧 In progress |
| [**Road Object Detection (YOLOv3)**](https://github.com/ZEROBYTE57/intelunnati_INTEL-Trio) | YOLOv3 / Darknet-53 implemented in PyTorch (config parser, weight loader, detection layers) with hand-written post-processing (box decoding, IoU, thresholding, NMS). Inference on Indian Driving Dataset images benchmarked against OpenCV DNN. Intel Unnati Industrial Training. | Industrial training | ✅ Completed |

<details>
<summary><b>Earlier GNN explorations</b> (in <a href="https://github.com/ZEROBYTE57/GNN-in-Medical-Imaging">GNN-in-Medical-Imaging</a>)</summary>

- **MLFGNN:** centre-aware population graph for head-and-neck cancer survival (TCIA)
- **AD-PopGraph:** leakage-free population graph protocol for Alzheimer's disease (ADNI)
- **Retinal-GNN:** robustness benchmark for graph-based retinal vessel segmentation
- **HNC GNN:** earlier head-and-neck cancer pipeline

</details>

---

## 🛠️ Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
      <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C"/>
      <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
      <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash"/>
      <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL"/>
    </td>
  </tr>
  <tr>
    <td><b>Deep learning</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
      <img src="https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square" alt="PyTorch Geometric"/>
      <img src="https://img.shields.io/badge/Hugging_Face_Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face Transformers"/>
      <img src="https://img.shields.io/badge/Captum-812CE5?style=flat-square" alt="Captum"/>
      <img src="https://img.shields.io/badge/YOLOv3_/_Darknet-00A3A3?style=flat-square" alt="YOLOv3 / Darknet"/>
    </td>
  </tr>
  <tr>
    <td><b>Machine learning</b></td>
    <td>
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
      <img src="https://img.shields.io/badge/statsmodels-4051B5?style=flat-square" alt="statsmodels"/>
      <img src="https://img.shields.io/badge/scikit--survival-2E7D32?style=flat-square" alt="scikit-survival"/>
      <img src="https://img.shields.io/badge/lifelines-6A1B9A?style=flat-square" alt="lifelines"/>
    </td>
  </tr>
  <tr>
    <td><b>Data &amp; visualization</b></td>
    <td>
      <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas"/>
      <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
      <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy"/>
      <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib"/>
      <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn"/>
    </td>
  </tr>
  <tr>
    <td><b>Imaging &amp; neuroimaging</b></td>
    <td>
      <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
      <img src="https://img.shields.io/badge/nilearn-E36209?style=flat-square" alt="nilearn"/>
      <img src="https://img.shields.io/badge/scikit--image-E8590C?style=flat-square" alt="scikit-image"/>
      <img src="https://img.shields.io/badge/pydicom-0B7285?style=flat-square" alt="pydicom"/>
      <img src="https://img.shields.io/badge/PyRadiomics-495057?style=flat-square" alt="PyRadiomics"/>
      <img src="https://img.shields.io/badge/SimpleITK-1864AB?style=flat-square" alt="SimpleITK"/>
    </td>
  </tr>
  <tr>
    <td><b>Databases &amp; tools</b></td>
    <td>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
      <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter"/>
      <img src="https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white" alt="Google Colab"/>
      <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle"/>
      <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest"/>
      <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
    </td>
  </tr>
</table>

---

## 🧭 Areas I've worked in

- 🕸️ **Graph neural networks:** brain connectome graphs, patient population graphs (GCN, BrainNetCNN, GAT, GIN, graph transformers)
- 🔍 **Explainable AI:** saliency, Integrated Gradients and GNNExplainer-style masks; testing whether explanations find real signal or shortcuts
- 🧠 **Neuroimaging:** ABIDE I fMRI connectomes, multi-site harmonisation (ComBat), leave-site-out evaluation
- 🩻 **Medical imaging:** mammography (CBIS-DDSM), CLAHE enhancement, survival analysis
- ⚖️ **Imbalanced learning:** SMOTE view completion, hybrid class balancing
- 🚗 **Computer vision:** YOLOv3 object detection on Indian road scenes
- 💬 **NLP / LLMs:** human-preference prediction, pairwise text classification, transformer fine-tuning
- 💻 **Software foundations:** data structures &amp; algorithms, OOP, operating systems; client web development (HTML, CSS, JavaScript, WordPress)

---

## 🏆 Achievements &amp; certifications

- 🥇 **TCS CodeVita Season 11:** global rank 4,774
- 📜 Intermediate Deep Learning with PyTorch (DataCamp) · Power Platform Fundamentals (Microsoft) · Crash Course on Python (Google)

---

## 📚 Notes &amp; resources

**Course notes &amp; coursework**
- [Deep Learning notes: Intermediate Deep Learning with PyTorch](https://github.com/ZEROBYTE57/Deep-Learning/blob/main/Intermediate-Deep-Learning-With-Pytorch.md)
- [Advanced Algorithmic Design assignments (Java)](https://github.com/ZEROBYTE57/Advanced-Algorithemic-Design-24AM601)

**Reports &amp; presentations**
- [CXB result tables](https://github.com/ZEROBYTE57/GNN-in-Medical-Imaging/blob/main/CXB/docs/results.md)
- [SMOTE-MVDCNN thesis (PDF)](https://github.com/ZEROBYTE57/SMOTE-MVDCNN/blob/main/SMOTE_Enhanced_Multi_View_Deep_Convolutional_Neural_Network_for_Mammogram_Classification_Done.pdf) and [Phase-1 presentation](https://github.com/ZEROBYTE57/SMOTE-MVDCNN/blob/main/SMOTE%2BMVDCNN_Phase_1.pptx)
- [Road object detection project report](https://github.com/ZEROBYTE57/intelunnati_INTEL-Trio/blob/main/docs/Project%20Report.docx)

---

## 🌐 Beyond research

- 🐧 **Linux &amp; the terminal:** my main dev environment; I automate routine work with Bash
- 🎮 **Game development:** game loops, mechanics, engines and game AI
- 🧩 **Competitive programming:** data structures and algorithm design
- 🎮 **404 Realm:** a community for developers, gamers and tech people

<p align="center"><i>Email is the fastest way to reach me: <a href="mailto:srinivas57.dev@gmail.com">srinivas57.dev@gmail.com</a></i></p>
