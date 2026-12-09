# Phishing Detection Mapped to MITRE ATT&CK - Splunk SOC Lab

## Objective
Detect phishing emails using MITRE ATT&CK TTPs in Splunk and reduce false positives.

## Dataset
TREC-05 / TRCC-05 - 31 emails ingested into Splunk
index=main sourcetype=csv

## MITRE Mapping
- T1566 - Phishing
- T1566.001 - Spearphishing Attachment (.zip, .exe)
- T1566.002 - Spearphishing Link (fake login links)

## Key Finding
External sender alone is NOT phishing. True phishing = External + Urgency + Fake Link + Asking for password.
Tuned Splunk rule from match(_raw, "http") to keyword-based detection to reduce false positives.

## Tools Used
Splunk, MITRE ATT&CK, GitHub, Windows

## Author
Sammy - Aspiring SOC Analyst