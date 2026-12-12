# Network Threat Detection, IDS & MITRE ATT&CK Investigation

## Project Overview

This project demonstrates a practical network threat detection and investigation workflow using Suricata IDS, Nmap, Wireshark, Splunk Cloud, and the MITRE ATT&CK framework.

The lab focuses on identifying network reconnaissance, developing and validating a custom Suricata detection rule, investigating IDS alerts in a SIEM, and analyzing an offline PCAP containing network traffic consistent with NetSupport Manager remote-access communication.

The project follows a practical SOC investigation approach:

**Setup → Network Reconnaissance → Custom Detection Engineering → PCAP Investigation → Investigation & MITRE ATT&CK Mapping**

---

## Project Objectives

- Configure Suricata IDS on an Ubuntu Server.
- Integrate Suricata EVE JSON logs with Splunk Cloud.
- Perform controlled network reconnaissance using Nmap.
- Capture and analyze network traffic using tcpdump and Wireshark.
- Develop and validate a custom Suricata TCP SYN scan detection rule.
- Investigate IDS alerts and detection timelines using Splunk SPL.
- Analyze an offline PCAP to identify suspicious network communication.
- Map observed activities to relevant MITRE ATT&CK techniques.
- Document investigation findings, evidence, and limitations.

---

## Lab Environment

| Component | Details |
|---|---|
| Attacker / Traffic Generator | Kali Linux |
| Attacker IP | `192.168.56.101` |
| IDS Sensor / Target | Ubuntu Server |
| Ubuntu IP | `192.168.56.104` |
| Windows Host | Windows 11 |
| Windows Host IP | `192.168.56.1` |
| Network | VirtualBox Host-Only |
| Network Range | `192.168.56.0/24` |
| IDS | Suricata 7.0.3 |
| SIEM | Splunk Cloud |
| Log Forwarder | Splunk Universal Forwarder |
| Packet Analysis | Wireshark and tcpdump |
| Reconnaissance | Nmap |
| Threat Mapping | MITRE ATT&CK |

### Network Architecture

```text
                 Splunk Cloud
                      |
             Splunk Universal
                Forwarder
                      |
              Ubuntu Server
             192.168.56.104
              Suricata IDS
                      |
          VirtualBox Host-Only
              192.168.56.0/24
                      |
             -----------------
             |               |
         Kali Linux       Windows 11
      192.168.56.101     192.168.56.1
        Attacker          Host System
```

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Suricata | Network intrusion detection and custom rule development |
| Splunk Cloud | Centralized log collection, searching, and alert investigation |
| Splunk Universal Forwarder | Forwarding Suricata logs to Splunk |
| Nmap | Network reconnaissance and service discovery |
| Wireshark | Packet-level network traffic analysis |
| tcpdump | Network packet capture |
| Kali Linux | Controlled network traffic generation |
| Ubuntu Server | IDS sensor and monitoring system |
| MITRE ATT&CK | Mapping observed activities to adversary techniques |

---

## Project Structure

```text
Network-Threat-Detection-IDS-MITRE-ATTACK/
│
├── README.md
│
├── 01-Suricata-IDS-Setup-and-SIEM-Integration/
│   ├── README.md
│   └── Screenshots/
│
├── 02-Network-Reconnaissance-and-Packet-Analysis/
│   ├── README.md
│   └── Screenshots/
│
├── 03-Custom-Detection-Engineering/
│   ├── README.md
│   └── Screenshots/
│
├── 04-PCAP-Investigation/
│   ├── README.md
│   └── Screenshots/
│
├── 05-Investigation-and-MITRE-Mapping/
│   ├── README.md
│   └── Screenshots/
│
├── Rules/
│   └── local.rules
│
└── Reports/
    ├── SOC_Network_Investigation_Report.pdf
    └── SOC_Network_Investigation_Report.docx
```

---

## Project Sections

### Section 01 — Suricata IDS Setup and SIEM Integration

**Objective:** Configure Suricata IDS on Ubuntu Server and forward its EVE JSON logs to Splunk Cloud.

**Activities performed:**

- Installed and configured Suricata 7.0.3.
- Configured the monitoring interface `enp0s8`.
- Updated the Emerging Threats Open ruleset.
- Configured `HOME_NET` as `192.168.56.0/24`.
- Validated the Suricata configuration and service.
- Integrated Suricata EVE JSON logs with Splunk Cloud.
- Generated baseline network traffic and verified log ingestion.

