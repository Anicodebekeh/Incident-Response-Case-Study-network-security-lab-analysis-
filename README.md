# Incident-Response-Case-Study-network-security-lab-analysis-
NSIT Incident Response (network-security-lab-analysis)

Incident Response Analysis Report (IR-2026-05)
Analyst: [Bekeh Aniekan]

Case Status: Closed / Remediation Recommended

Environment: Virtualized Security Lab (Kali Linux / VirtualBox)

1. 🚨 Incident Overview
Detection Date/Time: 2026-01-30 | 11:45 AM

Detection Tool: Wireshark Protocol Analyzer (Live Capture)

Incident Type: Insecure Credential Transmission (Cleartext Over HTTP)

Severity: High – Critical user data is exposed to any actor on the local network segments.

2. 🔍 Detection and Analysis
During routine network monitoring, I identified a suspicious HTTP POST request originating from the internal host.

Technical Details:

Source IP: 10.0.2.15 (Attacker/Analyst Machine)

Destination IP: 34.107.221.82 (Target Web Server)

Protocol: HTTP (Unencrypted)

Analysis Methodology:

Filtered traffic using http.request.method == "POST" to isolate data submission events.

Utilized Follow TCP Stream to reconstruct the Application Layer conversation.

Analyzed the HTML Form URL Encoded section of the packet payload.

Evidence Found: The analysis revealed that the username and password were transmitted in Plain Text. No encryption (TLS/SSL) was present on the transport path.

3. 🛡️ Containment and Eradication
Immediate Action: The specific TCP session was terminated upon discovery.

Isolation: The host machine (10.0.2.15) was monitored for further outbound requests to unverified HTTP endpoints.

4. ✅ Remediation and Recommendations
To prevent credential harvesting via packet sniffing, the following must be implemented:

Enforce HTTPS: Migrate the web application to use SSL/TLS certificates (Port 443) to encrypt data in transit.

HSTS Implementation: Enable HTTP Strict Transport Security (HSTS) to force browsers to connect only via secure channels.

Network Segmentation: Use the MTN MiFi gateway security settings to isolate guest traffic, reducing the "Discovery Path" for potential sniffers.

5. 📚 Lessons Learned
This project successfully demonstrated that a "Discovery Path" is not secure simply because it is a private lab. Using tools like Traceroute, I verified that data passes through multiple external hops (ISPs) where unencrypted packets are at risk of interception.
