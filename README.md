<h1 align="center">Hi, I'm Devisetty Lakshmi Srinivas 👋</h1>

<p align="center">
  <b>AI/ML Engineer · Data Scientist</b> · M.Tech CSE (AI &amp; ML), Amrita Vishwa Vidyapeetham (2026)<br/>
  I build, train and evaluate deep learning models in Python and PyTorch across <b>computer vision</b>, <b>graph neural networks</b> and <b>NLP</b>, with a focus on evaluation that holds up.<br/>
  Open to entry-level <b>AI/ML Engineer · Data Scientist · Software Engineer</b> roles · Bengaluru, India
</p>

<p align="center">
  <a href="https://zerobyte57.github.io"><img src="https://img.shields.io/badge/Portfolio-zerobyte57.github.io-222222?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/srinivas57d"><img src="https://img.shields.io/badge/LinkedIn-srinivas57d-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:srinivas57.dev@gmail.com"><img src="https://img.shields.io/badge/Email-srinivas57.dev-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://zerobyte57.github.io/blog/"><img src="https://img.shields.io/badge/Blog-9_articles-5C2D91?style=for-the-badge&logo=markdown&logoColor=white" alt="Blog"/></a>
  <a href="https://zerobyte57.github.io/Devisetty_Lakshmi_Srinivas_M.Tech.pdf"><img src="https://img.shields.io/badge/Resume-PDF-2E7D32?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume"/></a>
</p>

---

## 🧑‍🔬 About

- 🎓 Graduated with an **M.Tech in CSE (AI &amp; ML)** from Amrita Vishwa Vidyapeetham (2024–2026). B.Tech CSE (AI), Parul Institute of Engineering &amp; Technology (2020–2024).
- 🔭 Dissertation: **CXB**, a ground-truth benchmark that tests whether graph neural network explanations find the true signal or a spurious shortcut under domain shift.
- 🧪 I care about evaluation that holds up: leakage-free splits, leave-one-domain-out cross-validation, ablations and significance testing.
- 🛠️ I implement models from the paper up: GCN, graph Transformers and attribution methods written from scratch in PyTorch, with unit tests and reproducible pipelines.

## 🔨 Currently building

- **LLM response preference classifier** (Kaggle Chatbot Arena): GPU XGBoost on 69 engineered features reaches **1.022** cross-validated log loss (class prior 1.097), beating a fine-tuned DeBERTa-v3 baseline; QLoRA fine-tuning next.
- Next: a **placement and job prep tracker** and **InterviewLab**, a mock-interview platform.

---

## 🚀 Projects

