# NLP-Based Communication Intelligence for Doctor–Patient Conversations

**Research Project | Team 10**

## Overview

This project uses natural language processing (NLP) to investigate physician intent, SOAP (Subjective, Objective, Assessment, and Plan) trajectories, question patterns, speaker participation, and conversational transitions in doctor–patient transcripts. The supervised task is multi-label physician-intent classification. The analysis describes observable communication patterns rather than assessing clinical competence or patient outcomes.

## 1. Software requirements

The final reproducibility cell (Section 17.3) records the following environment:

| Component | Recorded version |
|---|---|
| Python | 3.14.8 |
| NumPy | 2.5.3 |
| pandas | 3.0.6 |
| Matplotlib | 3.11.2 |
| scikit-learn | 1.9.1 |
| ipykernel | 7.4.0 |
| nbconvert | 7.17.2 |

The original analysis was executed on Windows using Jupyter Notebook within Visual Studio Code. Install Python 3.14.8, then open a terminal in the project directory and run:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install numpy==2.5.3 pandas==3.0.6 matplotlib==3.11.2 scikit-learn==1.9.1 ipykernel==7.4.0 nbconvert==7.17.2
```

Select the `.venv` Python interpreter as the notebook kernel in VS Code. The versions above are those recorded by the notebook; installation and compatibility have not been independently retested.

## 2. Source datasets and access instructions

Both source datasets are publicly available and are **not redistributed in this repository**. Download them directly from their original sources and follow the respective usage and citation terms.

### 2.1 ACI-Bench corpus (Yim et al., 2023)

Provides doctor–patient dialogue transcripts and associated clinical documentation.

- [Download the corpus ZIP from Figshare](https://figshare.com/articles/dataset/aci-bench-corpus_zip/22494601)
- [Original GitHub repository](https://github.com/wyim/aci-bench)
- [Research paper](https://doi.org/10.1038/s41597-023-02487-3)

Download and extract the corpus ZIP into the project directory. Ensure that the extracted folder is named `aci-bench-corpus` and that the `challenge_data` directory is immediately inside it.

### 2.2 Physician-Intent Annotations (Röhr et al., 2026)

Provides annotated physician-intent and SOAP-section records used in the supervised classification and communication analyses.

- [Original GitHub repository](https://github.com/DATEXIS/medical-intent-classification)
- [Research paper](https://doi.org/10.3233/FAIA251359)

Open the original GitHub repository, select **Code → Download ZIP**, and extract it into the project directory. Ensure that the folder is named `medical-intent-classification-main` and that the annotation JSON file is located in its `data` subdirectory.

## 3. Expected local directory structure

```text
project-root/
├── README.md
├── doctor-patient-workbook.ipynb
├── aci-bench-corpus/
│   └── challenge_data/
│       ├── train.csv
│       ├── valid.csv
│       ├── clinicalnlp_taskB_test1.csv
│       ├── clinicalnlp_taskC_test2.csv
│       └── clef_taskC_test3.csv
└── medical-intent-classification-main/
    └── data/
        └── aci_bench_intent_annotated.json
```

The tree lists the six source files checked in the notebook's final reproducibility cell. Other files from the original downloads may also be present. Avoid extra nested folders. The notebook resolves both dataset directories relative to its current working directory (`Path.cwd()`).

Do not commit the downloaded source datasets to GitHub. The following entries can be added to `.gitignore`:

```gitignore
aci-bench-corpus/
medical-intent-classification-main/
.venv/
.ipynb_checkpoints/
```

## 4. Notebook execution order

1. Open the project root in VS Code.
2. Open `doctor-patient-workbook.ipynb` and select the configured Python kernel.
3. Restart the kernel and select **Run All**, or execute every code cell sequentially from top to bottom.
4. Confirm that the environment and dataset verification cells locate both dataset folders.
5. Follow the notebook sections in this order:

| Section | Workflow |
|---|---|
| 1–2 | Introduction, environment verification, research questions and objectives |
| 3–4 | Data acquisition, dataset structure and data audit |
| 5–6 | Data cleaning, validation and exploratory data analysis |
| 7–8 | Modeling dataset preparation and encounter-disjoint data splitting |
| 9 | Multi-label target encoding and text feature engineering |
| 10–11 | Baseline and comparative multi-label classification experiments |
| 12–13 | Encounter-grouped cross-validation and model optimization |
| 14 | Final held-out model evaluation |
| 15 | Doctor–patient communication structure analysis |
| 16 | Integrated results and research interpretation |
| 17 | Conclusions, limitations and final reproducibility verification |

Do not skip or reorder cells, because later sections depend on variables and fitted models created earlier. The held-out test partition must not be used for model or threshold selection.

## 5. Expected reproducibility results

The notebook reports 5,292 annotated records across 207 encounters and 20 physician-intent categories.

| Partition | Records | Encounters |
|---|---:|---:|
| Training | 3,592 | 144 |
| Development | 821 | 31 |
| Test | 879 | 32 |

The final model uses word-level TF-IDF (unigrams and bigrams), a One-vs-Rest Linear SVM, C = 1.0, a global decision threshold of -0.30, and 13,819 vocabulary features. The encounter split uses random state 42.

| Held-out metric | Reported value |
|---|---:|
| Micro-F1 | 0.6300 |
| Macro-F1 | 0.5988 |
| Weighted-F1 | 0.6218 |
| Micro-precision | 0.6451 |
| Micro-recall | 0.6156 |
| Exact-match accuracy | 0.4073 |
| Hamming loss | 0.0505 |

Section 17.3 verifies the source files, partition integrity, model configuration, and consistency of existing test predictions. The saved notebook reports that all 15 internal verification checks passed. These checks do not independently establish successful execution from a fresh kernel; a complete sequential rerun using the original datasets is required to verify that separately.

## 6. Data availability and attribution

The source data are public and are not redistributed in this repository. Users must obtain the datasets from the original providers linked above. Please cite Yim et al. (2023) and Röhr et al. (2026) when using their respective resources.
