<div align="center">

# 🧠 Amnesia Lab
### Diagnose Your Model's Memory Loss.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=PyTorch&logoColor=white)](https://pytorch.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

**Amnesia Lab** is an interactive fullstack benchmark that measures, visualizes, and explains **catastrophic forgetting** in neural networks across multiple Continual Learning (CL) algorithms.

[Explore the Code](#-project-structure) · [View Metrics](#-evaluation-metrics) · [Report Bug](#)

</div>

---

## 📖 About The Project

When a neural network learns Task 2, it often *forgets* Task 1 — a phenomenon called **catastrophic forgetting** (model amnesia). 

**Amnesia Lab** puts different learning strategies head-to-head so you can see exactly which algorithm retains memory best, and why. It is a complete end-to-end pipeline with a Python/FastAPI backend for training/evaluating models and a React frontend for beautiful data visualization.

> **Goal:** A CPU-friendly, practice-oriented benchmark to compare Continual Learning algorithms without needing enterprise-level infrastructure.

---

## 🔬 Algorithms Under the Microscope

| Algorithm | Description | Expected Forgetting |
| :--- | :--- | :--- |
| **Naive Fine-Tuning** | Trains sequentially without any memory mechanism. | 🔴 High (Worst) |
| **EWC** (Elastic Weight Consolidation) | Penalizes changes to weights that were important for previous tasks. | 🟡 Medium |
| **LwF** (Learning without Forgetting) | Uses knowledge distillation to retain old task outputs. | 🟡 Medium |
| **Replay Buffer** | Stores a subset of old data and replays it during new training. | 🟢 Low |
| **Joint Training** | Trains on all tasks simultaneously (Multi-task Oracle). | 🟢 None (Upper Bound) |

---

## 🛠️ Tech Stack

**Frontend**
- React 18 (Vite)
- TailwindCSS (Styling)
- Recharts (Data Visualization)
- Framer Motion (Animations)

**Backend & Core ML**
- FastAPI (REST API)
- PyTorch (CPU-optimized deep learning)
- SQLAlchemy + SQLite (Database & ORM)
- Pydantic v2 (Data Validation)

**AI Integration**
- Google Gemini API (Auto-generates explanations for why forgetting occurred)

**Datasets Supported**
- MNIST
- Fashion-MNIST
- Split-CIFAR-10

---

## 📊 Evaluation Metrics

The benchmark calculates and visualizes the following standard CL metrics:
- **Accuracy Matrix (R[i][j]):** Accuracy on task \(j\) after learning task \(i\).
- **BWT (Backward Transfer):** How much new learning impacts old knowledge.
- **FWT (Forward Transfer):** How much old knowledge helps new learning.
- **Forgetting Measure:** The drop in performance for a task after learning subsequent tasks.
- **Final Average Accuracy:** Overall model performance across all tasks at the end.

---

## 🚀 Quick Start (Local Setup)

### 1. Clone the Repository
```bash
git clone https://github.com/vishakha2121/amnesia-lab.git
cd amnesia-lab


cd backend
python -m venv venv
# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
# source venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload


# Open a new terminal
cd frontend
npm install
npm run dev