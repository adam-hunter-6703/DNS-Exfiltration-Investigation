# DNS Data Exfiltration Investigation
## Wireshark | Network Traffic Analysis | MITRE ATT&CK T1041

### Investigation Overview

This project documents a hands-on cybersecurity investigation conducted in a simulated SOC environment through the MYDFIR cybersecurity training program.

The objective was to analyze a packet capture using Wireshark, identify suspicious network communications, and investigate potential data exfiltration.

The investigation focused on MITRE ATT&CK T1041: Exfiltration Over Command and Control Channel.

The lab demonstrated how sensitive information can be encoded within DNS queries and transferred between systems without relying on traditional file transfer protocols.

---

## Tools and Technologies

- Wireshark
- DNS Protocol Analysis
- TCP/IP Network Analysis
- Hexadecimal Encoding and Decoding
- MITRE ATT&CK Framework
- CyberChef (hexadecimal decoding reference)

---

## Investigation Objectives

The investigation aimed to answer the following questions:

1. When did the exfiltration occur?
2. What information was exfiltrated?
3. Which systems were involved?
4. What network indicators revealed the suspicious activity?
5. How should a SOC analyst respond to this type of incident?

---

## Investigation Environment

The investigation was performed using a provided PCAP file containing simulated network traffic.

**Capture File:** Exfiltration.pcap

**Investigation Type:** Network Traffic Analysis

**Environment:** MYDFIR Cybersecurity Training Lab

**Primary Tool:** Wireshark

**MITRE ATT&CK Technique:** T1041 - Exfiltration Over C2 Channel

---

## Investigation Methodology

### 1. Initial Network Traffic Analysis

The investigation began by examining network conversations using Wireshark.

The following areas were reviewed:

- TCP conversations
- UDP conversations
- HTTP requests
- DNS queries
- TLS communications
- Network traffic volume

The initial investigation focused on identifying unusually large outbound transfers.

However, the largest network conversations were not associated with the confirmed exfiltration activity.

**Key Observation:**

High traffic volume alone does not indicate malicious activity. Smaller network transactions may contain significant evidence of data exfiltration.

---

### 2. DNS Traffic Investigation

After reviewing the MYDFIR lab findings, the investigation was redirected toward DNS communication involving an unexpected internal DNS destination.

The following Wireshark display filter was used:

    ip.addr == 192.168.100.101 && dns

This isolated DNS communication involving the destination system.

The investigation identified a suspicious DNS query originating from 192.168.100.200.

**Source IP:** 192.168.100.200

**Destination IP:** 192.168.100.101

**Destination Port:** 53

**Protocol:** DNS

**Packet Number:** 30919

**Timestamp:** 2024-02-03 16:22:08 UTC

The DNS request contained an unusually long query name consisting primarily of hexadecimal characters.

This behavior was inconsistent with ordinary domain name lookups and warranted further investigation.

---

### 3. Suspicious DNS Query Analysis

Packet 30919 was examined in Wireshark.

The DNS packet details revealed:

- DNS Query Type: A
- DNS Query Class: IN
- Query Name Length: 163
- DNS Label Count: 5
- Response Packet: 30920

The DNS query contained multiple hexadecimal-encoded strings and ended with the filename:

    passwords.txt

The presence of encoded information inside the DNS query was an important indicator of potential DNS-based data exfiltration.

Instead of requesting a conventional domain name, the query carried information within its DNS labels.

---

### 4. Hexadecimal Encoding Analysis

Further examination revealed that portions of the DNS query contained hexadecimal-encoded text.

For example:

    54686973206973

This hexadecimal sequence translates to:

    This is

The complete DNS query contained encoded information associated with the exfiltrated file.

The MYDFIR lab walkthrough confirmed that the file contained a password.

The password itself has been intentionally omitted from this public report.

**Security Significance:**

Hexadecimal encoding can conceal readable information inside network protocol fields.

Although hexadecimal encoding is not encryption, it can make suspicious data less obvious during routine traffic inspection.

SOC analysts should investigate unusually long DNS queries, particularly those containing encoded strings or unexpected filenames.

---

## Confirmed Investigation Findings

The following findings were established through packet analysis and the MYDFIR lab walkthrough.

| Evidence | Finding |
|---|---|
| Exfiltration Date | February 3, 2024 |
| Exfiltration Time | 16:22:08 UTC |
| Source IP | 192.168.100.200 |
| Destination IP | 192.168.100.101 |
| Protocol | DNS |
| Destination Port | 53 |
| Suspicious Packet | 30919 |
| DNS Response Packet | 30920 |
| Exfiltrated File | passwords.txt |
| Data Type | Password information |
| Exfiltration Method | Hexadecimal-encoded DNS query |
| MITRE ATT&CK | T1041 |

### Investigation Conclusion

The lab demonstrated DNS-based data exfiltration involving a file named passwords.txt.

Sensitive information was encoded into DNS query labels and transmitted from 192.168.100.200 to 192.168.100.101.

The suspicious query was identified through its unusual length, hexadecimal structure, and embedded filename.

