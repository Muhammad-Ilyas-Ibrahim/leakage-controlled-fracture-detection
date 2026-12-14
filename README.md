# Leakage-controlled bone fracture detection and segmentation on FracAtlas

Code for the paper *A Leakage-Controlled Two-Stage Framework for Bone Fracture Detection and Segmentation in Radiographs: Augmentation Order, Shortcut Learning and Duplicate Images*.

## Notebooks

| Notebook | What it does |
|---|---|
| `01_detection_protocol_A.ipynb` | CBAM-ResNet50 and EfficientNet-B3 on the original, imbalanced split (Protocol A) |
| `02_detection_protocol_B.ipynb` | Same models on a balanced set made by augmentation after the split (Protocol B) |
| `03_detection_protocol_C_reference.ipynb` | Augmentation before the split (Protocol C). Leaky by design, kept only as a reference |
| `04_evaluation.ipynb` | Scores Protocols A and B on the same 604 test radiographs, duplicate audit, shortcut test |
| `05_segmentation.ipynb` | Attention-gated ResNet50 U-Net for fracture masks |

Run order: 01, 02, then 04 (it needs the weights of 01 and 02). 03 and 05 are independent.

## Data

FracAtlas (Abedeen et al., *Scientific Data* 2023, doi:10.1038/s41597-023-02432-4). The images are not redistributed here.
The notebooks were run on Kaggle with these inputs:

- FracAtlas with unreadable files removed: `[Kaggle dataset link]`
- Balanced copy used by Protocol C: `[Kaggle dataset link]`

## Results and weights

`results/` holds the split manifests (partition and SHA-256 hash of every file), per-image test predictions and the result tables behind the paper.
Trained weights are archived at `[Zenodo DOI]`.

## Environment

Kaggle notebooks with one GPU, Python 3.12. Detection: PyTorch, torchvision, timm, scikit-learn, SciPy, pytorch-grad-cam. Segmentation: TensorFlow 2 with Keras, Albumentations.

## Citation

`[paper reference once published]`

## Licence

MIT for the code. FracAtlas keeps its own licence.
