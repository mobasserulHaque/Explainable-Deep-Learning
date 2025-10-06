[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mobasserulHaque/Explainable-Deep-Learning/blob/main/Assignment5_Explainable_Deep_Learning.ipynb)

## 🧾 Attribution (Use of AI Citation)  

> This README was generated with assistance from an **AI system (GPT-5 Thinking)** and subsequently reviewed/edited by the author, who is responsible for the final content.  

# Explainable-Deep-Learning
To investigate model explainability in computer vision and apply GradCAM

# ♻️ Explainable Deep Learning: Grad-CAM Analysis on Recycling Classification

## 🧠 Project Overview

This project explores **Explainable AI (XAI)** techniques applied to a **computer vision task** focused on **recycling classification** — identifying recyclable materials such as plastic, metal, paper, and cardboard.  
The goal is to visualize **what regions of an image a pretrained deep learning model focuses on** during its predictions, using **Grad-CAM** and its **variants**.

Explainability in this domain is particularly important because models used in automated recycling or environmental systems must base their decisions on **material properties** (texture, reflectivity, shape) rather than **irrelevant cues** like logos or text.


## 🧩 Objectives

- Use a **pretrained ResNet-50** model to analyze real-world recyclable object images.  
- Apply **Grad-CAM**, **Grad-CAM++**, and **Eigen-CAM** to visualize model attention.  
- Compare the attention maps across methods.  
- Reflect on whether the model attends to meaningful cues.  
- Discuss why explainability is critical for sustainability and trustworthy AI.

## ⚙️ Implementation

**Model:** ResNet-50 pretrained on ImageNet  
**Library:** [`pytorch-grad-cam`](https://github.com/jacobgil/pytorch-grad-cam)  
**Dataset:** [Garbage Classification Dataset (Kaggle)](https://www.kaggle.com/datasets/mostafaabla/garbage-classification)  
**Environment:** Google Colab (Python 3, CUDA-enabled GPU)

### Steps
1. Installed dependencies (`torch`, `torchvision`, `grad-cam`, `matplotlib`).
2. Loaded a curated subset of 8 images (2 each for plastic, metal, paper, cardboard).
3. Applied:
   - **Grad-CAM**
   - **Grad-CAM++**
   - **Eigen-CAM**
4. Generated visual heatmaps and compared localization patterns.
5. Analyzed results and reflected on explainability insights.


## 📊 Results and Visualizations

Below are examples of Grad-CAM visualizations showing how the pretrained ResNet-50 attends to different regions of recyclable objects.

### Plastic
| Original | Grad-CAM | Grad-CAM++ | Eigen-CAM |
|-----------|-----------|------------|------------|
| ![plastic381](output/plastic381_cams.png) |  |  |  |
| ![plastic726](output/plastic726_cams.png) |  |  |  |

### Metal
| Original | Grad-CAM | Grad-CAM++ | Eigen-CAM |
|-----------|-----------|------------|------------|
| ![metal632](output/metal632_cams.png) |  |  |  |
| ![metal63](output/metal63_cams.png) |  |  |  |

### Paper
| Original | Grad-CAM | Grad-CAM++ | Eigen-CAM |
|-----------|-----------|------------|------------|
| ![paper389](output/paper389_cams.png) |  |  |  |
| ![paper713](output/paper713_cams.png) |  |  |  |

### Cardboard
| Original | Grad-CAM | Grad-CAM++ | Eigen-CAM |
|-----------|-----------|------------|------------|
| ![cardboard586](output/cardboard586_cams.png) |  |  |  |
| ![cardboard361](output/cardboard361_cams.png) |  |  |  |


## 🔍 Comparative Analysis

Across categories, distinct behavior emerged:

- **Grad-CAM** produced broad, class-specific heatmaps highlighting discriminative regions.
- **Grad-CAM++** offered sharper localization, isolating small text and edges.
- **Eigen-CAM** emphasized overall object shape and geometry.

For example:
- The **milk jug (plastic)** and **soda can (metal)** focused heavily on **printed labels**.
- The **aluminum tray** showed appropriate focus on **metallic ridges**.
- The **paper flyers** triggered attention on **text layout and logos** rather than material texture.

This revealed how pretrained models often rely on **dataset biases** (like branding or color contrast) rather than physical material cues.


## 💬 Reflection

Through these explainability methods, I observed that the model’s decisions are not always grounded in meaningful features.  
In recycling, such behavior could cause misclassification — e.g., bottles without logos being misidentified.  

This project highlighted how **explainability tools like Grad-CAM** can:
- Expose hidden biases in pretrained models.
- Help engineers design better datasets and training pipelines.
- Promote transparency in AI systems deployed for sustainability.

**Next Steps:**
- Fine-tune the model on recycling-specific data.
- Re-run CAM visualizations post fine-tuning.
- Measure whether focus shifts from labels/logos to texture and material features.

## 🧾 Repository Structure

```
Explainable_Deep_Learning/
│── output   
│── Assignment5_Explainable_Deep_Learning.ipynb 
│── README.md                            
```

## 🧠 Key Takeaways

- Grad-CAM variants offer complementary perspectives:  
  **Grad-CAM = broad**, **Grad-CAM++ = precise**, **Eigen-CAM = global structure**.
- Explainability bridges the gap between *what* a model predicts and *why* it predicts it.  
- Transparency and trust are vital for AI systems influencing environmental and social domains.


## 📚 References

- Selvaraju et al., *Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization* (2017).  
- Chattopadhyay et al., *Grad-CAM++: Improved Visual Explanations for Deep Convolutional Networks* (2018).  
- Jacob Gildenblat, [pytorch-grad-cam library](https://jacobgil.github.io/pytorch-gradcam-book/introduction.html).  
- Kaggle Dataset: *Garbage Classification* by Mostafa Abla.

## 🚀 How to Run in Google Colab

1. **Open in Colab:**  
   Click the **“Open in Colab”** badge at the top of this README or open the badge in the notebook directly from repository.

2. **Install Dependencies:**
   ```bash
   !pip install torch torchvision grad-cam matplotlib
   ```

3. **Run all cells sequentially**
   The notebook automatically loads the pretrained ResNet-50 model.
   
   It samples images from the **Garbage Classification** (Kaggle) dataset (or uses your uploaded images).
   
   Generated `Grad-CAM`, `Grad-CAM++`, and `Eigen-CAM` visualizations are saved to
   `/content/cam_outputs` when running in Colab (or to output/ if running locally).

4. **View outputs**

   Preview the visualizations directly inside Colab (inline display), or

   Open the output/ folder in this repository (same directory as README.md) to view the saved PNG files.