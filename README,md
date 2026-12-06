# PhishGuard-K
### Python-Based Phishing Detection and Security Analysis Tool

## 1. Project Overview

PhishGuard-K is a Python-based cybersecurity tool designed to help identify and analyse potential phishing threats and suspicious files.

It provides a centralized dashboard where users can investigate suspicious URLs, domains, emails and files, review security findings, calculate risk scores and generate security reports.

The project demonstrates how security analysis, threat detection, file inspection and reporting can be combined into one application.

## 2. Problem It Solves

Phishing attacks use deceptive websites, emails and links to trick people into revealing sensitive information or downloading malicious files.

Investigating these threats manually can be time-consuming.

PhishGuard-K provides a centralized environment for analysing suspicious indicators and organizing investigation results.

## 3. Key Features

- **URL Scanner:** Analyses website links for suspicious characteristics.
- **Domain Scanner:** Examines domain names for potential threats.
- **Email Inspector:** Inspects uploaded `.eml` files for phishing indicators.
- **File Scanner:** Performs static inspection for suspicious malware and Trojan indicators.
- **Logic-Bomb Detection:** Searches files for suspicious time-based and conditional execution patterns.
- **Risk Scoring:** Assigns risk scores and classifies scan results.
- **Scan History:** Stores and displays previous scan records.
- **Risk Reports:** Generates downloadable JSON and HTML reports.
- **Quarantine Center:** Isolates suspicious files and supports integrity verification, restoration and deletion.
- **Blocking Center:** Generates proposed domain-blocking entries in preview mode.
- **SOC Dashboard:** Provides a centralized view of security activity and scan results.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Interactive security dashboard |
| SQLite | Scan record storage |
| YAML | Application configuration |
| HTML | Report generation and presentation |
| JSON | Structured security reports |
| URLhaus | URL threat intelligence integration |
| VirusTotal | Optional reputation-service integration |

## 5. Installation

### Requirements
- Python 3
- Git
- Kali Linux or another supported Python environment

### Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd PhishingDG
```

### Create a virtual environment

```bash
python3 -m venv venv
```

### Activate the environment

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch the dashboard

```bash
PYTHONPATH=. streamlit run phishguard/dashboard/app.py
```

Open the local URL displayed in your terminal to access the dashboard.

## 6. Usage

1. Launch the PhishGuard-K dashboard.
2. Select the scanner you want to use.
3. Enter a suspicious URL or domain, or upload an email or file.
4. Initiate the scan.
5. Review the risk score, verdict and detected indicators.
6. Save or download the generated security report.
7. Review previous investigations through Scan History.

Additional dashboard sections allow users to manage quarantined files, review blocking previews and inspect application settings.

## 7. Security Limitations

PhishGuard-K is an educational and practical cybersecurity analysis project. It is not a replacement for enterprise-grade security products.

- Detection results are based on implemented analysis rules and available threat intelligence.
- A clean result does not guarantee that a URL, domain, email or file is safe.
- Static file analysis does not execute files or guarantee detection of all malware.
- External reputation checks depend on service availability and configuration.
- Quarantine provides file isolation within the application; it is not a secure malware sandbox.
- Domain blocking currently operates in preview mode and does not modify system settings.
- Findings should be reviewed before making security decisions.

## 8. Project Purpose

PhishGuard-K was developed as a hands-on cybersecurity project to strengthen practical skills in phishing analysis, Python programming, threat detection, file inspection, database management and security reporting.

It demonstrates the development of a centralized security analysis tool inspired by common SOC investigation workflows.

## 9. Future Improvements

- Expand phishing detection rules.
- Improve threat intelligence integration.
- Add more detailed investigation reports.
- Introduce additional monitoring and alerting capabilities.
- Improve detection accuracy through further testing.
