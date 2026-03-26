# AI-Based-Enterprise-Network-Threat-Detection-Automated-Incident-Response-System
FYP project Ai based network threat detection using scappy.
# AI-Based Enterprise Network Threat Detection & Automated Incident Response System

## Overview
This project captures real-time network traffic, detects threats using machine learning and rule-based analysis, and performs automated incident response.

## Features
- Real-time packet capture (Scapy)
- Feature extraction
- Isolation Forest (anomaly detection)
- Random Forest (classification)
- Rule-based detection
- Email alerts
- Flask dashboard with:
  - Risk heat map
  - Risk score
  - Traffic analytics

## How to Run

### 1. Start Sniffer
```bash
sudo python3 app/sniffer.py
