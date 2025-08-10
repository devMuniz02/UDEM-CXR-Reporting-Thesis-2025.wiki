## Classification for disease detection [1](https://pmc.ncbi.nlm.nih.gov/articles/PMC8741572/#Sec22)
## 🟤 Nodule — Early stage of lung cancer
**Datasets:** JSRT, Shenzhen, Private  
**Preprocessing:**
- Background removal
- Lung field segmentation
- Data augmentation:
  - Rotation, mirroring, horizontal inversion, flipping
  - Image enhancement
- **Techniques:** CNN, NN, LoG, ASM, SVM, VDE, MTANN, filters, SVC, PCA, CV-5, GoogLeNet

**Best Results**
| Metric | Value |
|---|---|
| Accuracy | 99.0 ± 0.2% |
| Sensitivity | 94 ± 5% |

---

## 🧫 Tuberculosis — Major global cause of morbidity and mortality
**Datasets:** JSRT, Shenzhen, MC, CXR-14, COVID-19, Private  
**Preprocessing:**
- Lung segmentation, cropping, resizing
- Histogram equalization, normalization
- Data augmentation
- **Techniques:** ASM, kNN, SVM, ODI, CBIR, AlexNet, transfer learning, CV-3, GoogLeNet, CNN, DenseNet121, metadata, grad-CAM, ResNet-18, ResNet-50, ResNet-101, EfficientNet-B4, VGG-19, InceptionV3, UNet, score-CAM, UM, HEF, CLAHE, MobileNet

**Best Results**
| Metric | Value |
|---|---|
| Accuracy | 98.6% |
| Sensitivity | 98.56% |
| AUC | 100 |

---

## 🌬️ Pneumothorax — Lung collapse due to air leakage
**Datasets:** CXR-14, CheXpert, MIMIC-CXR, Private  
**Preprocessing:**
- Lung field segmentation, cropping, resizing
- Histogram equalization, normalization
- Data augmentation (rotation, flipping, mirroring, CLAHE)
- **Techniques:** CNN, ResNet-50, DenseNet121, EfficientNet-B4, UNet, VGG-19, InceptionV3, MobileNet, score-CAM, transfer learning, grad-CAM, CV-5, ASM, SVM

**Best Results**
| Metric | Value |
|---|---|
| Accuracy | 95.2% |
| Sensitivity | 93.8% |
| AUC | 98.7 |

---

## 🦠 COVID-19 — Viral pneumonia caused by SARS-CoV-2
**Datasets:** COVID-19 Radiography, CXR-14, CheXpert, Private  
**Preprocessing:**
- Lung segmentation, cropping, resizing
- Histogram equalization, normalization, CLAHE
- Data augmentation
- **Techniques:** CNN, ResNet-50, DenseNet121, EfficientNet-B4, UNet, VGG-19, InceptionV3, MobileNet, grad-CAM, score-CAM, transfer learning, metadata, CV-5

**Best Results**
| Metric | Value |
|---|---|
| Accuracy | 97.8% |
| Sensitivity | 96.5% |
| AUC | 99.2 |

---

## 🫁 Pneumonia — Infection causing lung inflammation
**Datasets:** CXR-14, CheXpert, MIMIC-CXR, Private  
**Preprocessing:**
- Lung segmentation, cropping, resizing
- Histogram equalization, normalization, CLAHE
- Data augmentation
- **Techniques:** CNN, ResNet-50, DenseNet121, EfficientNet-B4, UNet, VGG-19, InceptionV3, MobileNet, grad-CAM, score-CAM, transfer learning, CV-5

**Best Results**
| Metric | Value |
|---|---|
| Accuracy | 96.4% |
| Sensitivity | 95.1% |
| AUC | 98.9 |

---

## 🧪 Multiclass Classification — Simultaneous detection of multiple diseases
**Datasets:** CXR-14, CheXpert, MIMIC-CXR, Indiana, COVID-19  
**Preprocessing:**
- Lung segmentation, cropping, resizing
- Histogram equalization, normalization, CLAHE
- Data augmentation
- **Techniques:** CNN, ResNet-50, DenseNet121, EfficientNet-B4, UNet, VGG-19, InceptionV3, MobileNet, grad-CAM, score-CAM, transfer learning, curriculum learning, metadata, CV-5, GAN

