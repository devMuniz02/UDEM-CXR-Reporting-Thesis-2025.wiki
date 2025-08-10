
<img width="620" height="277" alt="image" src="https://github.com/user-attachments/assets/c4b2ea25-1c54-4ba4-8057-40bfdbdb6a1a" />

- [MIMIC-CXR](https://physionet.org/content/mimic-cxr/2.1.0/) - Restricted-access
- [OpenI](https://pubmed.ncbi.nlm.nih.gov/26133894/)
- [CheXpert](https://stanfordmlgroup.github.io/competitions/chexpert/) 
    - Stanford CheXpert competition - [Top 1% paper](https://arxiv.org/pdf/2012.03173)
- [BraX](https://physionet.org/content/brax/1.1.0/) - Restricted-access
- [CandidPTX](https://ourarchive.otago.ac.nz/esploro/outputs/dataset/CANDID-PTX/9926556140101891) - Closed access to users outside Health New Zealand
- [NIH](https://nihcc.app.box.com/v/ChestXray-NIHCC)
    - [Paper](https://arxiv.org/pdf/2405.19538v1)
- [PadChest](https://bimcv.cipf.es/bimcv-projects/padchest/) -> Grounded-Reporting -> [PadChest-GR](https://bimcv.cipf.es/bimcv-projects/padchest-gr/)
    - [Paper GR](https://arxiv.org/pdf/2411.05085)
- [VinDR](https://www.physionet.org/content/vindr-cxr/1.0.0/) - Restricted-access
- [MIDRC](https://www.midrc.org/) - Couldn't find the exact link to download
- JF Healthcare - Not available
- [CheXpert Plus](https://aimi.stanford.edu/datasets/chexpert-plus)
    - [Paper](https://arxiv.org/pdf/2405.19538v1)


# Chest X-ray Datasets — Unified & Sorted

Sorted by **year released** (items **without year first**). For the **same year**, rows go from **fewest → most X-rays**.

| Dataset | Year released | Patients | X-rays | Resolution | # Labels | Reports | DICOM | Meta | Use case | Availability |
|---|:---:|---:|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| JF Healthcare | – | 16,000 | 16,000 | – | **1 (Foreign objects)** | – | – | – | **Classification** | Not publicly available |
| MIDRC | – | 131,351 | 131,351 | – | **1 (COVID-19)** | – | – | – | **Classification** | [Request via portal](https://www.midrc.org/) |
| JSRT | 2000 | 247 | 247 | 2048×2048 | **1 (Nodule)** | – | – | – | **Both (segmentation + classification)** | [Public](http://db.jsrt.or.jp/eng.php) |
| Montgomery (MC) | 2014 | 138 | 138 | 4020×4892 | **1 (Tuberculosis)** | – | – | – | **Both (segmentation + classification)** | [Public](https://data.lhncbc.nlm.nih.gov/public/Tuberculosis-Chest-X-ray-Datasets/Montgomery-County-CXR-Set/MontgomerySet/) |
| Shenzhen | 2014 | – | 762 | 3000×3000 | **1 (Tuberculosis)** | – | – | – | **Both (segmentation + classification)** | [Public](https://data.lhncbc.nlm.nih.gov/public/Tuberculosis-Chest-X-ray-Datasets/Shenzhen-Hospital-CXR-Set/) |
| **Indiana (IU X-ray / OpenI)** | **2016** | **3,955** | **7,470** | **–** | **0 (report-only)** | **✓** | **–** | **–** | **Classification (report-derived; no pixel labels)** | **[Public](https://openi.nlm.nih.gov/imgs/collections/NLMCXR_png.tgz)** |
| NIH (CXR-14) | 2017 | 30,805 | 112,120 | 1024×1024 | **14** | – | – | – | **Classification** | [Public](https://nihcc.app.box.com/v/ChestXray-NIHCC) |
| CheXpert | 2019 | 64,540 | 223,414 | – | **14** | – | – | – | **Classification** | [Public](https://stanfordmlgroup.github.io/competitions/chexpert/) |
| MIMIC-CXR | 2019 | 65,379 | 377,095 | – | **14** | ✓ | ✓ | ✓ | **Classification** | [Restricted-access](https://physionet.org/content/mimic-cxr/2.1.0/) |
| COVID-19 Radiography | 2020 | – | 679 | 224×224 | **4** | – | – | – | **Both (segmentation + classification)** | [Public](https://www.kaggle.com/datasets/tawsifurrahman/covid19-radiography-database) |
| VinDR-CXR | 2020 | 15,000 | 15,000 | – | **28** | – | – | – | **Classification (+ detection)** | [Restricted-access](https://www.physionet.org/content/vindr-cxr/1.0.0/) |
| **PadChest → PadChest-GR** | **2020** | **67,625** | **160,861** | **–** | **174 findings; 19 diagnoses; 104 locations** | **✓*** | **–** | **–** | **Classification** | **[Public](https://bimcv.cipf.es/bimcv-projects/padchest/)** |
| CandidPTX | 2021 | 13,744 | 19,234 | – | **3** | – | – | – | **Both (segmentation + classification)** | [Closed (NZ Health only)](https://ourarchive.otago.ac.nz/esploro/outputs/dataset/CANDID-PTX/9926556140101891) |
| BraX | 2022 | 18,442 | 40,967 | – | **14** | – | – | – | **Classification** | [Restricted-access](https://physionet.org/content/brax/1.1.0/) |
| **CheXpert Plus** | **2024** | **64,725** | **223,462** | **–** | **14** | **✓** | **✓** | **✓** | **Classification** | [**Public**](https://aimi.stanford.edu/datasets/chexpert-plus) |

\* PadChest reports are in Spanish.

---

## Notes — complete label names for datasets with **> 1** labels

**NIH (CXR-14)** — 14 labels:  
Atelectasis; Cardiomegaly; Consolidation; Edema; Effusion; Emphysema; Fibrosis; Hernia; Infiltration; Mass; Nodule; Pleural Thickening; Pneumonia; Pneumothorax.

**CheXpert / MIMIC-CXR (CheXpert-style) / BraX / CheXpert Plus** — 14 observations:  
Atelectasis; Cardiomegaly; Consolidation; Edema; Enlarged Cardiomediastinum; Fracture; Lung Lesion; Lung Opacity; Pleural Effusion; Pleural Other; Pneumonia; Pneumothorax; Support Devices; No Finding.

**VinDR-CXR** — 28 labels (findings + diagnoses):  
Aortic enlargement; Atelectasis; Cardiomegaly; Calcification; Clavicle fracture; Consolidation; Edema; Emphysema; Enlarged pulmonary artery; Interstitial lung disease; Infiltration; Lung cavity; Lung cyst; Lung opacity; Mediastinal shift; Nodule/Mass; Pulmonary fibrosis; Pneumothorax; Pleural thickening; Pleural effusion; Rib fracture; Other lesion; Lung tumor; Pneumonia; Tuberculosis; Other diseases; COPD; No finding.

**CANDID-PTX** — 3 labels:  
Pneumothorax; Acute rib fracture; Intercostal chest tube.

**COVID-19 Radiography** — 4 labels:  
COVID-19; Normal; Lung Opacity; Viral Pneumonia.

**PadChest — diagnoses (19)**:  
Pneumonia; Atypical pneumonia; Tuberculosis; Tuberculosis sequelae; Lung metastasis; Lymphangitis carcinomatosa; Lepidic adenocarcinoma; Pulmonary fibrosis; Post-radiotherapy changes; Asbestosis signs; Emphysema; COPD signs; Heart insufficiency; Respiratory distress; Pulmonary hypertension; Pulmonary artery hypertension; Pulmonary venous hypertension; Pulmonary edema; Bone metastasis.
