¡claro! aquí tienes una **lista unificada de técnicas** que aparecen a lo largo de todos los papers que recopilamos (arquitecturas, trucos de entrenamiento, mecanismos de atención/explicabilidad, etc.). La agrupo por categorías para que sea más usable.

---

## Arquitecturas / familias de modelos

* **CNN** (con variantes: **ResNet-50/38**, **DenseNet-121/169**, **MobileNetV2**)
* **RNN** (incluye **LSTM**)
* **HRNN** (RNN jerárquica: decodificación **oración→palabra**)
* **Capsule Networks** (p. ej., *Dense Capsule Nets*)
* **Autoencoders** (p. ej., **Sparse Autoencoders – SAE**)
* **Transformers** (visión y multimodales):

  * **ViT** (Vision Transformer), **Swin Transformer**
  * **VLMs** tipo **CLIP** (BiomedCLIP, PMC-CLIP), **OpenFlamingo/Flamingo**, **LLaVA/LLaVA-Med**
  * Modelos específicos: **MAIRA-1/2**, **CheXagent**, **MedVersa**, **RadFM**, **RaDialog**
  * **LT-ViT** (con **label tokens**)
  * **LLM** + visión (e.g., **Vicuna** como backend de lenguaje)

## Métodos para generación de reportes / VQA

* **Report generation**: **MAIRA**, **RECAP** (razonamiento temporal), **RaDialog**, **LLM-CXR**
* **Retrieval-based report generation** (selección de informes reales vía *image-text matching*)
* **Hybrid Retrieval-Generation (HRGR)** con **RL**
* **Visual Instruction Tuning** (VQA/assistant médicos, p.ej., **PMC-VQA**, **LLaVA-Med**)

## Mecanismos de atención / pooling / tokens

* **Attention guiada global+local** (AG-CNN)
* **Anatomy-aware attention (A³)**
* **Location-aware / spatial priors**
* **Label tokens** (LT-ViT) y **image↔label attention**
* **GAP** (Global Average Pooling), **PWAP** (Probabilistic Weighted Average Pooling)
* **CSRA** (Class-Specific Residual Attention)

## Localización débil / explicabilidad

* **CAM / Grad-CAM** (mapas de activación de clase)
* **Clasificación + localización débil** (multi-tarea con pocas cajas)
* **Explicabilidad basada en regiones** (priors anatómicos / *location-aware*)

## Aprendizaje y preentrenamiento

* **Contrastive learning** (estilo **CLIP**)
* **Self-supervised ViT** (**DINO** en RAD-DINO)
* **Instruction tuning** (LLMs/VLMs biomédicos)
* **Zero-shot / few-shot** (CLIP/Med-Flamingo)
* **Transfer learning** (TL)
* **Knowledge Distillation** (tamaño de la FC, *teacher→student*)
* **Temporal pairing / temporal priors** (usar **estudio previo vs. actual**)
* **Long-tailed learning** (RadDiag: clases desbalanceadas/extensas)

## Pérdidas / objetivos / optimización

* **Focal loss** (y variantes ponderadas)
* **AUC-maximization loss** (DeepAUC)
* **Label smoothing / label hierarchy** (dependencias jerárquicas entre etiquetas)
* **Reinforcement Learning** (p. ej., HRGR; **recompensas semánticas** con **RadGraph**)
* **Semantic rewards** (RadGraph para factualidad)

## Recuperación / grounding / control de alucinaciones

* **CBIR** (*Content-Based Image Retrieval* para casos similares)
* **Retrieval-augmented** (ChatCAD+, report retrieval *X-REM*)
* **Grounded generation** (MAIRA-2; **RadFact**)
* **Filtro de “prior inexistente”** (QC con **GPT-3/FilBERT**)

## Datos, etiquetado y evaluación

* **Etiquetado con incertidumbre** (CheXpert: U-Ones / U-Zeros / Ignore)
* **Benchmarks/datasets**: ChestX-ray8/14, **CheXpert**, **MIMIC-CXR**, **VinDr-CXR**, **MS-CXR-T**, **RadBench**
* **Métricas clínicas estructuradas** (p. ej., **RadGraph**/**RadFact** para factualidad)

## Arquitecturas/operadores eficientes

* **Multi-Kernel Depthwise Convolution** (MobileNetV2 con *multi-kernel*)
* **Ensamblados** (CNN/VLM para leaderboard o robustez)

## Aumento / síntesis de datos

* **Augmentación clásica** (rotaciones/crops, etc.)
* **GAN-based aug** (p. ej., **DCGAN** para ampliar datos en CBIR+CNN)

---

Si quieres, puedo convertir esto en un **glosario** con 1-2 líneas por técnica y enlaces a los papers donde aparece cada una.
