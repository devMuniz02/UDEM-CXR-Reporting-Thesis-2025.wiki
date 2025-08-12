---

## Cloud / foundation model “building blocks”

### Microsoft Azure AI Foundry (model catalog)

* **CXRReportGen (research)** — radiology report generation starter. Docs only; no official benchmark metrics published.
  Link: [Microsoft Learn](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-cxrreportgen?utm_source=chatgpt.com)/how-to & model card. ([Microsoft Learn][1])
* **MedImageInsight (vision FM)** — multi-disease classifier covering CXR among other modalities. **Reported mAUC on CXRs** (model card):
  **MGB-CXR (80 labels)**: **0.94 mAUC**; **LT-CXR (20 labels)**: **0.85 mAUC**; **NIH-14**: per-label AUCs listed on card. Link: model card. ([[Azure AI](https://ai.azure.com/catalog/models/CxrReportGen?utm_source=chatgpt.com)][2])
* **MedImageParse** — biomedical image segmentation parser (not CXR-specific); no public CXR metrics. ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/healthcare-ai-models?utm_source=chatgpt.com)][3])

### Google “CXR Foundation” (ELIXR 2.1)

* **ELIXR-2.1** CXR foundation encoder with public **model card metrics**:
  **Zero-shot 13-finding mean AUC ≈ 0.850**; data-efficient classification **AUC 0.893 (all labels)** / **0.898 (normal vs. abnormal)** on MIMIC-CXR; **CXR search NDCG\@10 ≈ 0.76** and **ReportGen CIDEr ≈ 0.157**. Link: model card. ([[Azure AI](https://ai.azure.com/catalog/models/MedImageParse3D?utm_source=chatgpt.com)][4])

### NVIDIA Clara / NGC models

* **CXR classification reference (Clara)** — reference pipelines on NGC (no official metrics on the page). ([[Azure AI](https://ai.azure.com/catalog/models/MedImageParse?utm_source=chatgpt.com)][5])
* **MedImageInsight (also mirrored by Azure)** — see metrics above under Azure. ([[Azure AI](https://ai.azure.com/catalog/models/CxrReportGen?utm_source=chatgpt.com)][2])

---

## Clinical-grade CXR products (multi-finding; triage/assist/diagnosis)

### Qure.ai — **qXR** family

* **qXR-PTX-PE (FDA 510(k) K230899)**: triage for **pneumothorax & pleural effusion** on adult frontal CXR. FDA summary & release; vendor cites **\~10 s** average notification time and multi-center results “up to **96% sensitivity / 100% specificity**” (press; study details not in 510k). Links: FDA summary / press. ([[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf23/K230899.pdf?utm_source=chatgpt.com)][6], [[AuntMinnie](https://cdn.auntminnie.com/industry-news/article/15634196/fda-clears-qureais-ai-chest-xray-software?utm_source=chatgpt.com)][7])
* **qXR-CTR (FDA)**: **cardiothoracic ratio** measurement; FDA news. ([[Applied Radiology](https://appliedradiology.com/articles/ai-enabled-chest-x-ray-for-cardiothoracic-ratio-from-qure-ai-receives-fda-clearance?utm_source=chatgpt.com)][8])
* **TB screening (qXR-TB)**: performance varies by setting. A multi-country analysis found **AUC ≈ 0.75** for qXR vs **0.85** for Lunit in one African cohort; other meta-analyses report higher AUC nearing WHO TPP at operating points (contextualize locally). ([[annalise.ai](https://annalise.ai/evidence/using-ai-to-identify-unremarkable-chest-radiographs-for-automatic-reporting/?utm_source=chatgpt.com)][9])
* Company FDA evidence hub & announcement links. ([[qure.ai](https://www.qure.ai/evidence/qure-receives-510k-FDA-clearance-for-its-chest-x-ray-solution-for-pneumothorax-and-pleural-effusion-elevating-icu-and-er-care-pathways?utm_source=chatgpt.com)][10])

### Lunit — **INSIGHT CXR**

* Product page claims **AUC 0.97–0.99** across 11 findings (marketing figure). Peer-reviewed **multi-vendor head-to-head nodule study** reports **AUC 0.93**, **sensitivity 89%** at **\~80% specificity**, outperforming 17 human readers (mean AUC 0.81). Links: product page; news summarizing peer-reviewed Radiology study. ([[Lunit Home](https://www.lunit.io/en/products/cxr?utm_source=chatgpt.com)][11])
* Independent reviews also show **normal/abnormal workload reduction** potential and multicenter clinical evaluations; details vary by cohort. ([[PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10138086/?utm_source=chatgpt.com)][12], [[ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0720048X24004996?utm_source=chatgpt.com)][13])

### Annalise.ai — **Annalise Enterprise CXR**

* Large U.S. **multisite reader study**: **AUC 0.979** for **any pneumothorax** (**sens 94.3% / spec 92.0%**) and **AUC 0.987** for **tension pneumothorax** (similar sensitivity/specificity). Links: JAMA Netw Open article & RSNA highlight. ([[PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10670411/?utm_source=chatgpt.com)][14], [[arXiv](https://arxiv.org/pdf/2206.10912?utm_source=chatgpt.com)][15])

### GE HealthCare — **Critical Care Suite 2.x (on-device AI)**

* FDA-cleared on-device triage for **pneumothorax**; product brochures & partner brief cite **AUC > 0.96** for PTX detection; **ET tube** tip-to-carina measurement **within 1 cm in \~94%** of cases. Links: GE product pages/brochures; Intel brief; FDA files; UCSF collaboration. ([[GE HealthCare](https://www.gehealthcare.com/products/radiography/critical-care-suite?srsltid=AfmBOor2z55H7oQzTyTpE-kEExyxKTZ3FZMDCJIYGUzQaPlhJJ4A-Jpl&utm_source=chatgpt.com)][16], [[Intel](https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2023-02/ge-healthcare-pneumothorax-detection-brief.pdf?utm_source=chatgpt.com)][17], [[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf22/K223491.pdf?utm_source=chatgpt.com)][18], [[cdhi.ucsf.edu](https://cdhi.ucsf.edu/critical-care-suite?utm_source=chatgpt.com)][19])

### VUNO — **Med-Chest X-ray / CXR Link**

* **FDA 510(k) K241439** for **PTX/pleural effusion triage** (case-level notification). Independent **Radiology (2021)** randomized crossover showed **reader performance improved** for multiple findings with AI assistance (study is algorithm-agnostic but representative of VUNO’s line). Links: FDA filing; Radiology paper. ([[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf24/K241439.pdf?utm_source=chatgpt.com)][20], [[RSNA Publications](https://pubs.rsna.org/doi/pdf/10.1148/radiol.2021202818?utm_source=chatgpt.com)][21])

### Riverain Technologies — **ClearRead Xray**

* **Bone Suppress** improves lung nodule visibility; reader ROC improved **AUC 0.855 → 0.883** (p=0.004) with bone-suppressed images; **Pneumothorax** triage received 510(k) clearance (AUC used as endpoint; value not disclosed in sheet). Links: study; product page; FDA filing. ([[ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0720048X13005147?utm_source=chatgpt.com)][22], [[Riverain](https://www.riveraintech.com/clearread-ai-solutions/clearread-xray/?utm_source=chatgpt.com)][23], [[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf21/K213566.pdf?utm_source=chatgpt.com)][24])

### AZmed — **Rayvolve / AZchest**

* FDA-cleared CXR suite. Vendor-published results: **PTX AUC 98.57% (sens 93.79%)**, **pleural effusion AUC 98.30% (sens 91.34%)**; standalone lung-nodule study **sens 88.47% / spec 82.94%**; MRMC reader AUC +5% with AI (press/industry). Links: press & trade coverage. ([[Azmed](https://www.azmed.co/news-post/azmed-receives-two-new-fda-clearances-for-its-ai-powered-chest-x-ray-solution?utm_source=chatgpt.com)][25], [[Axis Imaging News](https://axisimagingnews.com/market-trends/cloud-computing/machine-learning-ai/ai-tool-cleared-help-detect-lung-nodules-triage-chest-emergencies?utm_source=chatgpt.com)][26])

### Annals / Other CE/FDA CXR tools (triage/notification)

* **Aidoc — Pneumothorax triage (CXR)**: FDA 510(k) filing describes multicenter evaluation; detailed AUC not shown in abstract. Link: K214043. ([[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf21/K214043.pdf?utm_source=chatgpt.com)][27])
* **behold.ai — red dot (PTX triage)**: **FDA 510(k) K191556**; triage notification (no AUC in summary). Links: 510(k) & trade articles. ([[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf19/K191556.pdf?utm_source=chatgpt.com)][28], [[AuntMinnie](https://www.auntminnie.com/imaging-informatics/artificial-intelligence/article/15625466/beholdai-wins-fda-approval-for-red-dot-ai-algorithm?utm_source=chatgpt.com)][29])

---

## TB-focused CXR CAD (screening/triage)

### Delft Imaging — **CAD4TB (v5–v7)**

* **WHO-aligned** TB triage CAD. Studies report **AUC 0.73–0.90** depending on cohort; one Ethiopian analysis found **AUC ≈ 0.754** (CAD4TB), **0.852** (Lunit), **0.751** (qXR) at programmatic thresholds. Links: Scientific Reports 2023; TB metrics page. ([[FDA Access Data](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K213941&utm_source=chatgpt.com)][30])

### Lunit INSIGHT CXR — **TB triage mode**

* Multiple programmatic evaluations show **AUC often ≥0.85–0.95**; in the Ethiopian cohort above Lunit scored **AUC ≈ 0.852**. (See also vendor TB program pages.) ([[annalise.ai](https://annalise.ai/evidence/using-ai-to-identify-unremarkable-chest-radiographs-for-automatic-reporting/?utm_source=chatgpt.com)][9])

### qXR — **TB triage mode**

* Across meta-analyses, qXR typically reaches **\~90% sensitivity at \~70% specificity** (WHO TPP-like) but varies by setting; in the Ethiopian cohort **AUC ≈ 0.751**. ([[annalise.ai](https://annalise.ai/evidence/using-ai-to-identify-unremarkable-chest-radiographs-for-automatic-reporting/?utm_source=chatgpt.com)][9])

---

## Open / academic (popular “model products” many teams deploy)

> Not medical devices; useful as baselines, research, or internal tools.

* **Google ELIXR / CXR Foundation** — see metrics above. ([[Azure AI](https://ai.azure.com/catalog/models/MedImageParse3D?utm_source=chatgpt.com)][4])
* **TorchXRayVision** (open models & utilities for NIH-14, CheXpert, etc.) — community library (metrics depend on selected model). ([[Microsoft GitHub](https://microsoft.github.io/healthcareai-examples/?utm_source=chatgpt.com)][31])
* **CheXzero (Nature Biomed Eng)** — **CheXpert-5 macro AUC ≈ 0.889** without manual labels. Link: article PDF. ([[Microsoft](https://www.microsoft.com/en-us/research/blog/biomedparse-a-foundation-model-for-smarter-all-in-one-biomedical-image-analysis/?utm_source=chatgpt.com)][32])
* **CheXagent** — instruction-tuned CXR VLM; benchmarked on classification/reporting/VQA (see arXiv). ([[TECHCOMMUNITY.MICROSOFT.COM](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-healthcare-ai-models-in-azure-ai-model-catalog/4282460?utm_source=chatgpt.com)][33])

---

## Quick buyer’s map (what each actually *does*)

| Product                        | Key tasks                                             | Numbers to know                                                                                                                                                                    |
| ------------------------------ | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Qure qXR**                   | Wide CXR finding set; PTX/PE triage; CTR; TB          | FDA PTX/PE triage; vendor cites up to **96% sens / 100% spec**; TB performance program-dependent (e.g., **AUC \~0.75** in Ethiopian analysis). ([[AuntMinnie](https://cdn.auntminnie.com/industry-news/article/15634196/fda-clears-qureais-ai-chest-xray-software?utm_source=chatgpt.com)][7], [[annalise.ai](https://annalise.ai/evidence/using-ai-to-identify-unremarkable-chest-radiographs-for-automatic-reporting/?utm_source=chatgpt.com)][9]) |
| **Lunit INSIGHT CXR**          | Wide finding CAD; triage; TB; workflow                | **AUC 0.93** for lung nodules (Radiology); **AUC 0.97–0.99** (vendor claims). TB studies often **≥0.85** AUC. ([[Lunit Home](https://www.lunit.io/en/company/news/lunit-insight-cxr-excels-in-lung-nodule-detection---exceptional-performance-in-head-to-head-study-published-in-radiology?utm_campaign=news&utm_content=project_air_2024c&utm_medium=feed&utm_source=chatgpt.com)][34], [[annalise.ai](https://annalise.ai/evidence/using-ai-to-identify-unremarkable-chest-radiographs-for-automatic-reporting/?utm_source=chatgpt.com)][9])                                 |
| **Annalise Enterprise CXR**    | 100s of labels; triage; assist                        | **AUC 0.979** (any PTX), **0.987** (tension PTX) with **\~94%/92%** sens/spec. ([[PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10670411/?utm_source=chatgpt.com)][14])                                                                                         |
| **GE Critical Care Suite 2.x** | On-device PTX triage; ETT measurement; QC             | **PTX AUC >0.96** (brief); **ETT tip distance ≤1 cm in 94%** cases. ([[Intel](https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2023-02/ge-healthcare-pneumothorax-detection-brief.pdf?utm_source=chatgpt.com)][17], [[Imaging Technology News](https://www.itnonline.com/content/ge-healthcare-announces-first-x-ray-ai-help-assess-endotracheal-tube-placement-covid-19?utm_source=chatgpt.com)][35])                                                                   |
| **VUNO Med-CXR Triage**        | PTX/PE triage (case-level)                            | FDA-cleared triage; **reader AUC improved** with AI in related Radiology study. ([[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf24/K241439.pdf?utm_source=chatgpt.com)][20], [[RSNA Publications](https://pubs.rsna.org/doi/pdf/10.1148/radiol.2021202818?utm_source=chatgpt.com)][21])                                                   |
| **Riverain ClearRead Xray**    | Bone suppression; compare; PTX triage                 | **ROC AUC 0.855 → 0.883** with bone-suppressed images; PTX triage FDA-cleared. ([[ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0720048X13005147?utm_source=chatgpt.com)][22], [[FDA Access Data](https://www.accessdata.fda.gov/cdrh_docs/pdf21/K213566.pdf?utm_source=chatgpt.com)][24])                                                        |
| **AZmed Rayvolve/AZchest**     | Multi-finding (incl. PTX/PE); nodules                 | **PTX AUC 98.57% / PE 98.30%**; **nodule sens 88.5%**, **spec 82.9%**; MRMC reader AUC +5% (vendor/press). ([[Azmed](https://www.azmed.co/news-post/azmed-receives-two-new-fda-clearances-for-its-ai-powered-chest-x-ray-solution?utm_source=chatgpt.com)][25])                                                           |
| **CAD4TB**                     | TB screening                                          | Program-dependent; **AUC \~0.73–0.90**; Ethiopian cohort **AUC \~0.754**. ([[FDA Access Data](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K213941&utm_source=chatgpt.com)][30])                                                                                  |
| **Google ELIXR 2.1**           | Foundation encoder; zero-shot cls; search; report gen | **Zero-shot 13-finding mean AUC ≈ 0.850**; **CXR search NDCG\@10 ≈ 0.76**. ([[Azure AI](https://ai.azure.com/catalog/models/MedImageParse3D?utm_source=chatgpt.com)][4])                                                                                         |
| **Azure MedImageInsight**      | Foundation classifier (incl. CXR)                     | **MGB-CXR (80) 0.94 mAUC; LT-CXR (20) 0.85 mAUC; NIH-14** per-label AUCs listed. ([[Azure AI](https://ai.azure.com/catalog/models/CxrReportGen?utm_source=chatgpt.com)][2])                                                                                   |

---

### Notes & caveats

* **Benchmarks vary**: Many numbers depend on site/camera population, disease prevalence, and operating point (threshold). Prefer peer-reviewed external validations and reader studies for apples-to-apples decisions.
* **Regulatory scope**: FDA “triage/notification” tools (QFM code) **do not diagnose**—they prioritize the worklist and may provide overlays; always check the cleared indications.
* **Try before you buy**: Several vendors offer trial integrations or reader studies; set up a **site-specific pilot** with ground truth adjudication.


[1]: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-cxrreportgen?utm_source=chatgpt.com "How to deploy and use CXRReportGen healthcare AI ..."
[2]: https://ai.azure.com/catalog/models/CxrReportGen?utm_source=chatgpt.com "AI Model Catalog | Microsoft Foundry Models"
[3]: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/healthcare-ai-models?utm_source=chatgpt.com "Foundation models for healthcare in Azure AI Foundry portal"
[4]: https://ai.azure.com/catalog/models/MedImageParse3D?utm_source=chatgpt.com "MedImageParse 3D"
[5]: https://ai.azure.com/catalog/models/MedImageParse?utm_source=chatgpt.com "AI Model Catalog | Microsoft Foundry Models"
[6]: https://www.accessdata.fda.gov/cdrh_docs/pdf23/K230899.pdf?utm_source=chatgpt.com "Qure.ai Technologies Ayushi Mahendra Senior Regulatory ..."
[7]: https://cdn.auntminnie.com/industry-news/article/15634196/fda-clears-qureais-ai-chest-xray-software?utm_source=chatgpt.com "FDA clears Qure.ai's AI chest x-ray software"
[8]: https://appliedradiology.com/articles/ai-enabled-chest-x-ray-for-cardiothoracic-ratio-from-qure-ai-receives-fda-clearance?utm_source=chatgpt.com "AI-Enabled Chest X-ray for Cardiothoracic Ratio from Qure ..."
[9]: https://annalise.ai/evidence/using-ai-to-identify-unremarkable-chest-radiographs-for-automatic-reporting/?utm_source=chatgpt.com "Using AI to Identify Unremarkable Chest Radiographs for ..."
[10]: https://www.qure.ai/evidence/qure-receives-510k-FDA-clearance-for-its-chest-x-ray-solution-for-pneumothorax-and-pleural-effusion-elevating-icu-and-er-care-pathways?utm_source=chatgpt.com "FDA clearance for Qure's Pneumothorax& Pleural Effusion"
[11]: https://www.lunit.io/en/products/cxr?utm_source=chatgpt.com "Lunit INSIGHT CXR"
[12]: https://pmc.ncbi.nlm.nih.gov/articles/PMC10138086/?utm_source=chatgpt.com "AI-Based CXR First Reading: Current Limitations to Ensure Practical ..."
[13]: https://www.sciencedirect.com/science/article/abs/pii/S0720048X24004996?utm_source=chatgpt.com "Real-World evaluation of an AI triaging system for chest X-rays"
[14]: https://pmc.ncbi.nlm.nih.gov/articles/PMC10670411/?utm_source=chatgpt.com "Using Artificial Intelligence to Stratify Normal versus ..."
[15]: https://arxiv.org/pdf/2206.10912?utm_source=chatgpt.com "AI-based software for lung nodule detection in chest X-rays"
[16]: https://www.gehealthcare.com/products/radiography/critical-care-suite?srsltid=AfmBOor2z55H7oQzTyTpE-kEExyxKTZ3FZMDCJIYGUzQaPlhJJ4A-Jpl&utm_source=chatgpt.com "Critical Care Suite on-device AI"
[17]: https://www.intel.com/content/dam/www/central-libraries/us/en/documents/2023-02/ge-healthcare-pneumothorax-detection-brief.pdf?utm_source=chatgpt.com "ge-healthcare-pneumothorax-detection-brief.pdf"
[18]: https://www.accessdata.fda.gov/cdrh_docs/pdf22/K223491.pdf?utm_source=chatgpt.com "K223491 Trad - accessdata.fda.gov"
[19]: https://cdhi.ucsf.edu/critical-care-suite?utm_source=chatgpt.com "Critical Care Suite"
[20]: https://www.accessdata.fda.gov/cdrh_docs/pdf24/K241439.pdf?utm_source=chatgpt.com "K241439 - Priscilla Chung - accessdata.fda.gov"
[21]: https://pubs.rsna.org/doi/pdf/10.1148/radiol.2021202818?utm_source=chatgpt.com "Added Value of Deep Learning–based Detection System ..."
[22]: https://www.sciencedirect.com/science/article/abs/pii/S0720048X13005147?utm_source=chatgpt.com "Bone suppressed images improve radiologists' detection ..."
[23]: https://www.riveraintech.com/clearread-ai-solutions/clearread-xray/?utm_source=chatgpt.com "ClearRead XRay - Riverain Technologies"
[24]: https://www.accessdata.fda.gov/cdrh_docs/pdf21/K213566.pdf?utm_source=chatgpt.com "K213566.pdf - accessdata.fda.gov"
[25]: https://www.azmed.co/news-post/azmed-receives-two-new-fda-clearances-for-its-ai-powered-chest-x-ray-solution?utm_source=chatgpt.com "AZmed Receives Two New FDA Clearances"
[26]: https://axisimagingnews.com/market-trends/cloud-computing/machine-learning-ai/ai-tool-cleared-help-detect-lung-nodules-triage-chest-emergencies?utm_source=chatgpt.com "AI Tool Cleared to Help Detect Lung Nodules and Triage ..."
[27]: https://www.accessdata.fda.gov/cdrh_docs/pdf21/K214043.pdf?utm_source=chatgpt.com "Aidoc Medical, Ltd. John J. Smith, M.D., J.D. Partner Hogan ..."
[28]: https://www.accessdata.fda.gov/cdrh_docs/pdf19/K191556.pdf?utm_source=chatgpt.com "red dot - accessdata.fda.gov"
[29]: https://www.auntminnie.com/imaging-informatics/artificial-intelligence/article/15625466/beholdai-wins-fda-approval-for-red-dot-ai-algorithm?utm_source=chatgpt.com "Behold.ai wins FDA approval for red dot AI algorithm"
[30]: https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K213941&utm_source=chatgpt.com "K213941 - 510(k) Premarket Notification - FDA"
[31]: https://microsoft.github.io/healthcareai-examples/?utm_source=chatgpt.com "Healthcare AI Models - Microsoft Open Source"
[32]: https://www.microsoft.com/en-us/research/blog/biomedparse-a-foundation-model-for-smarter-all-in-one-biomedical-image-analysis/?utm_source=chatgpt.com "BiomedParse: A foundation model for smarter, all-in-one ..."
[33]: https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-healthcare-ai-models-in-azure-ai-model-catalog/4282460?utm_source=chatgpt.com "Announcing Healthcare AI Models in Azure AI Model Catalog"
[34]: https://www.lunit.io/en/company/news/lunit-insight-cxr-excels-in-lung-nodule-detection---exceptional-performance-in-head-to-head-study-published-in-radiology?utm_campaign=news&utm_content=project_air_2024c&utm_medium=feed&utm_source=chatgpt.com "Lunit INSIGHT CXR Excels in Lung Nodule Detection"
[35]: https://www.itnonline.com/content/ge-healthcare-announces-first-x-ray-ai-help-assess-endotracheal-tube-placement-covid-19?utm_source=chatgpt.com "GE Healthcare Announces First X-ray AI to Help Assess ..."