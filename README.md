# PRODIGY_GA_01: GPT-2 Text Generation Fine-Tuning

This repository contains my official submission for **Task 1** of my Generative AI Internship at Prodigy InfoTech. 

🚀 Project Overview
The goal of this task is to take OpenAI's pre-trained **GPT-2 model** and fine-tune it using PyTorch and Hugging Face's `transformers` library on a custom text dataset. This allows the model to learn and mimic the specific style, structure, and tone of the training text.

 🧠 Theory Learned
For Generative AI engineering, understanding the underlying mechanics is essential:
- **Causal Language Modeling (CLM):** GPT-2 is an autoregressive model. It evaluates text token-by-token and predicts the most statistically logical next word based entirely on the preceding context.
- **Fine-Tuning:** Rather than training a massive model from scratch (pre-training), we take a model that already understands general English grammar and adjust its internal weights so it specializes in a unique niche or style.
- **Tokenization:** Converting raw text strings into numerical IDs (tokens) that a neural network's attention mechanisms can process.

🛠️ Technology Stack
- Python 3
- PyTorch
- Hugging Face (`transformers`, `datasets`)
- Google Colab (T4 GPU Accelerated Runtime)