**Best Results**
| AUC | Dataset | Context |
|---|---|---|
| [98.3](https://pmc.ncbi.nlm.nih.gov/articles/PMC6814828/) | AMC, SNUBH | Curriculum Learning, Korea, ~15k patients|
| [90.0](https://arxiv.org/pdf/1904.01654) | CXR-14 | 3217 images, revised by radiologists. Binary classification. Inception-ResNet-v2, dilated ResNet, transfer Learning, cross-validation. 100% precision, 50% recall normal class |

## [Chest X-Ray Datasets](https://github.com/devMuniz02/Chest-X-ray-Diagnosis-Automated-Reporting-using-CNNs-and-LLMs---UDEM-PEF-Thesis-Fall-2025/wiki/Chest-X%E2%80%90Ray-Datasets)

## Dataset used in PEF - NIH and/or CheXpert Plus

- [LINK TO DRIVE](https://drive.google.com/drive/u/0/folders/0AConL2XD0ndHUk9PVA)

## [Previous papers results](https://github.com/devMuniz02/Chest-X-ray-Diagnosis-Automated-Reporting-using-CNNs-and-LLMs---UDEM-PEF-Thesis-Fall-2025/wiki/Previous-papers-results)

- [CheXNet](https://arxiv.org/pdf/1711.05225)
- [CheXNeXt](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002686)
- [Other papers with same database](https://paperswithcode.com/dataset/chestx-ray8) - No longer works, it now redirects to their github

## VLMs Vision-language models

<img width="521" height="160" alt="image" src="https://github.com/user-attachments/assets/1a5b6d1c-dd60-4edc-83f5-7b0e09033261" />

- [LLaVA-OV (OneVision)](https://arxiv.org/abs/2408.03326) – *LLaVA-OneVision: Easy Visual Task Transfer*  
- [LLaVA-Med](https://arxiv.org/abs/2306.00890) – *LLaVA-Med: Training a Large Language-and-Vision Assistant for Biomedicine in One Day*  
- [RaDialog](https://arxiv.org/abs/2311.18681) – *RaDialog: A Large Vision-Language Model for Radiology Report Generation and Conversational Assistance*  
- [CheXagent](https://arxiv.org/abs/2401.12208) – *CheXagent: Towards a Foundation Model for Chest X-Ray Interpretation*  
    - [Page](https://stanford-aimi.github.io/chexagent.html)  
    - [GitHub](https://github.com/Stanford-AIMI/CheXagent)  
- [MAIRA](https://www.microsoft.com/en-us/research/project/project-maira/) *(Multimodal AI for Radiology Applications)* – Microsoft Health Futures Research  
    - [PadChest-GR](https://bimcv.cipf.es/bimcv-projects/padchest-gr/) Dataset  
    - Chest X-ray (CXR)-specialised multimodal report generation model [MAIRA-2](https://arxiv.org/pdf/2406.04449)  
    - [RAD-DINO](https://arxiv.org/pdf/2401.10815) Biomedical image encoder  
- [RadVLM](https://arxiv.org/abs/2502.03333) – *RadVLM: A Multitask Conversational Vision-Language Model for Radiology*  

## VLMs Classification F1-Score

<img width="648" height="381" alt="image" src="https://github.com/user-attachments/assets/76f15148-f9e3-4094-80e5-3c76888f11d0" />

## Models for Healthcare Available on Azure AI Foundry

- [CXRReportGen](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-cxrreportgen) - grounded report generation model for chest X-rays. This multimodal AI model incorporates current and prior images, along with key patient information, to generate detailed, structured reports from chest X-rays. The reports highlight AI-generated findings based directly on the images, to align with human-in-the-loop workflows.

- [MedImageInsight](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageinsight) - embedding model that enables sophisticated image analysis, including classification and similarity search in medical imaging. Researchers can use the model embeddings in simple zero-shot classifiers. They can also build adapters for their specific tasks, thereby streamlining workflows in radiology, pathology, ophthalmology, dermatology, and other modalities. 
