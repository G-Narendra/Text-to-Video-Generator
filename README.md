# 🎬 Text-to-Video Generator
### AI-Powered Video Synthesis using Diffusion Models

<p align="center">
<img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge">
<img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge">
<img src="https://img.shields.io/badge/HuggingFace-Diffusers-FCC624?style=for-the-badge">
<img src="https://img.shields.io/badge/Model-1.7B%20Parameters-purple?style=for-the-badge">
<img src="https://img.shields.io/badge/Platform-Colab%20%7C%20Local-green?style=for-the-badge">
</p>

---

## 🚀 Project Overview

The **Text-to-Video Generator** transforms natural language prompts into short AI‑generated videos using advanced diffusion models.

**Example prompt:**

> “A cinematic sunset over mountains with flying birds”

### This project demonstrates:
- Multimodal AI (Text → Video)  
- Diffusion-based video generation  
- Modular ML pipeline design  
- Real-world deployment structure  
- GPU‑accelerated inference  

---

## 🧠 Tech Stack

| Category | Tools |
|---------|-------|
| **Language** | Python 3.10+ |
| **Deep Learning** | PyTorch |
| **Generative AI** | HuggingFace Diffusers |
| **Model** | damo-vilab/text-to-video-ms-1.7b |
| **Media Processing** | ImageIO |
| **Environment** | Virtualenv / Conda |
| **Platform** | Local Machine / Google Colab |

---

## 📁 Project Structure
text_to_video_generator/
├── models/
│   ├── diffusion_pipeline.py
│   ├── text_encoder.py
│   └── video_generator.py
├── utils/
│   ├── config.py
│   ├── video_utils.py
│   └── prompt_utils.py
├── notebooks/
│   └── inference_demo.py
├── outputs/
│   └── generated_videos/
├── requirements.txt
└── README.md


---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository
git clone https://github.com/G-Narendra/Text-to-Video-Generator.git
cd Text-to-Video-Generator


### 2️⃣ Create Virtual Environment
python -m venv venv

**Activate it:**

**Windows**
venv\Scripts\activate

**Mac/Linux**
source venv/bin/activate

### 3️⃣ Install Dependencies
pip install -r requirements.txt

---

## ▶️ Run the Project

python notebooks/inference_demo.py

Generated videos will be saved in:

outputs/generated_videos/

---

## ⚠️ Important Notes

### 🔸 GPU Recommended
- Model size: ~13GB  
- CPU inference takes 5–10 minutes per video  

### 🔸 CPU Users
- FP32 mode is used automatically  
- Expect slower generation  

---

## 🧪 Sample Prompt

prompt = "A cinematic sunset over mountains with flying birds"

---

## 🧠 Model Used

**damo-vilab/text-to-video-ms-1.7b**  
A diffusion-based text-to-video model capable of generating short, coherent video clips.

---

## 🚀 Future Improvements

- GPU optimization  
- Streamlit / Gradio UI  
- Real-time preview  
- Cloud deployment (Colab / HF Spaces)  
- Multi-prompt batch generation  

## Engineering Decisions & Challenges Solved

| Challenge | Decision | Why |
|---|---|
| Video generation requires significant GPU memory | Preloaded pipeline with configurable dtype (float16/bfloat16) and VAE slicing | Reduces peak VRAM usage from 16GB+ to ~8GB by processing frames in slices |
| Long prompts cause the model to lose coherence | Prompt truncation with smart token budgeting — preserves critical keywords at the front | Diffusion models attend most strongly to early tokens; truncating from the end preserves meaning |
| Generated videos have inconsistent frame rates | Standardized FPS output with configurable interpolation | Consistent frame rate ensures compatibility with standard video players and editing tools |
| Cold-start time for model loading is 30+ seconds | Preloaded pipeline singleton — loaded once, reused across all generation requests | Users shouldn't wait 30s for the second request; one-time loading cost is acceptable |

---

## 👨‍💻 Author

**Narendra (G‑Narendra)**  
AI | ML | Python | Full Stack | GenAI Enthusiast  

GitHub: https://github.com/G-Narendra

