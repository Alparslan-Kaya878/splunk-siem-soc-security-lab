
# Splunk SIEM & SOC Security Lab

## Project Overview

This hands-on cybersecurity project focuses on the implementation of a centralized Security Information and Event Management (SIEM) environment using Splunk Enterprise.

The project covers Windows and Linux log collection, Sysmon monitoring, security event analysis using Search Processing Language (SPL), detection rule development, troubleshooting, reporting, and centralized SOC dashboard creation.

The project was completed in December 2026 as part of the OAK Academy Cyber Security Bootcamp.

## Project Objectives

- Establish centralized security log collection.
- Configure and verify Windows and Linux log forwarding.
- Install and configure Microsoft Sysmon.
- Analyze security events using SPL.
- Investigate log ingestion and timestamp discrepancies.
- Develop and validate security detection use cases.
- Create reusable security reports and a centralized SOC monitoring dashboard.

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Splunk Enterprise | Centralized SIEM and security monitoring |
| Splunk Universal Forwarder | Log collection and forwarding |
| SPL | Security event analysis and detection |
| Microsoft Sysmon | Enhanced Windows endpoint visibility |
| Windows Event Logs | Authentication and system monitoring |
| Linux Authentication Logs | SSH and authentication monitoring |
| Linux Syslog | System activity monitoring |
| PowerShell | Windows configuration and controlled testing |
| Linux CLI | System configuration and troubleshooting |
| XML | Sysmon configuration |

## 1. Windows Universal Forwarder

- Universal Forwarder installation and configuration
- TCP connectivity and forwarding verification
- Windows Event Log and Sysmon input configuration
- Troubleshooting of Sysmon access permission issues
- Successful verification of four Windows log sources

![Successful Windows and Sysmon Log Ingestion](screenshots/01_Windows_Universal_Forwarder/11_successful_windows_sysmon_log_ingestion.png)

[View Windows Universal Forwarder screenshots](screenshots/01_Windows_Universal_Forwarder)

## 2. Linux Universal Forwarder

- Verification of the existing Universal Forwarder installation
- Service and TCP connectivity verification
- Authentication and system log input configuration
- Successful ingestion of Linux logs

![Successful Linux Log Ingestion](screenshots/02_Linux_Universal_Forwarder/05_successful_linux_log_ingestion.png)

[View Linux Universal Forwarder screenshots](screenshots/02_Linux_Universal_Forwarder)

## 3. Sysmon Installation and Configuration

- Microsoft Sysmon installation
- Service and event generation verification
- Application of the SwiftOnSecurity XML configuration
- Verification of active monitoring settings

![Active Sysmon Configuration](screenshots/03_Sysmon_Installation_Configuration/05_sysmon_active_configuration.png)

[View Sysmon configuration screenshots](screenshots/03_Sysmon_Installation_Configuration)

## 4. Log Ingestion Verification

Controlled test events were used to verify successful log ingestion from Windows and Linux endpoints.

A timestamp discrepancy of approximately four minutes was identified during ingestion latency testing. Consequently, exact ingestion latency could not be reliably measured.

Time synchronization using NTP was recommended to improve timestamp accuracy and event correlation.

![Windows and Sysmon Ingestion Latency Verification](screenshots/04_Log_Ingestion_Verification/05_windows_sysmon_ingestion_latency_verification.png)

[View log ingestion verification screenshots](screenshots/04_Log_Ingestion_Verification)

## 5. SPL Queries and Security Event Analysis

A total of 9,913 events were identified during the log source inventory analysis across two monitored endpoints and six log sources.

| Endpoint | Events |
|---|---:|
| Windows | 9,612 |
| Linux | 301 |
| **Total** | **9,913** |

The analysis included:

- Windows Security Event Logs
- Sysmon process and system activity
- Linux SSH authentication
- Privileged command execution
- User account management
- Log source and event distribution analysis

![Windows and Linux Log Source Inventory](screenshots/05_SPL_Queries/01_windows_linux_log_source_inventory.png)

[View SPL query screenshots](screenshots/05_SPL_Queries)

## 6. Security Detection Use Cases

### 6.1 Successful Logon Detection

Windows Security Event ID 4624 was used to monitor successful authentication activities, including target accounts, logon types, and available source IP addresses.

The detection query was validated using collected Windows Security Event Logs.

![Successful Logon Detection Results](screenshots/06_Security_Use_Cases/01_Successful_Logon_Detection/01_successful_logon_query_results.png)

[View successful logon detection](screenshots/06_Security_Use_Cases/01_Successful_Logon_Detection)

### 6.2 SSH Brute Force Detection

A detection query was developed to identify potential brute force attempts based on repeated SSH authentication failures within a rolling five-minute window.

The detection threshold was set to ten failed authentication attempts per source IP and target user on each host.

Actual laboratory logs and synthetic test data were analyzed separately to validate the detection logic.

The synthetic validation confirmed that nine failed attempts remained below the threshold, while ten failed attempts were classified as a potential brute force attempt.

![SSH Brute Force Detection Threshold Validation](screenshots/06_Security_Use_Cases/02_Brute_Force_Detection/02_brute_force_simulation_validation.png)

[View brute force detection](screenshots/06_Security_Use_Cases/02_Brute_Force_Detection)

### 6.3 Suspicious Process Detection

Sysmon Event ID 1 was used to identify potentially suspicious PowerShell executions involving encoded commands.

A benign test command was used to validate the detection query successfully.

Encoded PowerShell execution was treated as an indicator requiring further investigation rather than definitive evidence of malicious activity.

![Suspicious PowerShell Process Detection](screenshots/06_Security_Use_Cases/03_Suspicious_Process_Detection/02_suspicious_process_detection_results.png)

[View suspicious process detection](screenshots/06_Security_Use_Cases/03_Suspicious_Process_Detection)

## 7. SOC Monitoring Dashboard and Reports

Three reusable security reports and a centralized SOC monitoring dashboard were created in Splunk Enterprise.

The dashboard included:

- Successful Logon Detection
- SSH Brute Force Detection
- Suspicious Process Detection
- Windows and Linux Log Source Overview

![Centralized SOC Security Monitoring Dashboard](screenshots/07_Dashboards_Reports/02_dashboard_visualization_and_verification.png)

[View dashboard and report screenshots](screenshots/07_Dashboards_Reports)

## Project Outcomes

| Metric | Result |
|---|---:|
| Monitored endpoints | 2 |
| Integrated log sources | 6 |
| Events identified during log inventory | 9,913 |
| Validated security use cases | 3 |
| Reusable security reports | 3 |
| Centralized SOC dashboards | 1 |

## Key Skills Demonstrated

- SIEM Administration
- Security Monitoring
- SOC Workflows
- Windows and Linux Security
- Centralized Log Management
- SPL Query Development
- Detection Engineering Fundamentals
- Authentication Monitoring
- Endpoint Security Monitoring
- Technical Troubleshooting
- Security Reporting and Visualization
- Technical Documentation

## Limitations and Future Improvements

- Implement consistent time synchronization across monitored systems.
- Configure automated security alerts and notifications.
- Develop additional suspicious network activity detection rules.
- Further optimize detection thresholds and reduce false positives.

## Project Report

The complete technical report includes implementation details, configuration procedures, detection methodology, validation results, troubleshooting activities, and project limitations.

[View the full SIEM & SOC Project Report (PDF)](SIEM_SOC_Splunk_Project_Report.pdf)

## Security and Privacy

All activities were conducted within an authorized educational laboratory environment.

Synthetic test data was used where necessary to validate detection logic. Simulated results were documented separately from actual collected log data.

## Author

**Alparslan Kaya**

Cybersecurity | SOC & SIEM | Vulnerability Management | Network Security

OAK Academy Cyber Security Bootcamp