**Key results:**

- Suricata service running successfully.
- 53,666 rules loaded during initial configuration.
- EVE JSON events successfully forwarded to Splunk Cloud.
- Verified event types included `flow`, `stats`, `alert`, `dhcp`, and `ssh`.

[View Section 01](01-Suricata-IDS-Setup-and-SIEM-Integration/README.md)

---

### Section 02 — Network Reconnaissance and Packet Analysis

**Objective:** Perform controlled network reconnaissance and investigate the resulting network traffic.

**Activities performed:**

- Executed Nmap SYN scan using `-sS`.
- Performed service version detection using `-sV`.
- Performed aggressive scanning using `-A`.
- Captured reconnaissance traffic using tcpdump.
- Analyzed TCP communication patterns in Wireshark.
- Reviewed related Suricata events in Splunk Cloud.

**Key results:**

- TCP port 22 identified as open.
- 999 of the remaining scanned ports identified as closed.
- OpenSSH 9.6p1 Ubuntu 3ubuntu13.20 identified.
- TCP SYN, SYN-ACK, and RST packet patterns observed.
- Related network telemetry reviewed in Splunk.

[View Section 02](02-Network-Reconnaissance-and-Packet-Analysis/README.md)

---

### Section 03 — Custom Detection Engineering

**Objective:** Develop and validate a custom Suricata rule to detect TCP SYN scanning activity.

**Activities performed:**

- Created a custom Suricata detection rule.
- Configured the rule to identify TCP SYN packets.
- Applied a detection filter based on source IP.
- Validated the rule configuration.
- Loaded the custom rule into Suricata.
- Performed a controlled positive detection test.
- Investigated the resulting alerts in Splunk.
- Conducted a negative detection test.

**Custom Rule SID:** `1000001`

**Detection rule:**

```suricata
alert tcp any any -> $HOME_NET any (msg:"LOCAL TCP SYN scan detected"; flags:S; flow:stateless; detection_filter: track by_src, count 20, seconds 10; sid:1000001; rev:1;)
```

**Key results:**

- Custom rule successfully loaded.
- Suricata loaded 53,667 rules after adding the custom rule.
- Controlled Nmap SYN scan generated custom detection alerts.
- Splunk recorded 980 events associated with SID `1000001`.
- Five ordinary SSH connections from Kali to Ubuntu were observed in Suricata flow logs without triggering custom detection SID `1000001`, confirming that the rule did not alert on this below-threshold test traffic.

[View Section 03](03-Custom-Detection-Engineering/README.md)

---

### Section 04 — PCAP Investigation

**Objective:** Analyze an offline packet capture to identify suspicious network communication and extract relevant investigation evidence.

**PCAP source:** Malware-Traffic-Analysis.net — *Easy as 123*, 28 February 2026.

**Activities performed:**

- Acquired and extracted the exercise PCAP.
- Examined protocol distribution and IPv4 conversations.
- Investigated DNS and HTTP traffic.
- Analyzed suspicious TCP communication.
- Examined HTTP POST requests and TCP streams.
- Identified host information and reviewed TLS certificate details.
- Investigated traffic consistent with NetSupport Manager communication.

**Key results:**

- 15,512 packets analyzed.
- 102 network conversations identified.
- Internal host identified as `10.2.28.88`.
- NetBIOS name identified as `DESKTOP-TEYQ2NR`.
- External endpoint `45.131.214.85:443` investigated.
- Repeated HTTP POST requests to `/fakeurl.htm` observed.
- NetSupport Manager identification strings and `CMD=POLL` requests observed.

The evidence was consistent with NetSupport Manager remote-access communication. However, the PCAP alone does not establish unauthorized access or successful compromise.

No malware was executed during the investigation.

[View Section 04](04-PCAP-Investigation/README.md)

---

### Section 05 — Investigation and MITRE Mapping

**Objective:** Consolidate detection and investigation findings, examine alert distribution and timelines, and map observed activities to MITRE ATT&CK.

**Activities performed:**

- Reviewed Suricata alert distribution in Splunk.
- Investigated custom detection SID `1000001`.
- Examined source and destination IP addresses.
- Analyzed the custom detection timeline.
- Mapped observed network activities to MITRE ATT&CK.
- Consolidated investigation findings and limitations.

