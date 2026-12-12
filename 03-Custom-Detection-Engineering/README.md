# Section 03 — Custom Detection Engineering

## 1. Objective 

The objective of this section was to develop, configure, and validate a custom Suricata detection rule to identify TCP SYN scanning activity.

A controlled Nmap SYN scan was performed against the Ubuntu sensor to generate test traffic. The resulting alerts were investigated in Splunk Cloud to verify that the custom detection rule identified the scanning activity.

A TCP connect scan was also performed as a negative-test attempt to assess the rule's detection behavior.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker / Traffic Generator | Kali Linux |
| Attacker IP | 192.168.56.101 |
| IDS Sensor | Ubuntu Server |
| Sensor IP | 192.168.56.104 |
| Monitoring Interface | enp0s8 |
| IDS | Suricata 7.0.3 |
| SIEM | Splunk Cloud |
| Log Source | /var/log/suricata/eve.json |
| Custom Rule SID | 1000001 |

## 3. Custom Suricata Rule Development

A custom Suricata rule was created to detect TCP SYN scanning activity originating from a source address targeting the protected network.

The following rule was configured:

```suricata
alert tcp any any -> $HOME_NET any (msg:"LOCAL TCP SYN Scan Detected"; flags:S; flow:stateless; detection_filter: track by_src, count 20, seconds 10; sid:1000001; rev:1;)
```

### Rule Explanation

| Rule Component | Description |
|---|---|
| alert | Generates an alert when the rule matches. |
| tcp | Inspects TCP traffic. |
| any any | Matches traffic from any source IP and source port. |
| $HOME_NET any | Targets the configured protected network and any destination port. |
| msg | Defines the alert message. |
| flags:S | Matches TCP SYN packets. |
| flow:stateless | Evaluates packets without requiring an established flow. |
| detection_filter | Applies a source-based threshold of 20 matches within 10 seconds. |
| sid:1000001 | Unique identifier for the custom rule. |
| rev:1 | Rule revision number. |

The rule uses a source-based detection filter to identify repeated SYN activity within the configured time window.

## 4. Rule Configuration and Validation

The custom rule was edited in:

```text
/etc/suricata/rules/local.rules
```

It was then copied into:

```text
/var/lib/suricata/rules/local.rules
```

The latter is the active ruleset directory used by this configuration.

The Suricata configuration was checked, and the service was restarted after the rule was added.

Rule validation confirmed:

- 53,667 rules successfully loaded.
- 0 rules failed.
- Suricata service was active and running.

This confirmed that the custom rule was included in the loaded ruleset.

## 5. Positive Detection Testing

A controlled Nmap SYN scan was performed from Kali Linux against the Ubuntu sensor.

Command:

```bash
sudo nmap -sS -Pn -p 1-1000 192.168.56.104
```

The scan generated TCP SYN traffic targeting the Ubuntu sensor.

Suricata successfully detected the activity using the custom rule.

The generated EVE JSON alerts contained:

| Field | Observed Value |
|---|---|
| Source IP | 192.168.56.101 |
| Destination IP | 192.168.56.104 |
| Protocol | TCP |
| Signature ID | 1000001 |
| Signature | LOCAL TCP SYN scan detected |
| Severity | 3 |
| Alert Action | allowed |

This confirmed that the custom detection rule identified the controlled SYN scanning activity.

## 6. Splunk Alert Investigation

Suricata EVE JSON logs were forwarded to Splunk Cloud through the Universal Forwarder.

The following SPL query was used to investigate the custom detection alerts:

```spl
index=main sourcetype="suricata:eve" alert.signature_id=1000001
| stats count by src_ip dest_ip alert.signature alert.severity
```

The investigation returned:

| Field | Result |
|---|---|
| Source IP | 192.168.56.101 |
| Destination IP | 192.168.56.104 |
| Signature | LOCAL TCP SYN scan detected |
| Severity | 3 |
| Alert Count | 980 |

