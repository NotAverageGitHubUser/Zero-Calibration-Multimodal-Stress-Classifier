# Zero-Calibration-Multimodal-Stress-Classifier
🧠 Zero-Calibration Cross-Subject Multimodal Stress Classifier
Bridging the Lab-to-Home Domain Gap with DANN & Multimodal Late Fusion

📌 Project Overview
This repository contains a 4-week rapid-prototype pipeline for Zero-Calibration Stress Detection. The project addresses the primary challenge in wearable affective computing: the Domain Shift between controlled lab environments and real-world "in-the-wild" home settings.
By leveraging Domain Adversarial Neural Networks (DANN), the model learns domain-invariant features, allowing for accurate stress classification on new subjects without requiring individual recalibration.

🛠 Technical Architecture
The pipeline utilizes a high-depth hybrid architecture designed for consumer-grade biosignals:
1. Hybrid Signal Denoising
ASR (Artifact Subspace Reconstruction): Removes non-stationary high-amplitude noise and spikes in real-time.
ICA (Independent Component Analysis): Isolated ocular (EOG) and muscular (EMG) artifacts from the 4-channel Muse S stream using MNE-Python.
2. Multi-Head Late Fusion Model
EEG Head: Uses EEGNet, a compact convolutional neural network optimized for brain-computer interfaces.
Peripheral Head: A stacked LSTM architecture to capture the temporal dynamics of PPG (Heart Rate) and EDA (Skin Conductance).
Fusion Layer: Integrates high-level feature vectors for a unified stress prediction.
3. Domain Adaptation (DANN)
To handle the "Lab-to-Home" transition, we implement a Domain Adversarial Neural Network. This forces the feature extractor to ignore domain-specific noise (like home environment variations) and focus solely on universal physiological stress markers.

📁 Repository Structure
/src/models: PyTorch implementations of EEGNet, LSTM, and DANN.
/src/preprocessing: ASR and ICA denoising scripts.
/notebooks: Kaggle-optimized training pipelines.
/data: Information on utilizing the UNobtrusIVE Dataset.

🚀 Quick Start
Clone the Repo: git clone https://github.com
Install Dependencies: pip install -r requirements.txt
Run Pipeline: Follow the main.ipynb notebook for a walk-through from raw .fif files to DANN-stabilized inference.
