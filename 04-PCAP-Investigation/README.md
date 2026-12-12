# Section 04 — PCAP Investigation

## 1. Objective

The objective of this section was to perform an offline investigation of a network packet capture (PCAP) file using Wireshark.

The investigation focused on identifying suspicious network communications, examining DNS and HTTP activity, analyzing TCP conversations, identifying internal and external hosts, and extracting indicators associated with potentially suspicious remote-access activity.

The investigation was conducted without executing any malware or payloads.

## 2. Investigation Environment

| Component | Details |
|---|---|
| Analysis Platform | Kali Linux |
| Packet Analysis Tool | Wireshark |
| Capture File | 2026-02-28-traffic-analysis-exercise.pcap |
| Capture Source | Malware-Traffic-Analysis.net |
| Exercise Title | Easy as 123 |
| Exercise Date | 28 February 2026 |
| Analysis Type | Offline PCAP Investigation |

## 3. PCAP Acquisition and Preparation

The PCAP was obtained from the Malware-Traffic-Analysis.net exercise titled **Easy as 123**, published on 28 February 2026.

The downloaded archive was extracted on Kali Linux, producing the following capture file:

```text
2026-02-28-traffic-analysis-exercise.pcap
```

The extracted PCAP was opened in Wireshark for offline analysis.

No executable files or malware payloads were run during the investigation.

## 4. Protocol and Network Traffic Analysis

The initial investigation examined the overall protocol distribution and network conversations.

The capture contained:

- 15,512 packets.
- 102 network conversations.
- IPv4 and TCP communication.
- DNS queries and HTTP traffic.
- Multiple internal and external endpoints.

Wireshark's Protocol Hierarchy and IPv4 Conversations views were used to understand the traffic distribution and identify communication patterns requiring further investigation.

## 5. DNS and HTTP Investigation

DNS traffic was examined to identify queried domains and potential indicators of suspicious communication.

The investigation identified DNS queries involving:

```text
easyas123.tech
wpad.easyas123.tech
```

These DNS queries reflect general network activity captured in the exercise and were not observed resolving to `45.131.214.85`, which had no corresponding DNS query identified in the available capture.

The `wpad.easyas123.tech` query is consistent with routine Windows Proxy Auto-Discovery behavior and was not treated as a suspicious indicator.

HTTP traffic was then examined to identify application-level communication.

Repeated HTTP POST requests were observed with the following characteristics:

| Field | Observed Value |
|---|---|
| HTTP Method | POST |
| URI | /fakeurl.htm |
| User-Agent | NetSupport Manager/1.3 |
| Server | NetSupport Gateway/1.92 (Windows NT) |

The HTTP requests also contained fields such as:

```text
CMD=POLL
INFO=1
ACK=1
```

Another request contained:

```text
CMD=ENCD
```

with encoded-looking data.

These indicators were consistent with NetSupport Manager remote-access communication and warranted further investigation.

## 6. Suspicious TCP Conversation Analysis

A suspicious TCP conversation was selected for detailed examination.

| Field | Observed Value |
|---|---|
| Internal Host | 10.2.28.88 |
| External IP Address | 45.131.214.85 |
| Destination Port | 443 |
| TCP Stream ID | 40 |
| Packets | 550 |
| Data Volume | Approximately 96 KB |

The selected TCP stream was examined using Wireshark's Follow TCP Stream functionality.

Although the destination port was 443, the captured application data was decoded as HTTP. Therefore, the port number alone was not treated as proof of HTTPS encryption.

The repeated HTTP POST requests and NetSupport-related headers provided evidence of remote-access software communication.

However, identifying this communication does not independently establish that the host was compromised or that the software was unauthorized.

## 7. Host Identification and TLS Certificate Analysis

### Internal Host Identification

The investigation identified the internal host using captured network information.

| Field | Observed Value |
|---|---|
| Internal IP Address | 10.2.28.88 |
| NetBIOS Name | DESKTOP-TEYQ2NR |
| MAC Address | 00:05:00:41:AE:25 |
| Wireshark Vendor Label | Cisco_41:ae:25 |

