# Smart Agriculture | Plant Disease Recognition

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-Interactive_Demo-F97316) ![Computer Vision](https://img.shields.io/badge/Computer_Vision-Image_Classification-2563EB)

A computer vision coursework project investigating plant leaf disease classification and a practical inference interface. It includes the evaluation notebook and a PyTorch VGG-style classifier served through Gradio.

## Inference architecture

```mermaid
flowchart LR
 A[Leaf image] --> B[Resize 224x224 and normalize]
 B --> C[VGG-style CNN]
 C --> D[Softmax across 15 classes]
 D --> E[Top-3 predictions]
 D --> F[Class-indexed guidance]
```

The committed class map includes healthy and diseased pepper, potato and tomato leaves across **15 classes**. The project documentation identifies PlantVillage as the training dataset. The evaluation notebook is provided for the experimental model comparisons; the live app does not automatically train models or generate Grad-CAM heatmaps.

## Repository map

| Path | Purpose |
|---|---|
| [Evaluation notebook](plant-disease-final-project-evaluation.ipynb) | Model training/evaluation experiments |
| [app.py](app.py) | VGG-style model definition, preprocessing and Gradio interface |
| [class_names.json](class_names.json) | Class order used by the model |
| [model_from_scratch.pth](model_from_scratch.pth) | Git LFS-tracked checkpoint (~104 MB) |

## Reproduce inference

```bash
git lfs install
git lfs pull
pip install torch torchvision gradio Pillow numpy
```

Before running, replace the two absolute Windows paths in `app.py` with local paths to `class_names.json` and `model_from_scratch.pth`. Confirm the checkpoint has been downloaded, not just the LFS pointer. Then run `python app.py` and open the displayed Gradio URL. The existing app enables a share link; use `share=False` for private local testing. The supplied requirements file needs PyTorch/torchvision for this inference script.

## Evaluation and limitations

Inspect the notebook's saved training/evaluation outputs for model performance. Its large size prevented independent verification of the reported scores during the documentation review, so this README deliberately does not assert a specific accuracy. Controlled leaf images do not represent every field condition, crop or disease. The hardcoded class guidance is informational; confirm diagnosis with a qualified agronomist before taking action.

[License](LICENSE.md)
