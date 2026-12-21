# ⚡ Power Data Analysis Agent

An intelligent online monitoring data analysis and diagnostic platform tailored for **Substation (Transformers, GIS), Transmission Lines, and Distribution Equipment**. It enables localized parsing, cleaning, multi-dimensional trend analysis, anomaly envelope alerting, and AI-powered operational diagnosis and maintenance recommendations (with full English / 中文 bilingual UI and reporting support).

> [!NOTE]
> **Customization Notice**  
> This repository serves as a project showcase and sample data reference. Because real-world power grid sensor protocols, tag naming conventions, operating conditions, and alarm thresholds are highly customized, **the core production source code and proprietary equipment parameter templates are not published here**. All monitored parameters, data acquisition/parsing pipelines, and diagnostic models can be customized and privately deployed for your specific equipment and operational requirements.

---

## 🌐 Live Demo, Video & Sample Data

- **Live Demo**: 👉 [https://power-agent.shinarofclark.com](https://power-agent.shinarofclark.com)
- **Demo Video (2026-12-21)**: 👉 [video/power-data-analysis-agent-demo.mp4](./video/power-data-analysis-agent-demo.mp4)
- **Sample Data Download**: 👉 [data/sample_data.csv](./data/sample_data.csv) (Download to test custom uploads, or click **"Use Sample Data"** directly inside the Demo web app)

### Sample Dataset Schema (`data/sample_data.csv`)

| Column | Description | Example | Notes |
| :--- | :--- | :--- | :--- |
| `timestamp` | Acquisition Timestamp | `2023/10/25 14:00` | Primary time-series index |
| `current_a` | Phase A Current (A) | `124.87` | Transformer / line phase current |
| `current_B` | Phase B Current (A) | `125.73` | Non-standard casing to demonstrate AI header mapping |
| `current_C` | Phase C Current (A) | `124.23` | Non-standard casing to demonstrate AI header mapping |
| `TEMP` | Top Oil Temperature (°C) | `70.91` | Abbreviated header to demonstrate AI recognition |

---

## ✨ Key Capabilities

1. **Multi-Scenario & Localized Data Parsing**
   - Covers **Substation (Main Transformer, GIS)**, **Transmission (High-Voltage Cable)**, and **Distribution** online monitoring workflows with CSV / Excel upload support.
   - **AI Smart Header Mapping**: Automatically maps non-standard, abbreviated, or field-exported column headers to standard system parameters, with interactive manual verification.
2. **Automated Data Cleaning & Export**
   - Handles timestamp parsing, missing-value imputation (forward/backward fill), and summary metric extraction, with one-click export of cleaned CSV datasets.
3. **Multi-Strategy Trend Analysis & Smart Alerting**
   - **Static Threshold**: Configurable per-parameter alarm limits for rapid limit-exceedance detection.
   - **CNN Dynamic Envelope / PINN Physics-Informed Envelope**: Builds dynamic safe operating envelopes from time-series patterns and physical constraints to pinpoint subtle anomalies.
4. **AI Expert Deep Diagnosis & PDF Reporting**
   - Generates structured diagnostic reports covering **Equipment Status Assessment**, **Potential Risk Analysis**, and **Maintenance Recommendations**.
   - Supports **English / 中文** bilingual output and one-click **PDF report export**.

---

## 📸 Interface & Workflow Preview

### 1. Smart Header Mapping & Data Preview
Upload field-collected CSV/Excel files or load the built-in sample dataset. The system automatically maps non-standard headers (such as `TEMP` and `current_B`) to target equipment parameters for verification and preview:

![Smart Header Mapping & Data Preview](./image/1.png)

### 2. Data Cleaning & Detection Strategy Configuration
Automatically cleans time-series data, extracts key metrics (with cleaned CSV export), and allows switching between Static Threshold, CNN, and PINN envelope strategies:

![Data Cleaning & Strategy Configuration](./image/2.png)

### 3. Multi-dimensional Time-Series Analysis & Anomaly Detection
Visualizes dual-axis synchronized trends and safe operating envelopes, highlighting any anomalous timestamps in a detailed table:

![Multi-dimensional Time-Series Analysis](./image/3.png)

### 4. AI Expert Deep Diagnosis & PDF Export
Produces actionable equipment status assessments, hidden risk analyses, and maintenance recommendations, ready for one-click PDF export:

![AI Deep Diagnosis - Status & Risk](./image/4.png)

![AI Deep Diagnosis - Hidden Risks & Maintenance](./image/5.png)

---

## 🎬 Demo Video

*Updated: 2026-12-21*

A full walkthrough demonstrating the Power Data Analysis Agent — from uploading field monitoring data and AI header mapping, through automated cleaning and CNN/PINN envelope anomaly detection, to generating bilingual AI diagnostic reports and PDF exports.

- 📥 **Watch / Download**: [video/power-data-analysis-agent-demo.mp4](./video/power-data-analysis-agent-demo.mp4) *(7.3 MB, MP4)*

---

## 📅 Updates

- **2026-12-21** — Added the promotional walkthrough video ([video/power-data-analysis-agent-demo.mp4](./video/power-data-analysis-agent-demo.mp4)) and updated the README documentation.
- **2026-12-18** — Initial showcase release with live demo deployment (`https://power-agent.shinarofclark.com`), sample dataset (`data/sample_data.csv`), and workflow screenshots.
