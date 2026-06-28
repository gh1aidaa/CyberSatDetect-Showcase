# CyberSatDetect

## Overview

CyberSatDetect is an AI-powered web application developed to detect anomalies in satellite telemetry data and enhance satellite cybersecurity. The system combines a hybrid LSTM-GRU deep learning model with continual learning to identify abnormal behavior and adapt to evolving telemetry patterns without requiring complete model retraining.

## Live Demo

The application is available online and can be accessed here:

https://cybersatdetect.onrender.com

## Features

* AI-based anomaly detection for satellite telemetry.
* Hybrid Dual-Head LSTM-GRU Autoencoder.
* Continual learning for adapting to new telemetry patterns.
* Interactive web dashboard for telemetry analysis.
* Real-time anomaly detection and visualization.
* Automatic report generation.

## Security Features

The system incorporates several security mechanisms to ensure the protection of data and AI models:

* Secure user authentication.
* Role-Based Access Control (RBAC).
* HTTPS encrypted communication.
* Input validation for uploaded telemetry files.
* Audit logging for monitoring system activities.
* Administrator approval before deploying model updates.
* Model versioning with rollback capability.
* Protection against data poisoning during continual learning.

## Technologies

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Python
* FastAPI

### Artificial Intelligence

* TensorFlow
* Keras
* LSTM
* GRU
* Continual Learning

### Data Processing

* Pandas
* NumPy


## Dataset

The system was developed and evaluated using real satellite telemetry datasets from NASA (SMAP/MSL) and ESA (OPS-SAT), together with simulated anomaly scenarios including spike, noise, freeze, and drift anomalies.

## Performance

The proposed model achieved the following performance:

- **Model Accuracy:** 96.3%
- **F1-Score:** 94.9%
- **False Alarm Rate:** 0.47%

The system is capable of detecting the following anomaly types:

- Spike
- Noise
- Freeze
- Drift

## Author

**Ghaidaa Algarni**
