<h1 align="center">Hi, I'm Vaibhav Singh 👋</h1>
<p align="center">
  <b>ML engineer · speech & language AI for Indian languages · computer vision · LLM fine-tuning & RAG</b><br/>
  Delhi/Bengaluru, India
</p>

<p align="center">
  <a href="https://drive.google.com/file/d/165sVX7MGc07jDbPJAB9auPGIB2jqpMXj/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-PDF-2E7D32?style=flat-square&logo=readthedocs&logoColor=white"/></a>
  <a href="https://vvishus.github.io"><img src="https://img.shields.io/badge/Portfolio-vvishus.github.io-111?style=flat-square&logo=githubpages&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/vaibhav-singh-bb6490207"><img src="https://img.shields.io/badge/LinkedIn-Vaibhav%20Singh-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:vvishus1717@gmail.com"><img src="https://img.shields.io/badge/Email-vvishus1717%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>
  <a href="https://leetcode.com/VVISHUS/"><img src="https://img.shields.io/badge/LeetCode-VVISHUS-FFA116?style=flat-square&logo=leetcode&logoColor=black"/></a>
</p>

---

I build models and the pipelines around them, from data preparation through training and evaluation to a working app. Lately that has meant **speech recognition, speech synthesis and machine translation for Indian languages**, **text-prompted image segmentation**, and **parameter-efficient LLM fine-tuning**. I measure results against a baseline and write up what worked, what failed and why.

### 🔭 Selected work

| Project | What it is | Result / stack |
|---|---|---|
| [**Momentum**](https://github.com/VVISHUS/Momentum) | Native macOS app that turns meeting notes, transcripts and whiteboard photos into tasks. A Gemini agent assigns owners and tracks who is blocked on whom, and you approve every change | Swift / SwiftUI · Gemini agent |
| [**ORIGIN_Prompted_Segmentation**](https://github.com/VVISHUS/ORIGIN_Prompted_Segmentation) | Fine-tuned CLIPSeg that segments *cracks* and *taping areas* in drywall photos from a text prompt | **mIoU 0.612** (zero-shot: 0.244) · PyTorch |
| [**AI_4_bharat_MT_FT**](https://github.com/VVISHUS/AI_4_bharat_MT_FT) | LoRA fine-tuning of IndicTrans2 (200M) for English → Marathi on Samanantar | Evaluated on FLORES-200 · PEFT, HF |
| [**Smart_Data_Sol_RAG**](https://github.com/VVISHUS/Smart_Data_Sol_RAG) | RAG over Apple's 10-Q: text, tables *and* figures, with page citations | **19/20** on a fixed eval set · Gemini, Streamlit |
| [**Teeth segmentation & whitening**](https://github.com/VVISHUS/Teeth-segmentation-whitening-training_inference-pipeline) | Compact attention U-Net for teeth segmentation, followed by whitening in LAB colour space | 76 MB model vs 200 MB+ baselines |
| [**hiring-assistant-chatbot**](https://github.com/VVISHUS/hiring-assistant-chatbot) | AI interviewer that generates screening questions from a JD and evaluates candidates | Gemini + Hyperbolic failover |
| [**Knowledge_Graph_Visualizer**](https://github.com/VVISHUS/Knowledge_Graph_Visualizer) | Turns documents (PDF, DOCX, PPT, TXT) into interactive knowledge graphs | Streamlit, LLM extraction |
| [**AI_Decomposer_DND_TODO_App**](https://github.com/VVISHUS/AI_Decomposer_DND_TODO_App) · [live](https://ai-decomposer-dnd-todo-app.vercel.app) | Breaks goals into subtasks with an LLM and shows them on a drag-and-drop Kanban board | React, FastAPI, multi-LLM |
| [**Datetime fine-tuning (Llama 3.2 3B)**](https://github.com/VVISHUS/Datetime-Conversion-Fine-tuning-llama-3.2-3B-Instruct-) | Converts phrases like "next Friday evening" into ISO 8601 JSON | Unsloth, QLoRA |

<details>
<summary><b>More projects</b></summary>

- [Trade_Signal_RT](https://github.com/VVISHUS/Trade_Signal_RT): algo-trading signals from 30+ indicators and a Random Forest model, with backtesting and export to Google Sheets
- [hotel_booking_RAG_QnA](https://github.com/VVISHUS/hotel_booking_RAG_QnA): analytics and natural-language Q&A over booking data (SQLite, ChromaDB, LLaMA2 / Gemini)
- [LLAMA-PEFT-fine-tuning](https://github.com/VVISHUS/LLAMA-PEFT-fine-tuning): Llama 3 LoRA SFT with Unsloth and TRL
- [Bank_fraud_detection_DS](https://github.com/VVISHUS/Bank_fraud_detection_DS): XGBoost fraud detection with 96.7% recall
- [basic-torch-training-pipelne](https://github.com/VVISHUS/basic-torch-training-pipelne): hand-gesture classifier comparing ResNet-18 and MobileNet-V2
- [AID-for-SPEECH-and-HEARING-impaired](https://github.com/VVISHUS/AID-for-SPEECH-and-HEARING-impaired): real-time speech and text to Indian Sign Language animation
- [BCI_games](https://github.com/VVISHUS/BCI_games): games played with head movements and facial gestures (Emotiv EPOC+)
- [CL_SRV_Passbook](https://github.com/VVISHUS/CL_SRV_Passbook): bank client–server simulation using C sockets
- [PROJ_1_Atomic_C](https://github.com/VVISHUS/PROJ_1_Atomic_C): periodic-table lookup in C, my first college project

</details>

### 🛠 Tools I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/W%26B-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)

LoRA / QLoRA · Unsloth · TRL · CLIPSeg · U-Net · ChromaDB · RAG · Gemini / Claude / OpenAI APIs · ASR / TTS / MT

---

<p align="center"><sub>More on my <a href="https://vvishus.github.io">portfolio</a> · earlier site: <a href="https://main--vvishus.netlify.app/">vvishus.netlify.app</a></sub></p>
