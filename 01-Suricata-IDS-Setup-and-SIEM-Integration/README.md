# Section 01 — Suricata IDS Setup and SIEM Integration

## 1. Objective

The objective of this section was to deploy Suricata as a Network Intrusion Detection System (NIDS) on Ubuntu Server, configure network traffic monitoring, integrate Suricata logs with Splunk Cloud, and verify successful event collection.

This setup established the monitoring infrastructure used for network reconnaissance detection, custom rule development, and packet investigation in the subsequent sections.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker / Traffic Generator | Kali Linux |
| Kali IP Address | 192.168.56.101 |
| IDS Sensor | Ubuntu Server |
| Ubuntu IP Address | 192.168.56.104 |
| Monitoring Interface | enp0s8 |
| Windows Host | Windows 11 — 192.168.56.1 |
| Network | VirtualBox Host-Only — 192.168.56.0/24 |
| IDS | Suricata 7.0.3 |
| SIEM | Splunk Cloud |
| Log Forwarder | Splunk Universal Forwarder |
| Log Format | EVE JSON |

## 3. Suricata Installation and Configuration

Suricata 7.0.3 was installed on Ubuntu Server and configured to monitor the VirtualBox Host-Only network.

During the initial configuration, the monitoring interface was incorrectly set to `eth0`, which was not available on the system. This caused the initial service startup failure.

The issue was corrected by explicitly configuring the monitoring interface as `enp0s8`.

The following configuration was applied:

- Monitoring interface: `enp0s8`
- HOME_NET: `192.168.56.0/24`
- Detection rules: Emerging Threats Open
- EVE JSON logging: Enabled
- Log location: `/var/log/suricata/eve.json`

The Emerging Threats Open ruleset was updated using `suricata-update`, loading 53,666 enabled rules during the initial setup.

The Suricata configuration was successfully validated using:

```bash
sudo suricata -T
```

The Suricata service was subsequently confirmed active and running.

## 4. Splunk Cloud Integration

The Splunk Universal Forwarder installed on Ubuntu Server was configured to monitor the Suricata EVE JSON log.

**Log source:**

`/var/log/suricata/eve.json`

The following input configuration was used:

```ini
[monitor:///var/log/suricata/eve.json]
disabled = 0
index = main
sourcetype = suricata:eve
```

The Universal Forwarder collected the EVE JSON events and forwarded them to Splunk Cloud.

The ingested events were verified using Splunk Search.

## 5. Baseline Network Traffic Validation

Baseline network connectivity was tested between Kali Linux and Ubuntu Server using ICMP ping.

**Command:**

```bash
ping -c 4 192.168.56.104
```

The test completed successfully with all four packets received.

Suricata recorded baseline network activity in its EVE JSON log, confirming that the configured monitoring interface was receiving network traffic.

## 6. Splunk Event Verification

Suricata EVE JSON events were successfully ingested into Splunk Cloud.

The following SPL query was used to identify the available event types and their counts:

```spl
index=main sourcetype="suricata:eve"
| stats count by event_type
| sort - count
```

**Verified search results:**

| Event Type | Event Count |
|---|---:|
| flow | 25,655 |
| stats | 3,754 |
| alert | 1,027 |
| dhcp | 109 |
| ssh | 46 |

These results confirmed that multiple categories of Suricata network events were successfully forwarded and indexed in Splunk Cloud.

ICMP connectivity was confirmed during baseline testing. However, ICMP did not appear as a separate event type in the verified Splunk search results.

An informational DHCP hostname alert associated with the Kali system was also observed during initial monitoring. This event was not treated as a network scan detection.

## 7. Screenshot Evidence

The following screenshots document the Suricata installation, configuration, service status, and SIEM integration.

### 7.1 Ubuntu Network Interfaces

![Ubuntu Network Interfaces](Screenshots/01_Ubuntu_Network_Interfaces.png)

### 7.2 Suricata Installation Verification

![Suricata Installation Verification](Screenshots/02_Suricata_Installation_Verification.png)

### 7.3 Suricata Service Running

![Suricata Service Running](Screenshots/03_Suricata_Service_Running.png)

### 7.4 Suricata Alerts in Splunk

![Suricata Alerts in Splunk](Screenshots/04_Suricata_Alerts_in_Splunk.png)

### 7.5 Suricata Event Distribution

![Suricata Event Distribution](Screenshots/05_Suricata_Event_Distribution.png)

## 8. Outcome

- Successfully installed and configured Suricata 7.0.3.
- Identified and corrected the initial network interface configuration issue.
- Configured `enp0s8` for Host-Only network monitoring.
- Configured HOME_NET for `192.168.56.0/24`.
- Updated the Emerging Threats Open ruleset and loaded 53,666 enabled rules.
- Enabled EVE JSON logging.
- Integrated Suricata with Splunk Cloud using the Universal Forwarder.
- Verified successful log ingestion through Splunk searches.
- Confirmed baseline network connectivity and monitoring.

## 9. Conclusion

This section established a functional network intrusion detection environment using Suricata IDS and Splunk Cloud.

The successful installation, configuration troubleshooting, baseline traffic validation, and SIEM integration provided the foundation for network reconnaissance detection, custom detection engineering, and offline PCAP investigation in the subsequent sections.