### Explanation of the 980 Alerts

The controlled Nmap scan generated 980 alert events for the custom rule.

The rule uses a `detection_filter` with a threshold of 20 matching packets within 10 seconds. The resulting alert count reflects repeated qualifying packet matches during the scan rather than a count of separate scanning incidents.

This behavior highlights the importance of evaluating alert volume and tuning detection thresholds to reduce noise in production environments.

## 7. Negative Detection Testing

Two negative tests were performed to validate that the custom rule does not alert on ordinary, below-threshold network traffic.

### Negative Test 1 — TCP Connect Scan (Initial Attempt)

A TCP connect scan was performed against the same 1,000-port range used in the positive test, to compare connect-scan behavior against the SYN-specific custom rule.

**Command:**

```bash
sudo nmap -sT -Pn -p 1-1000 192.168.56.104
```

No matching custom-rule alerts (SID `1000001`) were found in the EVE log for this test.

**Limitation:** Sensor visibility during this specific test window was not independently confirmed. This result alone was therefore treated as inconclusive, not as a validated negative result.

### Negative Test 2 — Confirmed Below-Threshold SSH Traffic

To address the visibility gap identified in Negative Test 1, five ordinary SSH connections were generated from Kali to Ubuntu using `nc`.

**Command:**

```bash
for i in {1..5}; do nc -zv 192.168.56.104 22; done
```

These five connections were confirmed as visible in Suricata's flow logs (`event_type=flow`), verifying that the sensor was actively capturing and recording traffic during the test window.

No custom alert (SID `1000001`) was generated for this below-threshold traffic, confirming the rule correctly did not trigger on ordinary, low-volume SSH connection activity.

**This test resolves the sensor-visibility gap identified in Negative Test 1 and is treated as a validated negative result.**


## 8. Detection Limitations

The following limitations were identified:

- The custom rule focuses specifically on TCP SYN packet patterns.
- The detection threshold may generate a high volume of alerts during large scans.
- The 980-alert result demonstrates the need for threshold tuning and alert-volume evaluation.
- The initial TCP connect scan negative-test attempt (Negative Test 1) could not be independently validated due to unconfirmed sensor visibility. A follow-up test (Negative Test 2) using confirmed-visible SSH traffic validated that the rule correctly did not alert on below-threshold activity.
- Additional testing with different scan rates and traffic patterns would be required to evaluate detection reliability.

## 9. Screenshot Evidence

The following screenshots document the custom detection engineering and investigation process.

### 9.1 Custom Suricata Rule Loaded

![Custom Suricata Rule Loaded](Screenshots/01_Custom_Suricata_Rule_Loaded.png)

### 9.2 Custom SYN Scan Detection

![Custom SYN Scan Detection](Screenshots/02_Custom_SYN_Scan_Detection.png)

### 9.3 Custom Detection in Splunk

![Custom Detection in Splunk](Screenshots/03_Custom_Detection_in_Splunk.png)

## 10. Outcome

The custom Suricata detection rule was successfully developed, configured, and loaded into the active ruleset.

A controlled Nmap SYN scan generated 980 custom detection alerts, which were successfully forwarded to and investigated in Splunk Cloud.

Two negative tests were performed. The initial TCP connect scan attempt was inconclusive due to unconfirmed sensor visibility; a follow-up test using confirmed-visible SSH traffic validated that the custom rule did not alert on ordinary, below-threshold activity.

This section demonstrates practical experience in custom IDS rule development, detection validation, EVE JSON log analysis, and SIEM-based alert investigation.

## 11. Conclusion

This section demonstrated how a SOC analyst can develop and validate a custom network detection rule using Suricata and investigate the resulting alerts through Splunk Cloud.

It also highlighted the importance of understanding detection thresholds, investigating alert volume, and verifying sensor visibility before drawing conclusions from negative testing.
