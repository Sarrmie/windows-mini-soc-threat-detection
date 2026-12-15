# Windows Mini SOC – Threat Detection

A hands-on Security Operations Centre (SOC) project demonstrating Windows endpoint monitoring, Sysmon log collection, Splunk Cloud SIEM investigation, PowerShell threat hunting, and scheduled alert detection.

# Project Overview

This project involved building a basic Windows endpoint monitoring and threat detection environment. Windows event data was collected using Sysmon and forwarded to Splunk Cloud for security monitoring, investigation, and detection.

The objective was to practise key SOC analyst activities, including log analysis, process investigation, identification of suspicious command-line activity, and alert validation.

# Tools and Technologies

Splunk Cloud: SIEM platform for log ingestion, searching, investigation, and alerting.
Sysmon: Windows system monitoring and event generation.
Splunk Universal Forwarder: Forwarding endpoint telemetry to Splunk Cloud.
Windows: Endpoint operating system used for monitoring and testing.
Search Processing Language (SPL): Querying and analysing collected security events.
Project Implementation

1. Windows Endpoint Monitoring

Installed and configured Sysmon to generate detailed Windows system activity logs, including process creation and termination events.

Configured the Splunk Universal Forwarder to collect Sysmon Operational events and send them to Splunk Cloud.

2. SIEM Log Collection and Analysis

Verified successful event ingestion in Splunk Cloud and investigated collected telemetry.

Analysed process-related events, including:

Process creation (Event ID 1).
Process termination (Event ID 5).
Process image and parent-process relationships.
PowerShell and Command Prompt activity.
3. Threat Hunting and Investigation

Performed searches to investigate process execution and identify potentially suspicious PowerShell activity.

Examined command-line indicators associated with:

Encoded PowerShell execution.
Execution policy bypass.
Suspicious process activity and parent-child relationships.
Conducted a controlled encoded PowerShell test to validate detection through Splunk searches.

4. Scheduled Alert Configuration

Created a scheduled Splunk alert named sus ps execution.

Configured the alert to trigger when matching search results were returned and enabled the Triggered Alerts action.

Validated the configuration by generating matching activity and confirming a trigger history record.

Skills Demonstrated

Windows endpoint monitoring.
SIEM configuration and log analysis.
Sysmon event collection.
Splunk Universal Forwarder configuration.
SPL search and investigation.
Process and parent-process analysis.
PowerShell threat hunting.
Detection of encoded PowerShell activity.
Scheduled alert configuration and validation.
Basic security investigation and documentation.
Project Scope and Limitations

This was a practical learning project conducted in a controlled environment.

The detection searches focused on selected PowerShell command-line indicators. They were not intended to provide comprehensive malware detection.

The scheduled alert was validated through its trigger history. Automated incident response and email notification workflows were not implemented.

Project Report

The accompanying project report documents the implementation process, investigation activities, findings, and supporting screenshots.

Disclaimer

All testing and simulated activity were conducted in a controlled environment for educational and portfolio purposes.


