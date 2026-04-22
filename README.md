# AM MCP Platform

A structured data platform for evaluating additive manufacturing (AM) process monitoring datasets using statistical analysis, machine learning, and LLM-based interaction via the Model Context Protocol (MCP).

---

## Overview

This project focuses on assessing whether additive manufacturing monitoring data contains sufficient information for process understanding and machine learning applications.

The platform integrates:

- **Data Pipeline**: Converts raw monitoring images into structured datasets  
- **Statistical Analysis**: Extracts features such as mean, variance, and entropy  
- **Machine Learning Evaluation**: CNN (ResNet18) used to assess data learnability  
- **Compression Analysis**: Evaluates impact of reduced data size on information content  
- **MCP Server**: Provides structured access to dataset analysis tools  
- **LLM Interface**: Enables natural language interaction using Ollama  

The system is designed for **data evaluation**, not production-level defect detection.

---

## Key Features

- Structured dataset generation (metadata + features)
- Statistical feature extraction from monitoring images
- Comparison of raw vs compressed datasets
- CNN-based anomaly probability estimation
- MCP-based tool interface for reproducible analysis
- LLM-powered natural language exploration of datasets

---

## System Workflow
Monitoring Images
↓
Data Pipeline (Ingestion → Cleaning → Compression → Feature Extraction)
↓
Structured Dataset (Metadata + Features)
↓
Machine Learning Evaluation (CNN - ResNet18)
↓
MCP Tools (Structured Analysis Functions)
↓
LLM (Ollama)
↓
Natural Language Output


---

## Installation

### 1. Clone the repository
```bash
git clone <your-repo-link>
cd am_mcp_platform

2. Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows
Install dependencies
pip install -r requirements.txt
Dataset Setup
Place monitoring images inside:
data/raw/
Only a small sample dataset is included in this repository
Full dataset should be added manually (if required)

Usage
1. Generate Metadata and Features
python -m src.data_pipeline.generate_metadata_features
2. Run Compression Analysis
python -m src.data_pipeline.compression
3. Train CNN Model
python -m src.ml_models.train_model
4. Generate Plots
python -m src.visualization.generate_plots
5. Start MCP Server
python -m src.mcp_server.server
6. Run LLM Interaction (Ollama required)
ollama run llama3

Example Queries (via LLM)


"Does this image indicate process instability?"


"Compare raw and compressed datasets"


"What is the variability in monitoring signals?"


"Evaluate ML readiness of this dataset"


"Compare two builds for anomaly patterns"



Project Structure
am_mcp_platform/│├── data/│   ├── raw/                  # Monitoring images│   ├── processed/            # Features, metadata, plots│   └── models/               # Trained CNN models│├── src/│   ├── data_pipeline/        # Ingestion, cleaning, compression│   ├── features/             # Statistical feature extraction│   ├── ml_models/            # CNN model (ResNet18)│   ├── mcp_tools/            # MCP tool implementations│   ├── visualization/        # Plot generation scripts│   └── utils/                # Helper functions│├── results/                  # Final plots used in thesis├── requirements.txt└── README.md

Technologies Used


Python


NumPy, Pandas


PIL (Image Processing)


PyTorch (CNN - ResNet18)


Matplotlib (Visualization)


Ollama (LLM Runtime)


Model Context Protocol (MCP)



Notes


The CNN model is used as an evaluation tool to measure dataset informativeness


Results focus on data quality and ML readiness, not industrial deployment


Compression experiments evaluate trade-offs between storage and information content



License
MIT License
