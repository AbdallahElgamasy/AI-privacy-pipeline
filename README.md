# AI Privacy Pipeline — Data Anonymization Orchestrator (DAO)

## Overview

This project presents a **Data Anonymization Orchestrator (DAO)** designed to process and anonymize sensitive data across multiple use cases.

The pipeline supports different input formats:
- CSV (Endpoint Management)
- JSON (Energy & Multi-Site)
- Plaintext logs (IoT)

It brings together privacy-preserving data transformation techniques, including:
- Masking
- Hashing and pseudonymization
- K-Anonymity
- Differential Privacy
- Generalization
- Aggregation

The transformation approach is selected according to the use case and the characteristics of the input data.

## System Architecture

<p align="center">
  <img width="1024" alt="AI Privacy Pipeline architecture" src="https://github.com/user-attachments/assets/55003776-1e54-4e9a-b6f2-a55efe518164" />
</p>

The DAO pipeline consists of:

- **Raw Data Sources**
- **Ingestion Layer**
- **Discovery Engine**
- **Anonymization Engine**
- **Safe Data Transform**
- **Safe Output & Audit**
- **Terminal UI**

## Core Components

### Discovery Engine
- Regex-based detection (implemented)
- NLP with spaCy (optional)
- Microsoft Presidio (optional)

### Anonymization Engine
- Masking
- Hashing and pseudonymization
- K-Anonymity
- Differential Privacy

### Safe Data Transform
- Data cleaning
- Aggregation
- Feature transformation

### Output Layer
- Anonymized datasets (CSV / TXT)
- Audit logs (JSON)

## How to Run

### 1. Create a virtual environment

```bash
python -m venv venv
```

### 2. Activate the virtual environment

**Windows:**
```bash
venv\\Scripts\\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the pipeline

```bash
python app.py
```

## System Behavior

- Processes the configured use cases.
- Displays formatted results in the terminal.
- Generates anonymized outputs and audit logs.
- Waits 10 seconds between use cases.
- Displays a completion message when processing finishes.

## Output

Each use case produces:
- An anonymized dataset
- An `audit_receipt.json` file

### Example audit receipt

```json
{
  "pipeline": "DAO-MVP",
  "records_processed": 100,
  "transformations": [
    "masking",
    "generalization",
    "noise injection"
  ],
  "output_file": "..."
}
```

## Privacy Design

The project demonstrates that:
- Privacy techniques should be selected based on the data type and use case.
- NLP-based PII detection is not required for every dataset.
- Generalization and aggregation can support privacy-aware analytics.
- Differential privacy can be considered for sensitive numeric data.

Hashing or masking alone should not automatically be treated as proof of anonymization; privacy risk depends on the overall transformation, available auxiliary information, and the possibility of re-identification.

## Future Improvements

- Expand NLP integration with spaCy and Presidio.
- Explore real-time streaming with Kafka or MQTT.
- Develop a web-based dashboard.
- Integrate cloud or object storage.

## Author

**Abdallah Elgamasy**  
Software Engineering Graduate  
Computer Engineering M.Sc. Student — OSTİM Technical University
