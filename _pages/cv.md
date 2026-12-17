---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

📄 [Download my CV (PDF)](/files/Resume_WZ.pdf)

Education
======
* **Ph.D., Biomedical and Health Informatics**, University of Washington, Seattle, WA, 09/2023 – 06/2027 (expected)
  * Thesis: Understanding Glioblastoma Heterogeneity through Spatial Transcriptomics
  * Advisors: C. Dirk Keene, M.D., Ph.D.; Jimmy Phuong, MPH, Ph.D.
* **M.S., Data Science**, George Washington University, Washington, DC, 2019 – 2021
* **B.S., Statistics** (minors: Chemistry, Religious Studies), University of Pittsburgh, Pittsburgh, PA, 2015 – 2019

Research Experience
======
* **Graduate Researcher**, UW BioRepository and Integrated Neuropathology (BRaIN) Lab, Department of Laboratory Medicine and Pathology, University of Washington, 03/2024 – Present
  * Built **STCCP**, a modular Python/R pipeline for CosMx SMI spatial transcriptomics (6K Discovery Panel), applied to 2.56 million cells from 12 glioblastoma donors across tumor bulk, infiltrating edge, and contralateral uninvolved brain (36 samples).
  * Benchmarked 3 LLMs (GPT-4.1, GPT-6.1, Claude Opus 5.5) against topic modeling and a neuropathologist for cell-type annotation in 38 glioblastoma samples; top LLMs reached 77–80% lineage accuracy on 44 reference cell types and matched the expert on 21 of 22 de novo clusters (95%), vs. 59% for topic models.
  * Implemented semi-supervised cell typing against the GBMap-extended reference (InsituType), and characterized 10 novel populations by marker genes, inferred copy number, and spatial context.
  * Integrated spatially aware differential expression (smiDE), spatial co-localization (Squidpy), cell-cell communication (LIANA+), and copy number inference (InsituCNV) to map the tumor microenvironment.
  * Accelerated normalization and Harmony batch correction 48× with GPUs (RAPIDS-singlecell, ScaleSC); the full dataset runs end to end in about 3.5 days on HPC.

