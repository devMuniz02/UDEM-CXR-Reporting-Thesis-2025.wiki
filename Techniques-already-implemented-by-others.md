---

## Model architectures / families

* **Convolutional Neural Networks (CNNs)**

  * Used in:

    * ChestX-ray8 (ResNet-50 baselines) — [https://openaccess.thecvf.com/content\_cvpr\_2017/papers/Wang\_ChestX-ray8\_Hospital-Scale\_Chest\_CVPR\_2017\_paper.pdf](https://openaccess.thecvf.com/content_cvpr_2017/papers/Wang_ChestX-ray8_Hospital-Scale_Chest_CVPR_2017_paper.pdf)
    * CheXNet (DenseNet-121) — [https://arxiv.org/abs/1711.05225](https://arxiv.org/abs/1711.05225)
    * Comparison study: ResNet-38 + metadata — [https://www.nature.com/articles/s41598-019-42294-8](https://www.nature.com/articles/s41598-019-42294-8)
    * MobileNetV2 + Multi-Kernel Depthwise Convolution — [https://ieeexplore.ieee.org/document/9034018](https://ieeexplore.ieee.org/document/9034018)

* **ResNet (e.g., ResNet-50/38)**

  * Used in:

    * ChestX-ray8 baselines — [https://openaccess.thecvf.com/content\_cvpr\_2017/papers/Wang\_ChestX-ray8\_Hospital-Scale\_Chest\_CVPR\_2017\_paper.pdf](https://openaccess.thecvf.com/content_cvpr_2017/papers/Wang_ChestX-ray8_Hospital-Scale_Chest_CVPR_2017_paper.pdf)
    * ResNet-38 + metadata CXR study — [https://www.nature.com/articles/s41598-019-42294-8](https://www.nature.com/articles/s41598-019-42294-8)

* **DenseNet (e.g., DenseNet-121/169)**

  * Used in:

    * CheXNet — [https://arxiv.org/abs/1711.05225](https://arxiv.org/abs/1711.05225)
    * MURA baseline (DenseNet-169) — [https://arxiv.org/abs/1712.06957](https://arxiv.org/abs/1712.06957)
    * CheXNeXt (clinical comparison) — [https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002686](https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1002686)

* **MobileNetV2 (efficient CNN)**

  * Used in:

    * Multi-Kernel Depthwise Convolution for CXR — [https://ieeexplore.ieee.org/document/9034018](https://ieeexplore.ieee.org/document/9034018)

* **RNN**

  * Used in:

    * Hybrid Retrieval–Generation with RL (HRGR) — [https://arxiv.org/abs/1805.08298](https://arxiv.org/abs/1805.08298)
    * Learning to Read Chest X-rays: Recurrent Neural Cascade — [https://arxiv.org/abs/1603.08486](https://arxiv.org/abs/1603.08486)

* **LSTM**

  * Used in:

    * Learning to Diagnose from Scratch by Exploiting Dependencies Among Labels — [https://arxiv.org/abs/1710.10501](https://arxiv.org/abs/1710.10501)

* **Hierarchical RNN (HRNN)**

  * Used in:

    * Automatic Generation of Medical Imaging Diagnostic Report with Hierarchical RNN — [https://ieeexplore.ieee.org/document/8970668](https://ieeexplore.ieee.org/document/8970668)

* **Capsule Networks**

  * Used in:

    * Towards an Effective Model for Lung Disease Classification: Using Dense Capsule Nets — [https://www.sciencedirect.com/science/article/pii/S1568494622003702](https://www.sciencedirect.com/science/article/pii/S1568494622003702)

* **Sparse Autoencoders (SAE)**

  * Used in:

    * An X-Ray Is Worth 15 Features: Sparse Autoencoders for Interpretable Radiology Report Generation — [https://arxiv.org/abs/2410.03334](https://arxiv.org/abs/2410.03334)

* **Vision Transformer (ViT)**

  * Used in:

    * Exploring Scalable Medical Image Encoders (RAD-DINO) — [https://arxiv.org/abs/2401.10815](https://arxiv.org/abs/2401.10815)
    * LT-ViT: A Vision Transformer for Multi-label Chest X-ray Classification — [https://arxiv.org/abs/2311.07263](https://arxiv.org/abs/2311.07263)

* **Swin Transformer**

  * Used in:

    * SwinCheX: Multi-label Classification on Chest X-ray Images — [https://arxiv.org/abs/2206.04246](https://arxiv.org/abs/2206.04246)

* **CLIP-style Vision–Language Models (VLMs)**

  * Used in:

    * BiomedCLIP — [https://arxiv.org/abs/2303.00915](https://arxiv.org/abs/2303.00915)
    * PMC-CLIP — [https://arxiv.org/abs/2303.07240](https://arxiv.org/abs/2303.07240)
    * CheXzero — [https://www.nature.com/articles/s41551-022-00936-9](https://www.nature.com/articles/s41551-022-00936-9)

* **Multimodal assistants (OpenFlamingo/LLaVA-style)**

  * Used in:

    * LLaVA-Med — [https://arxiv.org/abs/2306.00890](https://arxiv.org/abs/2306.00890)
    * Med-Flamingo — [https://arxiv.org/abs/2307.15189](https://arxiv.org/abs/2307.15189)
    * CheXagent — [https://arxiv.org/abs/2401.12208](https://arxiv.org/abs/2401.12208)
    * MedVersa — [https://arxiv.org/abs/2405.07988](https://arxiv.org/abs/2405.07988)
    * Towards a Generalist Foundation Model for Radiology (RadFM) — [https://arxiv.org/abs/2308.02463](https://arxiv.org/abs/2308.02463)
    * RaDialog — [https://arxiv.org/abs/2311.18681](https://arxiv.org/abs/2311.18681)

* **Radiology-specialized LVLMs**

  * Used in:

    * MAIRA-1 — [https://arxiv.org/abs/2311.13668](https://arxiv.org/abs/2311.13668)
    * MAIRA-2: Grounded Radiology Report Generation — [https://arxiv.org/abs/2406.04449](https://arxiv.org/abs/2406.04449)

* **Label Tokens (image↔label attention)**

  * Used in:

    * LT-ViT — [https://arxiv.org/abs/2311.07263](https://arxiv.org/abs/2311.07263)

* **LLM + vision token bridge (e.g., VQ-GAN tokens)**

  * Used in:

    * LLM-CXR — [https://arxiv.org/abs/2305.11490](https://arxiv.org/abs/2305.11490)

---

## Report generation / VQA

* **Retrieval-based report generation**

  * Used in:

    * Multimodal Image–Text Matching Improves Retrieval-based Chest X-Ray Report Generation — [https://arxiv.org/abs/2303.17579](https://arxiv.org/abs/2303.17579)

* **Hybrid Retrieval–Generation with Reinforcement Learning**

  * Used in:

    * HRGR: Hybrid Retrieval-Generation Reinforced Agent — [https://arxiv.org/abs/1805.08298](https://arxiv.org/abs/1805.08298)

* **Visual Instruction Tuning**

  * Used in:

    * PMC-VQA — [https://arxiv.org/abs/2305.10415](https://arxiv.org/abs/2305.10415)
    * LLaVA-Med — [https://arxiv.org/abs/2306.00890](https://arxiv.org/abs/2306.00890)
    * LLaVA-Med (clinically accessible, small model) — [https://arxiv.org/abs/2403.08002](https://arxiv.org/abs/2403.08002)

* **Temporal reasoning / temporal pairing**

  * Used in:

    * RECAP: Dynamic Disease Progression Reasoning — [https://arxiv.org/abs/2310.13864](https://arxiv.org/abs/2310.13864)
    * Learning to Exploit Temporal Structure for Biomedical VLP (BioViL-T / MS-CXR-T) — [https://arxiv.org/abs/2301.04558](https://arxiv.org/abs/2301.04558)

---

## Attention / pooling / tokens

* **Anatomy-aware attention (A³) + PWAP**

  * Used in:

    * Anatomy-XNet: Anatomy-Aware CNN for Thoracic Disease Classification — [https://arxiv.org/abs/2106.05915](https://arxiv.org/abs/2106.05915)

* **Attention-guided global + local branches**

  * Used in:

    * Diagnose like a Radiologist: Attention Guided CNN (AG-CNN) — [https://arxiv.org/abs/1801.09927](https://arxiv.org/abs/1801.09927)

* **Location-aware priors (spatial priors)**

  * Used in:

    * Learning to Recognize Abnormalities with Location-Aware DenseNets — [https://arxiv.org/abs/1803.04565](https://arxiv.org/abs/1803.04565)

* **GAP (Global Average Pooling) + CAM**

  * Used in:

    * CheXNet — [https://arxiv.org/abs/1711.05225](https://arxiv.org/abs/1711.05225)

* **CSRA (Class-Specific Residual Attention)**

  * Used in:

    * MBRANet: Multi-branch Residual Attention Network — [https://www.nature.com/articles/s41598-024-62813-6](https://www.nature.com/articles/s41598-024-62813-6)

---

## Weak localization / explainability

* **CAM / Grad-CAM (explainability)**

  * Used in:

    * ChestX-ray8 baselines — [https://openaccess.thecvf.com/content\_cvpr\_2017/papers/Wang\_ChestX-ray8\_Hospital-Scale\_Chest\_CVPR\_2017\_paper.pdf](https://openaccess.thecvf.com/content_cvpr_2017/papers/Wang_ChestX-ray8_Hospital-Scale_Chest_CVPR_2017_paper.pdf)
    * CheXNet — [https://arxiv.org/abs/1711.05225](https://arxiv.org/abs/1711.05225)

* **Weakly supervised localization (limited boxes)**

  * Used in:

    * Thoracic Disease Identification and Localization with Limited Supervision — [https://arxiv.org/abs/1711.06373](https://arxiv.org/abs/1711.06373)

---

## Learning & pretraining

* **Contrastive learning (CLIP-style)**

  * Used in:

    * BiomedCLIP — [https://arxiv.org/abs/2303.00915](https://arxiv.org/abs/2303.00915)
    * PMC-CLIP — [https://arxiv.org/abs/2303.07240](https://arxiv.org/abs/2303.07240)

* **Self-supervised ViT (DINO)**

  * Used in:

    * Exploring Scalable Medical Image Encoders (RAD-DINO) — [https://arxiv.org/abs/2401.10815](https://arxiv.org/abs/2401.10815)

* **Instruction tuning (LLMs/VLMs)**

  * Used in:

    * CheXagent — [https://arxiv.org/abs/2401.12208](https://arxiv.org/abs/2401.12208)
    * LLaVA-Med — [https://arxiv.org/abs/2306.00890](https://arxiv.org/abs/2306.00890)
    * PMC-VQA — [https://arxiv.org/abs/2305.10415](https://arxiv.org/abs/2305.10415)

* **Zero-/few-shot learning**

  * Used in:

    * CheXzero — [https://www.nature.com/articles/s41551-022-00936-9](https://www.nature.com/articles/s41551-022-00936-9)
    * Med-Flamingo — [https://arxiv.org/abs/2307.15189](https://arxiv.org/abs/2307.15189)

* **Transfer learning**

  * Used in:

    * CheXNet — [https://arxiv.org/abs/1711.05225](https://arxiv.org/abs/1711.05225)
    * Determining Top FC Layer’s Hidden Neuron Count via Knowledge Distillation — [https://link.springer.com/article/10.1007/s10278-021-00518-2](https://link.springer.com/article/10.1007/s10278-021-00518-2)

* **Knowledge distillation**

  * Used in:

    * Determining Top FC Layer’s Hidden Neuron Count via Knowledge Distillation — [https://link.springer.com/article/10.1007/s10278-021-00518-2](https://link.springer.com/article/10.1007/s10278-021-00518-2)

* **Long-tailed learning**

  * Used in:

    * Large-scale Long-tailed Disease Diagnosis on Radiology Images — [https://arxiv.org/abs/2312.16151](https://arxiv.org/abs/2312.16151)

---

## Losses / objectives / optimization

* **AUC-maximization loss**

  * Used in:

    * Large-scale Robust Deep AUC Maximization (DeepAUC) — [https://ar5iv.org/abs/2012.03173](https://ar5iv.org/abs/2012.03173)

* **Label smoothing & hierarchical label modeling**

  * Used in:

    * Interpreting Chest X-Rays via CNNs that Exploit Hierarchical Dependencies — [https://arxiv.org/abs/1911.06475](https://arxiv.org/abs/1911.06475)

* **Reinforcement learning (policy optimization)**

  * Used in:

    * HRGR: Hybrid Retrieval-Generation Reinforced Agent — [https://arxiv.org/abs/1805.08298](https://arxiv.org/abs/1805.08298)
    * Improving the Factual Correctness of Radiology Report Generation with Semantic Rewards (RadGraph) — [https://arxiv.org/abs/2210.12186](https://arxiv.org/abs/2210.12186)

* **Semantic rewards (graph-based factuality)**

  * Used in:

    * Improving the Factual Correctness of Radiology Report Generation with Semantic Rewards (RadGraph) — [https://arxiv.org/abs/2210.12186](https://arxiv.org/abs/2210.12186)

---

## Retrieval / grounding / quality control

* **CBIR (content-based image retrieval)**

  * Used in:

    * Detection of pneumonia infection using CNN and CBIR (with DCGAN augmentation) — [https://link.springer.com/article/10.1007/s12652-021-03075-2](https://link.springer.com/article/10.1007/s12652-021-03075-2)

* **Retrieval-augmented assistance / report drafting**

  * Used in:

    * ChatCAD+: Towards a Universal and Reliable Interactive CAD using LLMs — [https://arxiv.org/abs/2305.15964](https://arxiv.org/abs/2305.15964)
    * Multimodal Image–Text Matching Improves Retrieval-based Chest X-Ray Report Generation — [https://arxiv.org/abs/2303.17579](https://arxiv.org/abs/2303.17579)

* **Grounded generation (factual anchoring)**

  * Used in:

    * MAIRA-2: Grounded Radiology Report Generation — [https://arxiv.org/abs/2406.04449](https://arxiv.org/abs/2406.04449)

* **Hallucination filtering / prior-mention quality control**

  * Used in:

    * Improving Radiology Report Generation Systems by Removing Hallucinated References to Non-existent Priors — [https://arxiv.org/abs/2210.06340](https://arxiv.org/abs/2210.06340)

---

## Data, labeling & evaluation

* **Uncertainty-aware labeling**

  * Used in:

    * CheXpert: A Large Chest Radiograph Dataset with Uncertainty Labels and Expert Comparison — [https://ojs.aaai.org/index.php/AAAI/article/view/3834](https://ojs.aaai.org/index.php/AAAI/article/view/3834)

* **Benchmarks / datasets**

  * Used in:

    * ChestX-ray8/14 (dataset + baselines) — [https://openaccess.thecvf.com/content\_cvpr\_2017/papers/Wang\_ChestX-ray8\_Hospital-Scale\_Chest\_CVPR\_2017\_paper.pdf](https://openaccess.thecvf.com/content_cvpr_2017/papers/Wang_ChestX-ray8_Hospital-Scale_Chest_CVPR_2017_paper.pdf)
    * CheXpert (dataset + baselines) — [https://ojs.aaai.org/index.php/AAAI/article/view/3834](https://ojs.aaai.org/index.php/AAAI/article/view/3834)
    * VinDr-CXR (dataset + baselines) — [https://arxiv.org/pdf/2012.15029](https://arxiv.org/pdf/2012.15029)
    * MS-CXR-T (BioViL-T) — [https://arxiv.org/abs/2301.04558](https://arxiv.org/abs/2301.04558)
    * RadBench (RadFM) — [https://arxiv.org/abs/2308.02463](https://arxiv.org/abs/2308.02463)

* **Clinical factuality metrics**

  * Used in:

    * Improving the Factual Correctness of Radiology Report Generation with Semantic Rewards (RadGraph) — [https://arxiv.org/abs/2210.12186](https://arxiv.org/abs/2210.12186)
    * MAIRA-2 + RadFact — [https://arxiv.org/abs/2406.04449](https://arxiv.org/abs/2406.04449)

---

## Efficient operators / ensembles

* **Multi-Kernel Depthwise Convolution**

  * Used in:

    * Learning to Recognize Chest-Xray Images Faster and More Efficiently Based on Multi-Kernel Depthwise Convolution — [https://ieeexplore.ieee.org/document/9034018](https://ieeexplore.ieee.org/document/9034018)

* **Model ensembles**

  * Used in:

    * CheXpert baseline ensemble (paper) — [https://ojs.aaai.org/index.php/AAAI/article/view/3834](https://ojs.aaai.org/index.php/AAAI/article/view/3834)
    * DeepAUC on CheXpert — [https://ar5iv.org/abs/2012.03173](https://ar5iv.org/abs/2012.03173)
    * Anatomy-XNet (leaderboard entry) — [https://arxiv.org/abs/2106.05915](https://arxiv.org/abs/2106.05915)

---

## Data augmentation / synthesis

* **Standard data augmentation**

  * Used in:

    * An Efficient Deep Learning Approach to Pneumonia Classification in Healthcare — [https://www.hindawi.com/journals/jhe/2019/4180949/](https://www.hindawi.com/journals/jhe/2019/4180949/)

* **GAN-based augmentation**

  * Used in:

    * Detection of pneumonia infection using CNN and CBIR (with DCGAN augmentation) — [https://link.springer.com/article/10.1007/s12652-021-03075-2](https://link.springer.com/article/10.1007/s12652-021-03075-2)

---
