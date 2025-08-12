# Model Products available (Chest X-ray Image Analysis)

## Models for Healthcare available on **Azure AI Foundry**

* **CXRReportGen** — grounded report-generation model for chest X-rays; takes current/prior images and optional patient context to produce structured, grounded findings and a draft report.
  Docs: [https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/deploy-cxrreportgen](https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/deploy-cxrreportgen) • Catalog: [https://ai.azure.com/catalog/models/CxrReportGen](https://ai.azure.com/catalog/models/CxrReportGen). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-cxrreportgen?utm_source=chatgpt.com)][1], [[Azure AI](https://ai.azure.com/catalog/models/CxrReportGen?utm_source=chatgpt.com)][2])

* **MedImageInsight** — medical-imaging **embedding** model for similarity search, zero/few-shot classification and retrieval-augmented pipelines (supports X-ray).
  Docs: [https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageinsight](https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageinsight) • Catalog: [https://ai.azure.com/catalog/models/MedImageInsight](https://ai.azure.com/catalog/models/MedImageInsight). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageinsight?utm_source=chatgpt.com)][3], [[Azure AI](https://ai.azure.com/catalog/models/MedImageInsight?utm_source=chatgpt.com)][4])

* **MedImageParse / MedImageParse 3D** — prompt-based biomedical image parsing (segmentation/detection/recognition) across modalities including X-ray; deploy as online endpoints.
  Docs: [https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageparse](https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageparse) • Catalog: [https://ai.azure.com/catalog/models/MedImageParse3D](https://ai.azure.com/catalog/models/MedImageParse3D) • Overview of healthcare model listings: [https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/healthcare-ai-models](https://learn.microsoft.com/azure/ai-foundry/how-to/healthcare-ai/healthcare-ai-models). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageparse?utm_source=chatgpt.com)][5], [[Azure AI](https://ai.azure.com/catalog/models/MedImageParse3D?utm_source=chatgpt.com)][6])

---

## **Google Health AI — Developer Foundations**

* **CXR Foundation** — chest-X-ray **foundation embedding** model (ELIXR family) to accelerate downstream CXR tasks (data-efficient training, zero-shot classification, semantic retrieval).
  Model card: [https://developers.google.com/health-ai-developer-foundations/cxr-foundation/model-card](https://developers.google.com/health-ai-developer-foundations/cxr-foundation/model-card) • Product page: [https://developers.google.com/health-ai-developer-foundations/cxr-foundation](https://developers.google.com/health-ai-developer-foundations/cxr-foundation) • Hugging Face distribution: [https://huggingface.co/google/cxr-foundation](https://huggingface.co/google/cxr-foundation) • GitHub: [https://github.com/Google-Health/cxr-foundation](https://github.com/Google-Health/cxr-foundation). ([[Google for Developers](https://developers.google.com/health-ai-developer-foundations/cxr-foundation/model-card?utm_source=chatgpt.com)][7], [[Hugging Face](https://huggingface.co/google/cxr-foundation?utm_source=chatgpt.com)][8], [[GitHub](https://github.com/Google-Health/cxr-foundation?utm_source=chatgpt.com)][9])

---

## **NVIDIA NGC / Clara**

* **clara\_xray\_classification\_chest\_no\_amp (DenseNet-121)** — pre-trained chest-X-ray **classification** model (disease-pattern detection).
  NGC model page: [https://catalog.ngc.nvidia.com/orgs/nvidia/teams/med/models/clara\_xray\_classification\_chest\_no\_amp](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/med/models/clara_xray_classification_chest_no_amp). ([[NVIDIA NGC Catalog](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/med/models/clara_xray_classification_chest_no_amp?utm_source=chatgpt.com)][10])

* **Clara Deploy AI Chest X-ray (container/operator)** — example app/operator using NVIDIA’s CXR classification model in Clara Deploy pipelines.
  Docs: [https://docs.nvidia.com/clara-holoscan/archive/clara-deploy-0.8.1-ea/sdk/applications/operators/ai/app\_chestxray/public/docs/readme.html](https://docs.nvidia.com/clara-holoscan/archive/clara-deploy-0.8.1-ea/sdk/applications/operators/ai/app_chestxray/public/docs/readme.html) • (Deprecated container) [https://catalog.ngc.nvidia.com/orgs/nvidia/teams/clara/containers/ai-chestxray](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/clara/containers/ai-chestxray). ([[NVIDIA Docs](https://docs.nvidia.com/clara-holoscan/archive/clara-deploy-0.8.1-ea/sdk/applications/operators/ai/app_chestxray/public/docs/readme.html?utm_source=chatgpt.com)][11], [[NVIDIA NGC Catalog](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/clara/containers/ai-chestxray?utm_source=chatgpt.com)][12])

---

## Commercial clinical products (workflow-integrated CXR AI)

> Note: These are regulated clinical products, not open research checkpoints.

* **Qure.ai — qXR** — comprehensive CXR analysis (normal/abnormal, 20+ findings; TB, devices, etc.).
  Product page: [https://www.qure.ai/product/qxr](https://www.[qure.ai](https://www.qure.ai/product/qxr?utm_source=chatgpt.com)/product/qxr). ([qure.ai][13])

* **Lunit — INSIGHT CXR** — AI support for 10 common findings; triage variant and clinical evidence available.
  Product page: [https://www.lunit.io/en/products/cxr](https://www.lunit.io/en/products/cxr) • Triage page: [https://www.lunit.io/en/products/cxrt](https://www.lunit.io/en/products/cxrt) • Azure Marketplace listing: [https://azuremarketplace.microsoft.com/en-us/marketplace/apps/unit-io-5280231.lunit-insight-cxr](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/unit-io-5280231.lunit-insight-cxr). ([[Lunit Home](https://www.lunit.io/en/products/cxr?utm_source=chatgpt.com)][14], [[Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/unit-io-5280231.lunit-insight-cxr?tab=overview&utm_source=chatgpt.com)][15])

* **Annalise.ai — Annalise Enterprise CXR / Annalise Triage** — decision-support and ED triage solutions for CXR (many findings; US triage flags 12 time-sensitive findings).
  Triage page: [https://annalise.ai/annalise-triage/](https://annalise.ai/annalise-triage/) • Registry/product overview: [https://healthairegister.com/products/annalise-cxr](https://healthairegister.com/products/annalise-cxr) • RCR registry entry: [https://www.rcr.ac.uk/our-services/artificial-intelligence-ai/ai-registry/annalise-enterprise-cxr/](https://www.rcr.ac.uk/our-services/artificial-intelligence-ai/ai-registry/annalise-enterprise-cxr/). ([[annalise.ai](https://annalise.ai/annalise-triage/?utm_source=chatgpt.com)][16], [[healthairegister.com](https://healthairegister.com/products/annalise-cxr?utm_source=chatgpt.com)][17], [[rcr.ac.uk](https://www.rcr.ac.uk/our-services/artificial-intelligence-ai/ai-registry/annalise-enterprise-cxr/?utm_source=chatgpt.com)][18])

---

## Community / open-source resources (research use)

* **TorchXRayVision** — library with standardized CXR datasets and several pre-trained **classification/representation** models.
  GitHub: [https://github.com/mlmed/torchxrayvision](https://github.com/mlmed/torchxrayvision) • Model code: [https://github.com/mlmed/torchxrayvision/blob/master/torchxrayvision/models.py](https://github.com/mlmed/torchxrayvision/blob/master/torchxrayvision/models.py). ([[GitHub](https://github.com/mlmed/torchxrayvision?utm_source=chatgpt.com)][19])

* **CheXagent (collection)** — open models and instructions for CXR reasoning/assistants.
  Hugging Face collection: [https://huggingface.co/StanfordAIMI/CheXagent-8b](https://huggingface.co/StanfordAIMI/CheXagent-8b) • Paper summary: [https://huggingface.co/papers/2401.12208](https://huggingface.co/papers/2401.12208). ([[Hugging Face](https://huggingface.co/StanfordAIMI/CheXagent-8b?utm_source=chatgpt.com)][20])

* **CheXzero (community checkpoints)** — CLIP-style zero-label CXR classifier; community checkpoints available on HF.
  Example HF page: [https://huggingface.co/Alhdrawi/x\_alhdrawi](https://huggingface.co/Alhdrawi/x_alhdrawi). ([[Hugging Face](https://huggingface.co/Alhdrawi/x_alhdrawi?utm_source=chatgpt.com)][21])

---

[1]: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-cxrreportgen?utm_source=chatgpt.com "How to deploy and use CXRReportGen healthcare AI ..."
[2]: https://ai.azure.com/catalog/models/CxrReportGen?utm_source=chatgpt.com "AI Model Catalog | Microsoft Foundry Models"
[3]: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageinsight?utm_source=chatgpt.com "How to use MedImageInsight healthcare AI model ..."
[4]: https://ai.azure.com/catalog/models/MedImageInsight?utm_source=chatgpt.com "AI Model Catalog | Microsoft Foundry Models"
[5]: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/healthcare-ai/deploy-medimageparse?utm_source=chatgpt.com "How to use MedImageParse healthcare AI models ..."
[6]: https://ai.azure.com/catalog/models/MedImageParse3D?utm_source=chatgpt.com "MedImageParse 3D"
[7]: https://developers.google.com/health-ai-developer-foundations/cxr-foundation/model-card?utm_source=chatgpt.com "CXR Foundation model card | Health AI Developer ..."
[8]: https://huggingface.co/google/cxr-foundation?utm_source=chatgpt.com "google/cxr-foundation"
[9]: https://github.com/Google-Health/cxr-foundation?utm_source=chatgpt.com "Google-Health/cxr-foundation"
[10]: https://catalog.ngc.nvidia.com/orgs/nvidia/teams/med/models/clara_xray_classification_chest_no_amp?utm_source=chatgpt.com "clara_xray_classification_chest_..."
[11]: https://docs.nvidia.com/clara-holoscan/archive/clara-deploy-0.8.1-ea/sdk/applications/operators/ai/app_chestxray/public/docs/readme.html?utm_source=chatgpt.com "10.14. Chest X-ray Classification Operator"
[12]: https://catalog.ngc.nvidia.com/orgs/nvidia/teams/clara/containers/ai-chestxray?utm_source=chatgpt.com "Clara Deploy AI Chest X-Ray [Deprecated]"
[13]: https://www.qure.ai/product/qxr?utm_source=chatgpt.com "qXR AI enabled comprehensive Chest X-ray reporting tool"
[14]: https://www.lunit.io/en/products/cxr?utm_source=chatgpt.com "Lunit INSIGHT CXR"
[15]: https://azuremarketplace.microsoft.com/en-us/marketplace/apps/unit-io-5280231.lunit-insight-cxr?tab=overview&utm_source=chatgpt.com "Lunit INSIGHT CXR - Microsoft Azure Marketplace"
[16]: https://annalise.ai/annalise-triage/?utm_source=chatgpt.com "Annalise Triage"
[17]: https://healthairegister.com/products/annalise-cxr?utm_source=chatgpt.com "Annalise Enterprise CXR"
[18]: https://www.rcr.ac.uk/our-services/artificial-intelligence-ai/ai-registry/annalise-enterprise-cxr/?utm_source=chatgpt.com "Annalise Enterprise CXR"
[19]: https://github.com/mlmed/torchxrayvision?utm_source=chatgpt.com "TorchXRayVision: A library of chest X-ray datasets and ..."
[20]: https://huggingface.co/StanfordAIMI/CheXagent-8b?utm_source=chatgpt.com "StanfordAIMI/CheXagent-8b"
[21]: https://huggingface.co/Alhdrawi/x_alhdrawi?utm_source=chatgpt.com "Alhdrawi/x_alhdrawi"