**Key results:**

| Alert Signature | Signature ID | Severity | Events |
|---|---:|---:|---:|
| LOCAL TCP SYN scan detected | 1000001 | 3 | 980 |
| SURICATA ICMPv4 unknown code | 2200025 | 3 | 40 |
| ET INFO Possible Kali Linux hostname in DHCP Request Packet | 2022973 | 1 | 7 |

The 40 ICMP alert events are believed to relate to the baseline connectivity testing performed in Section 01, although their specific packet-level cause was not independently confirmed.

The 980 custom detection events represent repeated alerts generated during one controlled Nmap scan, not 980 separate scans.

### MITRE ATT&CK Mapping

| Technique ID | Technique | Tactic |
|---|---|---|
| T1046 | Network Service Discovery | Discovery |
| T1219.002 | Remote Desktop Software | Command and Control |

[View Section 05](05-Investigation-and-MITRE-Mapping/README.md)

---

## Final Investigation Findings

| Investigation Area | Findings |
|---|---|
| Network Reconnaissance | Controlled Nmap scans identified TCP port 22 as open and 999 of the remaining scanned ports as closed. |
| Service Detection | OpenSSH 9.6p1 Ubuntu 3ubuntu13.20 was identified on the Ubuntu target. |
| Packet Analysis | TCP SYN, SYN-ACK, and RST communication patterns were observed during reconnaissance. |
| Custom Detection | Suricata detected controlled TCP SYN scanning activity using custom rule SID 1000001. |
| SIEM Investigation | Splunk Cloud recorded 980 events associated with the custom detection. |
| Offline PCAP Investigation | Traffic consistent with NetSupport Manager remote-access communication was identified. |
| MITRE ATT&CK | Observed activities were mapped to T1046 and T1219.002. |

### Investigation Limitations

- The 980 custom detection events represent repeated alerts from one controlled scan, not separate security incidents.
- The custom detection rule was evaluated using controlled laboratory traffic and may require further tuning in production.
- The negative detection test validated five ordinary SSH connections below the configured detection threshold. No custom alert (SID 1000001) was generated.
- The 40 ICMP alert events were not independently correlated to a specific packet-level cause.
- The offline PCAP investigation identified traffic consistent with NetSupport Manager communication but did not establish successful compromise.

---

## Lessons Learned

- Suricata's monitoring interface must match the actual host-only adapter name; an initial misconfiguration (`eth0` vs `enp0s8`) caused a service startup failure.
- Not every protocol produces its own EVE JSON `event_type` — ICMP traffic surfaces under `flow` and `alert` event types rather than its own `icmp` category.
- `detection_filter` can generate alerts for subsequent qualifying packets after the threshold is met, not just once per incident. Alert-volume tuning matters even for a correctly working rule.
- Negative detection testing requires confirmation of sensor visibility and traffic ingestion. In this test, five ordinary SSH connections were visible in Suricata flow logs without triggering the custom detection rule.

---

## Skills Demonstrated

- Network reconnaissance and service discovery
- Network packet capture and analysis
- Intrusion Detection System configuration
- Suricata rule development and validation
- SIEM log ingestion and investigation
- Splunk Search Processing Language (SPL)
- Network traffic investigation
- Detection engineering
- Security alert triage
- MITRE ATT&CK mapping
- Investigation documentation and evidence handling

---

## Project Report

The complete investigation report is available in both PDF and editable DOCX formats.

- [SOC Network Investigation Report – PDF](Reports/SOC_Network_Investigation_Report.pdf)
- [SOC Network Investigation Report – DOCX](Reports/SOC_Network_Investigation_Report.docx)

---

## Conclusion

This project demonstrates a practical network threat detection and investigation workflow using Suricata IDS, Nmap, Wireshark, tcpdump, Splunk Cloud, and MITRE ATT&CK.

By combining controlled reconnaissance, custom detection engineering, SIEM investigation, and offline PCAP analysis, the project illustrates how network telemetry can be collected, analyzed, and used to investigate potentially suspicious activity.

The investigation findings were documented with supporting evidence, while distinguishing between confirmed observations, suspected behavior, and limitations.

**Project Focus:** Network Threat Detection | IDS | SIEM | Detection Engineering | Packet Analysis | MITRE ATT&CK