* **Post-Baccalaureate IRTA Research Fellow**, National Center for Advancing Translational Sciences (NCATS), NIH, Rockville, MD, 12/2021 – 09/2023
  * Supervisor: Ewy Mathé, Ph.D.
  * Developed a novel hierarchical Bayesian model using assay meta-information as priors to predict toxicity across 50 Tox21 assays × 12,598 compounds (balanced accuracy 77.9%, AUC-ROC 0.84; AMIA 2023).
  * Built and deployed a PAMPA-BBB classifier on the public [ADME@NCATS](https://opendata.ncats.nih.gov/adme) platform (RDKit descriptors + molecular graphs; 1,958 compounds; AUC-ROC ~0.90); co-first author (*Frontiers in Pharmacology*, 2023).
  * Automated ADME modeling workflows to improve drug-property prediction and compound prioritization.
  * Built machine learning pipelines (logistic regression, random forest, XGBoost) to predict COVID-19 severity from pre-COVID metabolomic and clinical data.
  * Contributed to R-package validation and reproducibility testing; presented results to cross-functional AI/ML and translational science teams.

* **Graduate Data Science Summer Intern**, Informatics Core, NCATS, NIH, 06/2021 – 08/2021
  * Implemented a naïve Bayes classifier with kernel density estimation to predict bioassay activity outcomes, with distribution-distance metrics in Python to assess model stability.

Skills
======
* **Machine Learning & AI:** large language models, topic modeling, hierarchical Bayesian models, random forest, XGBoost, logistic regression, PyTorch, scikit-learn
* **Computational Toxicology & Cheminformatics:** Tox21 toxicity prediction, QSAR, RDKit descriptors, molecular graphs, ADME and blood-brain-barrier modeling
* **Omics & Multi-Modal Integration:** CosMx SMI, scRNA-seq, metabolomics, Scanpy, Seurat, Harmony, InsituType, Squidpy, LIANA+, InsituCNV, smiDE, GSEA, WGCNA
* **Programming & Computing:** Python, R, SQL, Linux/CLI, APIs, HPC, GPU (RAPIDS), Git, Docker
* **Visualization:** ggplot2, matplotlib, Vega-Lite, Tableau

Publications
======
\*Equal contribution

1. Kato, R.\*, **Zeng, W.**\*, Siramshetty, V. B., Williams, J., Kabir, M., Hagen, N., Padilha, E. C., Wang, A. Q., Mathé, E. A., Xu, X., & Shah, P. (2023). Development and validation of PAMPA-BBB QSAR model to predict brain penetration potential of novel drug candidates. *Frontiers in Pharmacology*, 14, 1291246. [doi](https://doi.org/10.3389/fphar.2023.1291246)
2. **Zeng, W.**, Yadaw, A., Sanjak, J., Nguyen, D.-T., Huang, R., & Mathé, E. Predicting chemical toxicity by applying a hierarchical Bayesian approach with priors to the Tox21 assay data. Manuscript in preparation.
3. Chen, F., Li, L. X., Chung, R., **Zeng, W.**, Jeon, Y., Hu, Y., & Zaslavsky, O. (2026). Bridging the cognitive gap: Co-designing and evaluating a voice-enabled community chatbot for older adults. *AMIA Annual Symposium*. [doi](https://doi.org/10.48550/arXiv.2603.11303)
4. Li, L. X., Chung, R., Chen, F., **Zeng, W.**, Jeon, Y., & Zaslavsky, O. (2025). Learning from elders: Making an LLM-powered chatbot for retirement communities more accessible through user-centered design. *arXiv*. [doi](https://doi.org/10.48550/arXiv.2504.08985)

Presentations
======
1. "LLMs, Topic Modeling & Human Experts: Cell Annotations in Glioblastoma," Lightning Talk, Breaking Barriers in Neuroscience Summit, Seattle, WA, November 2026
2. "STCCP: A Modular, Scalable Pipeline for Single-Cell Spatial Transcriptomic Profiling of the Glioblastoma Tumor Microenvironment," Poster, AMP 2026 Annual Meeting, Seattle, WA, November 2026 (also session co-moderator)
3. "Computational Pipeline for Glioblastoma (GBM) Spatial Transcriptomics Data Analysis," Poster, IMDS Symposium, Seattle, WA, June 2026; ITHS Expo Symposium, Seattle, WA, May 2026
4. "Reveal Glioblastoma Heterogeneity through Spatial Transcriptomics," ITHS Three Minute Thesis (3MT) Competition, Bozeman, MT, October 2025
5. "An Ontology-Guided Analysis to Unveil Disparities of Social History Documentation in Discharge Notes," Poster, AMIA Annual Symposium, San Francisco, CA, November 2024
6. "Predicting Chemical Toxicity Using a Hierarchical Bayesian Approach with Tox21 Assay Data," Poster, AMIA Informatics Summit, March 2023; NCATS Informatics Retreat, October 2022
7. "Predicting COVID-19 Severity Levels Using Pre-COVID Metabolomic and Clinical Data," Poster, NIH Postbac Poster Day, Bethesda, MD, April 2022

Fellowships & Awards
======
1. ITHS TL1 Translational Research Fellowship (NIH-funded), 2025 – 2026
2. Breaking Barriers in Neuroscience Summit Student Travel Award ($1,000), 11/2026
3. ITHS Orca Tank Competition, First Place ("Using Placental Blood to Test for Neonatal Sepsis"), 05/2026
4. NCATS Post-Baccalaureate Poster Day, Outstanding Poster Award, 04/2022
5. NIH Post-Baccalaureate Intramural Research Training Award (IRTA), 2021 – 2022

Teaching
======
* **Teaching Assistant**, NCATS Coding Camp, 06/2022 – 09/2022
  * Guided trainees building deep learning and image-processing models on robotic-automation chemical images.
* **Graduate Teaching Assistant**, George Washington University, 09/2020 – 05/2021
  * Supported graduate students in SQL/NoSQL data management and time-series modeling.

Service & Leadership
======
* **Graduate Admissions Committee Member**, UW Biomedical and Health Informatics Program, 2026 – 2027
  * Review ~130 Ph.D. and M.S. applications with faculty and interview prospective Ph.D. students.
* **Committee Member**, NCATS Data Science Training Working Group, 11/2022 – 09/2023
  * Organized information sessions and workshops for colleagues adopting data science in their research.