| Project | What it does | Type | Status |
|---|---|---|---|
| [**CXB: Explainable GNN Benchmark under Shortcut Learning**](https://github.com/ZEROBYTE57/GNN-in-Medical-Imaging) | Injects a known signal into 848 real-world graphs (116 nodes each) from 19 data sources so feature-attribution methods can be scored against the exact answer. Shows that accuracy hides shortcut learning: a spurious source-specific signal takes up to **0.43** more of the top-attributed edges while out-of-distribution accuracy falls only 0.03–0.07. Counterfactual data augmentation (CF-Site) gives **+0.15 AUPRC** over standard training. GCN, BrainGNN, graph Transformer and Integrated Gradients implemented from scratch in PyTorch; leave-one-domain-out CV, bootstrap CIs, Holm-corrected tests. | M.Tech dissertation | ✅ Completed |
| [**Multi-View CNN with SMOTE-Based Missing-View Synthesis**](https://github.com/ZEROBYTE57/SMOTE-MVDCNN) | 2.24M-parameter four-branch CNN with late feature fusion for binary image classification on incomplete, class-imbalanced multi-view data (CBIS-DDSM, 1,566 cases). SMOTE-based view synthesis grows complete four-view samples from 105 to 1,223. **84.02% accuracy, 92.86% recall, 85.25% F1, 93.24% ROC-AUC.** | M.Tech thesis | ✅ Completed |
| [**LLM Response Preference Prediction**](https://github.com/ZEROBYTE57/LLM-Classfication-Finetuning) | Kaggle Chatbot Arena: predict which of two LLM answers a human preferred (A / B / tie, log loss) on 57K battles across 64 LLMs. EDA of per-model win rates and a Kaggle scoring bug fixed; 69 engineered features (length, refusals, structure) with GPU XGBoost reach **1.022 log loss** vs 1.097 for the class prior under prompt-grouped 5-fold CV, beating a fine-tuned DeBERTa-v3 baseline on the same fold (1.018 vs 1.078). | Kaggle | 🚧 In progress |
| [**Evidence-Grounded Decision-Support Assistants**](https://github.com/ZEROBYTE57/workelate-renewal) | WorkElate hireathon at Paytm, Bengaluru, solved solo: plain-Python assistants that answer urgent operations questions (are the 12 buses booked? which gate for Mira's shuttle?) from conflicting emails, contracts and logins, citing the record behind each claim. **20/20 on the official checker** for both problems at 1,000 and 10,000 employees; indexing cut a 10,000-employee run from 211.65 s to 0.54 s. [Demo](https://zerobyte57.github.io/workelate-renewal/) | Hireathon | ✅ Completed |
| [**Road Object Detection (YOLOv3)**](https://github.com/ZEROBYTE57/intelunnati_INTEL-Trio) | YOLOv3 / Darknet-53 object-detection CNN in PyTorch: config parser, pre-trained weight loader, multi-scale detection layers and post-processing (box decoding, IoU, NMS). Inference on Indian Driving Dataset images timed against OpenCV's DNN module. | Intel Unnati industrial training | ✅ Completed |
| [**Portfolio website and blog**](https://github.com/ZEROBYTE57/ZEROBYTE57.github.io) | Responsive site and technical blog with a Python static-site build and offline support. CI/CD with 4 GitHub Actions workflows: builds, Playwright browser tests, link checks and scheduled data refreshes from REST and GraphQL APIs. | Web | ✅ Live |

<details>
<summary><b>Earlier GNN explorations</b> (in <a href="https://github.com/ZEROBYTE57/GNN-in-Medical-Imaging">GNN-in-Medical-Imaging</a>)</summary>

- **MLFGNN:** centre-aware population graph for survival prediction
- **HNC GNN:** population-graph pipeline with GCN and GAT (PyTorch Geometric)
- **AD-PopGraph:** leakage-free population-graph protocol
- **Retinal-GNN:** robustness benchmark for graph-based segmentation

</details>

---

## 🛠️ Tech stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
      <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
      <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C"/>
      <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java"/>
      <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL"/>
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
      <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash"/>
    </td>
  </tr>
  <tr>
    <td><b>Deep learning &amp; vision</b></td>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
      <img src="https://img.shields.io/badge/PyTorch_Geometric-3C2179?style=flat-square" alt="PyTorch Geometric"/>
      <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
      <img src="https://img.shields.io/badge/Albumentations-CC0000?style=flat-square" alt="Albumentations"/>
      <img src="https://img.shields.io/badge/scikit--image-E8590C?style=flat-square" alt="scikit-image"/>
      <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
    </td>
  </tr>
  <tr>
    <td><b>Machine learning &amp; data</b></td>
    <td>
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
      <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas"/>
      <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
      <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy"/>
      <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib"/>
      <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn"/>
    </td>
  </tr>
  <tr>
    <td><b>Engineering &amp; tools</b></td>
    <td>
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
      <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest"/>
      <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"/>
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
      <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter"/>
      <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle"/>
      <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
    </td>
  </tr>
</table>

---

## 🧭 Areas I've worked in

- 🕸️ **Graph neural networks:** GCN, BrainGNN, BrainNetCNN, graph Transformers; population graphs (GCN, GAT)
- 🔍 **Explainable AI:** saliency, Integrated Gradients, GNNExplainer-style masks; testing whether explanations find the true signal or a shortcut
- 🌐 **Robustness:** shortcut learning, domain shift, batch-effect correction (ComBat), leave-one-domain-out evaluation
- 🖼️ **Computer vision:** multi-view CNNs, object detection (YOLOv3), image preprocessing (CLAHE) and augmentation
- ⚖️ **Imbalanced and incomplete data:** SMOTE-based synthesis, hybrid class balancing
- 💬 **NLP / LLMs:** pairwise text classification, human-preference prediction
- 💻 **Software foundations:** data structures &amp; algorithms, OOP, operating systems, DBMS; web development (HTML, CSS, JavaScript)

---

## 🏆 Achievements &amp; certifications

- 🏁 **WorkElate Hireathon at Paytm, Bengaluru (2026):** solved both problems, 20/20 on each ([code](https://github.com/ZEROBYTE57/workelate-renewal))
- 🥇 **TCS CodeVita Season 11:** global rank 4,774
- ✍️ **Technical blog:** 9 articles on ML evaluation, running LLMs locally and Linux ([zerobyte57.github.io/blog](https://zerobyte57.github.io/blog/))
- 📜 Intermediate Deep Learning with PyTorch (DataCamp) · Crash Course on Python (Google) · Power Platform Fundamentals (Microsoft)

---

## 📚 Notes &amp; resources

- [CXB result tables](https://github.com/ZEROBYTE57/GNN-in-Medical-Imaging/blob/main/CXB/docs/results.md)
- [Multi-view CNN thesis (PDF)](https://github.com/ZEROBYTE57/SMOTE-MVDCNN/blob/main/SMOTE_Enhanced_Multi_View_Deep_Convolutional_Neural_Network_for_Mammogram_Classification_Done.pdf) and [Phase-1 presentation](https://github.com/ZEROBYTE57/SMOTE-MVDCNN/blob/main/SMOTE%2BMVDCNN_Phase_1.pptx)
- [Road object detection project report](https://github.com/ZEROBYTE57/intelunnati_INTEL-Trio/blob/main/docs/Project%20Report.docx)
- [Deep Learning notes: Intermediate Deep Learning with PyTorch](https://github.com/ZEROBYTE57/Deep-Learning/blob/main/Intermediate-Deep-Learning-With-Pytorch.md)
- [Advanced Algorithmic Design assignments (Java)](https://github.com/ZEROBYTE57/Advanced-Algorithemic-Design-24AM601)

---

## 🌐 Beyond work

- 🐧 **Linux &amp; the terminal:** my main dev environment; I automate routine work with Bash
- 🎮 **Game development:** game loops, mechanics, engines and game AI
- 🧩 **Competitive programming:** data structures and algorithm design
- 🎮 **404 Realm:** a community for developers, gamers and tech people
