# SafeRoute – AI-Powered Safe Navigation System

## Overview
SafeRoute is an intelligent navigation platform designed to recommend safer routes rather than focusing only on the shortest distance or travel time.

The system evaluates alternative routes using multiple safety indicators, including crime incidents, traffic conditions, weather, nighttime lighting, and emergency accessibility.

It combines graph-based routing and hybrid deep learning to generate adaptive road safety scores and rank alternative routes.

## Key Features
## Application Screenshots

### AI Safety Prediction
![AI Safety Prediction](SAFE_ROUTE1.jpeg)

### Weather and Crime Analysis
![Weather and Crime Analysis](SAFE_ROUTE2.jpeg)

### Alternative Route Options
![Route Options](SAFE_ROUTE3.jpeg)
- Alternative route generation using GraphHopper.
- AI-based road safety scoring.
- Crime, traffic, weather, lighting, and emergency accessibility analysis.
- Route ranking based on predicted safety scores and user ratings.
- GPS-based navigation.
- Off-route detection and route recalculation.

## Technology Stack
- **Programming:** Python, JavaScript
- **Frontend:** React
- **Backend:** Python, FastAPI
- **AI/ML:** TensorFlow / Keras, Deep Learning
- **Routing:** GraphHopper, OpenStreetMap
- **Other:** REST APIs

## System Methodology
1. Generate alternative routes using GraphHopper.
2. Collect multiple safety-related data indicators.
3. Preprocess and normalize route features.
4. Process safety indicators through a multi-branch deep learning architecture.
5. Fuse features using multi-head attention.
6. Generate adaptive road safety scores.
7. Rank routes and provide navigation recommendations.

## Research & Evaluation
The research paper reports evaluation using 23,400 route observations.

Reported evaluation metrics:
- MAE: 2.57
- RMSE: 3.22
- R² Score: 0.936

The study focuses on route-level safety assessment in Andhra Pradesh and discusses limitations associated with labelled safety scores and partially estimated inputs.

## Research Publication
[Read the Research Paper](SafeRoute_Research_Paper_ICECMSN_2026.pdf)
**Crime Event-Responsive Navigation with Adaptive Road Safety Scoring Using Hybrid Deep Learning and Graph Intelligence**

Presented at the 6th International Conference on Evolutionary Computing and Mobile Sustainable Networks (ICECMSN 2026).

## Team Project
Developed as a group capstone project at Kalasalingam Academy of Research and Education.

**Original Repository:** https://github.com/venkatanarendrapasupuleti24-hub/safe-root

## Live Application
https://safe-root.vercel.app

## Disclaimer
This project is an academic research prototype. Its safety scores are intended as decision-support indicators and should not be treated as guarantees of personal safety.