The investigation reinforced the importance of examining DNS traffic during security investigations rather than relying exclusively on traffic volume or common file transfer protocols.

---

## Indicators of Compromise and Investigation Artifacts

The following indicators were identified within the simulated environment.

**Source IP:**
192.168.100.200

**Destination IP:**
192.168.100.101

**Protocol:**
DNS

**Destination Port:**
53

**Suspicious File:**
passwords.txt

**Relevant Packet:**
30919

**Suspicious Behavior:**
Unusually long DNS query containing hexadecimal-encoded information.

**Note:** These IP addresses and artifacts are specific to the training environment and should not be treated as universally malicious indicators.

---

## Recommended SOC Incident Response

If similar activity were detected in a production environment, the following actions would be appropriate.

### 1. Validate the Alert

- Review the suspicious DNS queries.
- Identify the source and destination systems.
- Determine whether the DNS destination is authorized.
- Examine query lengths, frequency, and encoded content.
- Correlate network evidence with endpoint and security logs.

### 2. Investigate the Affected Endpoint

- Review running processes and network connections.
- Identify the process responsible for generating DNS queries.
- Examine endpoint detection and response telemetry.
- Investigate suspicious scripts, scheduled tasks, or malware.
- Determine whether sensitive files were accessed.

### 3. Contain the Threat

- Escalate the incident according to established procedures.
- Isolate affected endpoints when authorized and appropriate.
- Block confirmed malicious DNS destinations.
- Preserve relevant logs and forensic evidence.
- Prevent additional unauthorized data transfers.

### 4. Assess Potential Data Exposure

- Identify the information potentially transferred.
- Determine whether credentials or other sensitive information were exposed.
- Coordinate credential resets when necessary.
- Assess whether additional systems were affected.
- Document the incident timeline and findings.

### 5. Improve Detection

- Monitor DNS queries containing unusually long labels.
- Identify hexadecimal or Base64-like encoded DNS data.
- Investigate DNS requests to unexpected internal or external servers.
- Establish baselines for normal DNS activity.
- Correlate DNS anomalies with endpoint alerts.

A DNS query length threshold of 30 characters could be used as an initial detection signal in this lab scenario.

However, legitimate DNS queries can exceed this length. Any threshold-based alert should be tuned to reduce false positives.

---

## Lessons Learned

This investigation reinforced several important cybersecurity concepts.

### 1. Large Transfers Are Not Always Malicious

The largest TCP and UDP conversations in the capture were not responsible for the confirmed exfiltration.

Traffic volume alone is insufficient to determine whether activity is malicious.

### 2. DNS Can Be Used for Data Exfiltration

DNS is commonly used for domain name resolution, but attackers can abuse DNS queries to transfer encoded information.

### 3. Encoding Can Conceal Sensitive Information

Hexadecimal encoding can make readable information less obvious during network analysis.

Understanding common encoding methods helps analysts recognize suspicious payloads.

### 4. Understanding Normal Network Behavior Matters

Knowing which systems are authorized to provide DNS services can help identify unusual communications.

### 5. Packet-Level Evidence Is Essential

Examining individual packets can reveal indicators that are not immediately visible through high-level traffic statistics.

---

## Evidence and Screenshots

The following screenshots document the key investigation evidence.


### Evidence 1: Suspicious DNS Communication

Wireshark packet 30919 showing DNS communication between 192.168.100.200 and 192.168.100.101.

<img width="1913" height="1028" alt="DNS evidence" src="https://github.com/user-attachments/assets/8c970fc4-612a-494c-a15c-3cc2d978ee46" />



### Evidence 2: Encoded DNS Query

Expanded DNS packet details showing the hexadecimal query name, DNS query length, and embedded passwords.txt filename.

<img width="1914" height="302" alt="DNS Query" src="https://github.com/user-attachments/assets/8a30b4a6-d76d-435f-a694-474f8fbaf630" />



### Evidence 3: Hexadecimal Decoding

Hexadecimal decoding demonstrates how encoded DNS query content can be converted into readable text.

A decoding screenshot may be added to further document the investigation.

---

## Final Assessment

This investigation demonstrated how DNS can be abused as a covert data transfer mechanism.

By examining DNS queries and decoding hexadecimal information, the lab revealed the exfiltration of sensitive password information.

The exercise strengthened practical skills in:

- Network traffic analysis
- DNS protocol investigation
- Suspicious traffic identification
- Hexadecimal decoding
- MITRE ATT&CK mapping
- Incident response planning
- Security investigation documentation

These skills are directly relevant to entry-level SOC Analyst and Security Operations roles.

---

## Disclaimer

This project was completed in a simulated cybersecurity training environment provided by MYDFIR.

The investigation was conducted for educational and portfolio development purposes.

The relevant exfiltration activity was identified with assistance from the MYDFIR lab walkthrough and subsequently examined in Wireshark.

No production systems were investigated, and no real-world incident response activities were performed.

---

**Author:** Adam Hunter

**Focus:** Security Operations | Network Traffic Analysis | Threat Detection | Incident Investigation
