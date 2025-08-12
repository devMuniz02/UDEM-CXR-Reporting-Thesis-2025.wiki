| Dataset<br><sub>Year</sub> | Patients<br>X-rays | Resolution | # Labels | Reports | DICOM | Meta | Use case | Availability |
|---|---:|:---:|:---:|:---:|:---:|:---:|:---|:---|
| JF Healthcare<br><sub>–</sub> | 16,000<br>16,000 | – | 1<br><sub>(Foreign objects)</sub> | – | – | – | Classification | Not public |
| MIDRC<br><sub>–</sub> | 131,351<br>131,351 | – | 1<br><sub>(COVID-19)</sub> | – | – | – | Classification | [Request<br>via portal](https://www.midrc.org/) |
| JSRT<br><sub>2000</sub> | 247<br>247 | 2048×2048 | 1<br><sub>(Nodule)</sub> | – | – | – | Segmentation<br>Classification | [Public](http://db.jsrt.or.jp/eng.php) |
| Montgomery (MC)<br><sub>2014</sub> | 138<br>138 | 4020×4892 | 1<br><sub>(Tuberculosis)</sub> | – | – | – | Segmentation<br>Classification | [Public](https://data.lhncbc.nlm.nih.gov/public/Tuberculosis-Chest-X-ray-Datasets/Montgomery-County-CXR-Set/MontgomerySet/) |
| Shenzhen<br><sub>2014</sub> | –<br>762 | 3000×3000 | 1<br><sub>(Tuberculosis)</sub> | – | – | – | Segmentation<br>Classification | [Public](https://data.lhncbc.nlm.nih.gov/public/Tuberculosis-Chest-X-ray-Datasets/Shenzhen-Hospital-CXR-Set/) |
| **Indiana (IU X-ray / OpenI)**<br><sub>**2016**</sub> | **3,955<br>7,470** | **–** | 0<br><sub>(report-only)</sub> | **✓** | **–** | **–** | Classification<br>report-derived<br>no pixel labels | **[Public](https://openi.nlm.nih.gov/imgs/collections/NLMCXR_png.tgz)** |
| NIH (CXR-14)<br><sub>2017</sub> | 30,805<br>112,120 | 1024×1024 | 14 | – | – | – | Classification | [Public](https://nihcc.app.box.com/v/ChestXray-NIHCC) |
| CheXpert<br><sub>2019</sub> | 64,540<br>223,414 | – | 14 | – | – | – | Classification | [Public](https://stanfordmlgroup.github.io/competitions/chexpert/) |
| MIMIC-CXR<br><sub>2019</sub> | 65,379<br>377,095 | – | 14 | ✓ | ✓ | ✓ | Classification | [Restricted<br>access](https://physionet.org/content/mimic-cxr/2.1.0/) |
| COVID-19 Radiography<br><sub>2020</sub> | –<br>679 | 224×224 | 4 | – | – | – | Segmentation<br>Classification | [Public](https://www.kaggle.com/datasets/tawsifurrahman/covid19-radiography-database) |
| VinDR-CXR<br><sub>2020</sub> | 15,000<br>15,000 | – | 28 | – | – | – | Classification<br>(detection) | [Restricted<br>access](https://www.physionet.org/content/vindr-cxr/1.0.0/) |
| **PadChest → PadChest-GR**<br><sub>**2020**</sub> | **67,625<br>160,861** | **–** | 174 <sub>findings</sub><br>19 <sub>diagnoses</sub><br>104 <sub>locations</sub> | **✓*** | **–** | **–** | Classification | **[Public](https://bimcv.cipf.es/bimcv-projects/padchest/)** |
| CandidPTX<br><sub>2021</sub> | 13,744<br>19,234 | – | 3 | – | – | – | Segmentation<br>Classification | [Closed<br>(NZ Health<br>only)](https://ourarchive.otago.ac.nz/esploro/outputs/dataset/CANDID-PTX/9926556140101891) |
| BraX<br><sub>2022</sub> | 18,442<br>40,967 | – | 14 | – | – | – | Classification | [Restricted<br>access](https://physionet.org/content/brax/1.1.0/) |
| **CheXpert Plus**<br><sub>**2024**</sub> | **64,725<br>223,462** | **–** | 14 | **✓** | **✓** | **✓** | Classification | [**Public**](https://aimi.stanford.edu/datasets/chexpert-plus) |

\* PadChest reports are in Spanish.

---

## Notes — complete label names for datasets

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
