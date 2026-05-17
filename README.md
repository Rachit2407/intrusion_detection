# Hybrid AI Intrusion Detection System

## Overview
This project is a hybrid AI-based intrusion detection system built using the UNSW-NB15 dataset.

The system combines:
- Random Forest (supervised classification)
- LSTM Autoencoder (sequence anomaly detection)
- Isolation Forest (unsupervised anomaly detection)

The goal is to improve attack detection reliability while reducing dependence on a single detection model.

---

## Architecture

The pipeline flow:

Raw Traffic Data
↓
Preprocessing & Encoding
↓
Random Forest Prediction
↓
LSTM Reconstruction Error
↓
Isolation Forest Detection
↓
Ensemble Decision Engine
↓
Threat Severity Scoring

---

## Features

- Hybrid supervised + unsupervised detection
- Ensemble-based decision logic
- Sequence anomaly detection using LSTM Autoencoder
- Saved preprocessing artifacts for inference consistency
- Threat severity scoring
- Modular detection pipeline

---

## Models Used

### Random Forest
Used for supervised attack classification on structured network traffic data.

### LSTM Autoencoder
Used for anomaly detection using reconstruction error on normal traffic sequences.

### Isolation Forest
Used for unsupervised anomaly detection to improve robustness against unknown attacks.

---

## Dataset

UNSW-NB15 Dataset

Features include:
- Protocol
- Service
- Packet statistics
- Flow metadata
- Network behavior metrics

---

## Results

### Random Forest
- Recall: ~97%
- Accuracy: ~86%

### Ensemble
- Improved robustness using combined model decisions
- Reduced dependency on single-model predictions

---

## Saved Artifacts

The project stores:
- trained models
- encoders
- scalers
- thresholds
- sample alert payloads

This enables reusable inference pipelines.

---

## Future Improvements

- Real-time packet capture
- Streaming inference pipeline
- API deployment
- Adaptive threshold tuning
- Dashboard visualization
- Kafka-based traffic ingestion

---

## Tech Stack

- Python
- TensorFlow
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Repository Structure

```txt
notebooks/
saved_models/
sample_outputs/
images/
README.md
requirements.txt
```