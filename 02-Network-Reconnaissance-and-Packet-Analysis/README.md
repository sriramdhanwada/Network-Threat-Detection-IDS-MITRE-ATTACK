# Section 02 — Network Reconnaissance and Packet Analysis

## 1. Objective

The objective of this section was to simulate controlled network reconnaissance using Nmap, capture the resulting network traffic using tcpdump, analyze TCP communication patterns in Wireshark, and examine Suricata events forwarded to Splunk Cloud.

This investigation demonstrates how a SOC analyst can identify network scanning activity, examine exposed services, understand TCP connection behavior, and investigate network events using an IDS and SIEM.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker / Traffic Generator | Kali Linux |
| Kali IP Address | 192.168.56.101 |
| Target / IDS Sensor | Ubuntu Server |
| Ubuntu IP Address | 192.168.56.104 |
| Monitoring Interface | enp0s8 |
| Network | VirtualBox Host-Only — 192.168.56.0/24 |
| Reconnaissance Tool | Nmap |
| Packet Capture Tool | tcpdump |
| Packet Analysis Tool | Wireshark |
| IDS | Suricata 7.0.3 |
| SIEM | Splunk Cloud |

## 3. Network Reconnaissance Using Nmap

Controlled reconnaissance scans were performed from Kali Linux against the Ubuntu Server at `192.168.56.104`.

Three Nmap scan types were used to examine the target system.

### 3.1 TCP SYN Scan

A TCP SYN scan (`-sS`) was performed to identify open and closed TCP ports.

**Command:**

```bash
sudo nmap -sS -Pn 192.168.56.104
```

**Findings:**

- TCP port 22 was identified as open.
- 999 TCP ports were reported as closed.
- The scan provided an initial view of the target's exposed TCP services.

### 3.2 Service Version Detection

Nmap service version detection (`-sV`) was used to identify the service running on the discovered open port.

**Command:**

```bash
sudo nmap -sV -Pn 192.168.56.104
```

**Findings:**

| Attribute | Result |
|---|---|
| Port | 22/tcp |
| Service | SSH |
| Software | OpenSSH |
| Version | 9.6p1 Ubuntu 3ubuntu13.20 |

### 3.3 Aggressive Scan

An Nmap aggressive scan (`-A`) was performed to collect additional information about the target.

**Command:**

```bash
sudo nmap -A -Pn 192.168.56.104
```

**Findings:**

- Service and version information.
- SSH host key information.
- Linux operating system family identification.
- Network distance of one hop.

The exact operating system version was not conclusively identified by Nmap.

## 4. Packet Capture and Wireshark Analysis

Network traffic generated during the reconnaissance activity was captured using tcpdump on the Ubuntu monitoring interface.

**Capture command:**

```bash
sudo tcpdump -i enp0s8 -nn -s0 -w ~/section02_nmap_scans.pcap host 192.168.56.101
```

**Command parameters:**

- `-i enp0s8` — Capture traffic on the Host-Only interface.
- `-nn` — Disable hostname and service-name resolution.
- `-s0` — Capture the full packet.
- `-w` — Save captured traffic to a PCAP file.
- `host 192.168.56.101` — Capture traffic associated with the Kali system.

### Capture Summary

**Capture file:** `section02_nmap_scans.pcap`

| Attribute | Result |
|---|---|
| Total Packets | 6,354 |
| Packets Received by Filter | 6,354 |
| Packets Dropped | 0 |
| Capture Size | Approximately 473 KB |
| Capture Format | PCAP |

The captured traffic was opened in Wireshark for offline analysis.

### TCP Communication Analysis

The following TCP packet sequence was observed:

1. SYN — Kali initiated a TCP connection attempt.
2. SYN-ACK — Ubuntu responded, indicating an open TCP port.
3. RST — Kali reset the connection instead of completing the TCP handshake.

This sequence is consistent with TCP SYN scanning behavior.

The investigated TCP conversation contained three packets with a total size of 178 bytes.

## 5. Suricata and Splunk Investigation

Suricata EVE JSON events generated during the reconnaissance activity were forwarded to Splunk Cloud.

Splunk was used to examine network events associated with the Ubuntu target.

An SSH-related Suricata event was identified during the investigation.

**Important observation:**

The SSH event confirmed that Suricata observed SSH-related network activity. It did not establish that a successful SSH authentication occurred.

The initial reconnaissance activity was not treated as a confirmed scan-specific Suricata alert. Custom SYN scan detection was developed and validated separately in Section 03.

## 6. Investigation Findings

The investigation established the following:

- Kali Linux performed controlled network reconnaissance against Ubuntu Server.
- TCP port 22 was identified as open.
- OpenSSH 9.6p1 Ubuntu 3ubuntu13.20 was identified through service version detection.
- The TCP SYN, SYN-ACK and RST sequence was observed in Wireshark.
- Packet capture successfully recorded 6,354 packets without reported packet drops.
- Suricata-related SSH network activity was available in Splunk Cloud.
- The collected evidence demonstrated how Nmap, packet analysis, IDS monitoring and SIEM investigation complement one another.

## 7. Screenshot Evidence

The following screenshots document the reconnaissance scans, packet analysis and SIEM investigation.

### 7.1 Nmap SYN Scan Results

![Nmap SYN Scan Results](Screenshots/01_Nmap_SYN_Scan_Results.png)

### 7.2 Wireshark TCP Scan Analysis

![Wireshark TCP Scan Analysis](Screenshots/02_Wireshark_TCP_Scan_Analysis.png)

### 7.3 Suricata SSH Event in Splunk

![Suricata SSH Event in Splunk](Screenshots/03_Suricata_SSH_Event_in_Splunk.png)

### 7.4 Nmap Service Version Detection

![Nmap Service Version Detection](Screenshots/04_Nmap_Service_Version_Detection.png)

### 7.5 Nmap Aggressive Scan Results

![Nmap Aggressive Scan Results](Screenshots/05_Nmap_Aggressive_Scan_Results.png)

## 8. Limitations

This section focused on a controlled reconnaissance session using Nmap SYN scanning, service detection and aggressive scanning. Slower scans, fragmented scans and other advanced reconnaissance techniques were not tested.

## 9. Conclusion

This section demonstrated a controlled network reconnaissance investigation using Nmap, tcpdump, Wireshark, Suricata and Splunk Cloud.

The investigation identified the exposed SSH service, examined TCP scanning behavior, preserved network traffic for offline analysis, and verified related IDS events in the SIEM.

The findings provided the foundation for custom network scan detection and detection validation in Section 03.
