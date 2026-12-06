# PHISHGUARD-K
## Phishing Detection and Security Analysis Tool

**Project Portfolio Presentation**

**Project Type:** Cybersecurity / Security Operations  
**Developed by:** Jocy  
**Focus:** Phishing Detection, Threat Analysis and Security Monitoring

---

## 1. Project Overview

PhishGuard-K is a Python-based cybersecurity tool designed to help identify and investigate potentially malicious URLs, domains, emails and files.

The project provides a central dashboard where security analysis can be performed, scan results reviewed, suspicious activity assessed and reports generated.

The goal was to develop a practical security tool that demonstrates how phishing investigations and basic threat analysis can be supported through automation.

## 2. The Problem

Phishing attacks are a common cybersecurity threat.

Attackers use deceptive websites, malicious links and fraudulent emails to trick people into revealing sensitive information or downloading harmful files.

Security analysts need tools that help them examine suspicious activity, identify warning signs and document their findings.

PhishGuard-K was developed as a practical project to explore and support this process.

## 3. Key Features

**URL Analysis**
- Inspects URLs for suspicious characteristics.
- Identifies potentially malicious indicators.
- Calculates risk scores.

**Domain Analysis**
- Examines suspicious domain names.
- Identifies possible typosquatting and lookalike domains.

**Email Inspection**
- Analyses uploaded EML files.
- Identifies potential phishing indicators.

**File Scanning**
- Performs static inspection of uploaded files.
- Identifies suspicious malware and Trojan indicators.
- Calculates SHA-256 file hashes.

**Logic-Bomb Detection**
- Examines files for suspicious time-based and conditional execution patterns.

**Security Dashboard**
- Displays scan statistics and threat activity.
- Provides access to different security analysis modules.
- Displays recent scan activity.

**Quarantine Management**
- Isolates suspicious files.
- Supports file integrity verification.
- Provides file restoration and deletion options.

**Risk Reporting**
- Generates JSON and HTML security reports.
- Maintains scan history.

**Blocking Center**
- Previews proposed domain-blocking entries.
- Uses dry-run mode without modifying system settings.

## 4. Technologies Used

- Python – application logic and security analysis.
- Streamlit – interactive security dashboard.
- SQLite – scan history and data storage.
- YAML – application configuration.
- HTML and CSS – report presentation and dashboard styling.
- Kali Linux – development and testing environment.
- Git and GitHub – source-code management and project documentation.

## 5. How PhishGuard-K Works

1. A user submits a suspicious URL, domain, email or file.
2. The appropriate analysis module examines the submitted item.
3. The detection engine identifies suspicious indicators.
4. The scoring engine calculates a risk score and classification.
5. The result is displayed on the dashboard.
6. Scan information is saved to the database.
7. Security reports can be generated for documentation and review.

## 6. Security Operations Use Case

A practical example is investigating a suspicious email reported by an employee.

As a junior security analyst, I would:

1. Receive the suspicious email report.
2. Extract the suspicious link or save the email as an EML file.
3. Submit it to PhishGuard-K for analysis.
4. Review the detected indicators and risk classification.
5. Generate a report documenting the findings.
6. Escalate suspicious findings for further investigation and response.

This demonstrates how the project can support a basic SOC investigation workflow.

## 7. Security Considerations

PhishGuard-K includes several safety-conscious features:

- Static file inspection rather than executing uploaded files.
- SHA-256 hashing for file integrity checks.
- Quarantine management for suspicious files.
- Preview-only domain blocking.
- Scan history and report generation.

The tool is a learning and demonstration project. Its findings require analyst review and should not be treated as definitive proof that a file, URL or domain is safe or malicious.

## 8. Skills Demonstrated

Through this project, I developed practical experience with:

- Python programming.
- Cybersecurity analysis.
- Phishing investigation workflows.
- Static malware inspection.
- Domain and URL analysis.
- Risk scoring and threat classification.
- SQLite database integration.
- Streamlit dashboard development.
- File integrity and quarantine management.
- Security reporting.
- Git and GitHub.

## 9. Project Outcome

PhishGuard-K brought multiple security analysis functions together in one dashboard.

It allowed me to apply concepts from cybersecurity training to a practical development project while strengthening my understanding of how security tools can assist investigation and monitoring activities.

The project also helped me develop a better understanding of the relationship between threat detection, risk assessment, reporting and incident investigation.

## 10. Future Improvements

Potential future development includes:

- More advanced phishing detection methods.
- Additional threat intelligence integrations.
- Improved detection accuracy through expanded testing.
- User authentication and role-based access.
- More detailed security event monitoring.
- Additional incident investigation and response capabilities.

## 11. Conclusion

PhishGuard-K represents my practical application of cybersecurity knowledge through software development.

It reflects my interest in security operations, threat investigation and building tools that help identify and analyse potential cyber threats.

I developed this project to strengthen my technical skills and prepare for practical responsibilities in a SOC environment.

**PhishGuard-K — Detect. Analyse. Investigate.**