The vendor label represents Wireshark's MAC address vendor lookup and does not independently establish the physical device manufacturer.

### TLS Certificate Analysis

A separate TLS certificate was examined during the investigation.

| Field | Observed Value |
|---|---|
| Certificate Common Name | *.events.data.microsoft.com |
| Issuer | Microsoft Secure Server CA 2011 |

This certificate belonged to a separate communication flow and was not treated as evidence of malicious activity.

## 8. Indicators and MITRE ATT&CK Mapping

The investigation identified network indicators consistent with remote-access software communication.

### Observed Indicators

| Indicator | Observation |
|---|---|
| Internal Host | 10.2.28.88 |
| Hostname | DESKTOP-TEYQ2NR |
| External IP | 45.131.214.85 |
| Destination Port | 443 |
| HTTP URI | /fakeurl.htm |
| User-Agent | NetSupport Manager/1.3 |
| Server Header | NetSupport Gateway/1.92 (Windows NT) |
| HTTP Activity | Repeated POST requests |
| Command Fields | CMD=POLL and CMD=ENCD |

### MITRE ATT&CK Mapping

| Technique ID | Technique | Tactic | Investigation Context |
|---|---|---|---|
| T1219.002 | Remote Desktop Software | Command and Control | NetSupport Manager-related communication observed in the PCAP. |

The mapping is based on the observed remote-access software indicators. It does not establish how the software was installed, whether its use was authorized, or whether the host was successfully compromised.

## 9. Investigation Limitations

The following limitations were identified:

- The investigation was limited to the available PCAP data.
- The captured DNS traffic did not establish a DNS resolution linking `45.131.214.85` to a domain.
- The destination port 443 did not establish that the observed application traffic was HTTPS.
- A specific username associated with the suspicious communication could not be identified.
- The separate Microsoft TLS certificate was not considered malicious evidence.
- The presence of NetSupport-related communication does not independently prove unauthorized access or successful compromise.

## 10. Screenshot Evidence

The following screenshots document the PCAP investigation.

### 10.1 Protocol Hierarchy

![Protocol Hierarchy](Screenshots/14_PCAP_Protocol_Hierarchy.png)

### 10.2 IPv4 Conversations

![IPv4 Conversations](Screenshots/15_PCAP_IPv4_Conversations.png)

### 10.3 DNS Analysis

![DNS Analysis](Screenshots/16_PCAP_DNS_Analysis.png)

### 10.4 HTTP Traffic

![HTTP Traffic](Screenshots/17_PCAP_HTTP_Traffic.png)

### 10.5 NetSupport TCP Stream

![NetSupport TCP Stream](Screenshots/18_PCAP_NetSupport_TCP_Stream.png)

### 10.6 HTTP POST Requests

![HTTP POST Requests](Screenshots/19_PCAP_HTTP_POST_Requests.png)

### 10.7 Suspicious TCP Conversation

![Suspicious TCP Conversation](Screenshots/20_PCAP_Suspicious_TCP_Conversation.png)

### 10.8 Host Identification

![Host Identification](Screenshots/21_PCAP_Host_Identification.png)

### 10.9 TLS Certificate Analysis

![TLS Certificate Analysis](Screenshots/22_PCAP_TLS_Certificate_Analysis.png)

## 11. Outcome

The PCAP investigation identified an internal host communicating with an external IP address through repeated HTTP POST requests containing NetSupport Manager-related indicators.

Wireshark was used to examine protocol distribution, network conversations, DNS queries, HTTP requests, TCP streams, host information, and TLS certificate details.

The findings provided network-level indicators for further SOC investigation and demonstrated the importance of examining application-layer evidence rather than relying solely on port numbers or isolated network events.

## 12. Conclusion

This section demonstrated practical packet capture investigation using Wireshark.

The investigation identified suspicious remote-access software communication patterns, extracted relevant network indicators, examined host information, and mapped the observed activity to MITRE ATT&CK.

It also highlighted the importance of distinguishing observed evidence from assumptions when investigating potentially malicious network activity.
