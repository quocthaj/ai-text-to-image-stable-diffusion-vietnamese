# 🇻🇳 Vietnamese Stable Diffusion Dataset

> A curated Vietnamese caption dataset for training and fine-tuning Stable Diffusion models.

---

## 🚀 Overview

Most text-to-image models like Stable Diffusion are primarily trained on English data.  
This project aims to:

- Build a high-quality **Vietnamese caption dataset**
- Improve **text-to-image generation for Vietnamese language**
- Serve as a foundation for **Computer Vision & NLP research**

---

## 📂 Project Structure
.
├── dataset/
│ ├── images/ # Training images
│ ├── captions_vi.txt # Vietnamese captions
│ ├── captions_en_vi.txt # Bilingual captions
│ └── metadata.jsonl # Training-ready format
│
├── scripts/
│ └── convert.py # Data preprocessing script
│
├── notebooks/
│ └── train_colab.ipynb # Training notebook (Google Colab)
│
├── examples/
│ └── sample.png # Generated samples
│
├── README.md
└── .gitignore


---

## 🧠 Dataset

The dataset includes:

- Real-world images
- Vietnamese captions describing image content
- Converted metadata in `.jsonl` format for training

### Example:

```json
{"file_name": "0001.jpg", "text": "A cat lying on a sofa"}
⚙️ Usage
1. Clone repository
git clone https://github.com/your-username/your-repo.git
cd your-repo
2. Preprocess dataset
python scripts/convert.py
3. Train on Google Colab

Click below to open the training notebook:

👉 Open in Colab

🖼️ Results

Example outputs from the trained model:
