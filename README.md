# SOC Project: Python-Based Security Log Analysis and Threat Detection

# Project Overview

This project demonstrates the use of Python to analyze security logs, identify suspicious activities, and generate security findings. It simulates a basic Security Operations Center (SOC) monitoring task by examining authentication events and other security-related activities.

The script uses predefined detection rules to identify repeated failed login attempts, unauthorized access, privilege escalation, and malware-related events.

# Project Objectives

- Develop practical Python scripting skills for cybersecurity.
- Analyze security logs and identify suspicious activities.
- Detect repeated failed login attempts.
- Identify potentially suspicious security events.
- Generate structured security findings.
- Export detected events into a CSV report.

# Tools and Technologies

| Tool | Purpose |
|---|---|
| Python 3 | Log analysis and automation |
| VS Code | Python development |
| CSV | Security findings export |
| GitHub | Project documentation and version control |

# Detection Capabilities

The script identifies the following events:

1. **Failed Login Attempts:** Detects unsuccessful authentication attempts.
2. **Possible Brute-Force Activity:** Flags IP addresses associated with five or more failed login attempts.
3. **Successful Logins:** Counts successful authentication events.
4. **Unauthorized Access:** Flags unauthorized access events.
5. **Privilege Escalation:** Identifies events associated with elevated privileges.
6. **Malware Detection:** Flags malware-related log entries.
7. **Account Lockout:** Identifies account lockout events.

# Project Structure

```text
python-security-log-analyzer/
│
├── security_log_analyzer.py
├── sample_security.log
├── security_findings.csv
├── README.md
└── screenshots/
    └── analysis_results.png
```

# Installation and Requirements

Python 3 is required.

No external Python libraries are necessary because the project uses built-in Python modules.

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd python-security-log-analyzer
```

# How to Run the Script

Execute the following command:

```bash
python security_log_analyzer.py sample_security.log
```

The script reads the sample security log, analyzes the recorded events, and displays a summary of detected activities.

# Sample Analysis Results

The sample dataset contains:

- Successful login events.
- Multiple failed login attempts from the same IP address.
- Privilege escalation activity.
- Unauthorized access events.
- A malware detection event.

# Expected Findings

| Security Event | Detection Result |
|---|---|
| Failed login attempts | 5 |
| Possible brute-force activity | High severity |
| Privilege escalation | High severity |
| Unauthorized access | High severity |
| Malware detection | High severity |

The script also generates a `security_findings.csv` file containing the detected events, timestamps, IP addresses, usernames, and assigned severity levels.

# SOC Analyst Interpretation

The analysis demonstrates how security logs can be used to identify potentially suspicious activities.

Repeated failed authentication attempts from a single IP address may indicate a brute-force attempt and warrant further investigation.

Privilege escalation and unauthorized access events should be reviewed to determine whether they were legitimate administrative activities or potential security incidents.

Malware detection events should also be investigated to establish the affected system and determine whether further incident response is required.

These findings are indicators for investigation and do not independently confirm a security breach.

# Limitations

This project is a basic rule-based security log analyzer developed for educational purposes.

Current limitations include:

- Uses a predefined sample log format.
- Does not directly collect logs from live systems.
- Does not integrate with external threat intelligence services.
- Does not independently verify whether an IP address is malicious.
- Uses a fixed threshold for repeated failed login detection.
- Does not perform automated incident response.

# Future Improvements

Planned improvements include:

- Integration with Windows Event Logs.
- Support for Linux authentication logs.
- Detection of additional suspicious authentication patterns.
- Improved severity classification.
- Integration with SIEM platforms such as Splunk and Wazuh.
- Enhanced reporting and visualization.

# Skills Demonstrated

- Python scripting
- Security log analysis
- Authentication monitoring
- Basic threat detection
- Brute-force activity identification
- Security event classification
- CSV report generation
- SOC investigation and documentation

# Conclusion

This project demonstrates the application of Python in basic security monitoring and log analysis. It provides practical experience in identifying suspicious events, interpreting security findings, and generating reports that can support SOC operations.

Cybersecurity / Security Operations Center (SOC)- Beginner / Entry-Level

***********
Geofrey Kungu Kamau

