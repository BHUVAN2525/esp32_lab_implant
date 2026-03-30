# ESP32 Lab Implant - IOC Documentation
## For Educational Lab Testing & Detection Development

---

## Network-Level IOCs

### 1. Regular Beacon Intervals
- **IOC**: HTTP POST every 30 seconds (configurable)
- **Detection**: Monitor for regular intervals with low entropy
- **Tool**: Suricata, Zeek, Wireshark (expert mode)

```
# Suricata rule example
alert tcp any any -> any any (msg:"ESP32 Beacon Detected"; \
  content:"ESP32HTTPClient"; depth:20; \
  threshold:type both, track by_src, count 10, seconds 60; \
  classtype:trojan-activity; sid:1000001;)
```

### 2. MAC Address Prefix
- **IOC**: ESP32 uses OUI 24:0A:C4 (Espressif Inc.)
- **Detection**: ARP table monitoring, DHCP logs
- **Tool**: `arp -a`, DHCP server logs, Zeek

```
# Look for these MAC prefixes in logs
24:0A:C4:xx:xx:xx  (ESP32)
30:AE:A4:xx:xx:xx  (ESP32-S3)
```

### 3. User-Agent String
- **IOC**: "ESP32HTTPClient/1.0"
- **Detection**: HTTP logs, proxy logs
- **Tool**: Squid proxy, ELK stack, Splunk

### 4. DNS Tunneling Patterns
- **IOC**: Subdomain format `<implant_id>.<cmd>.<domain>`
- **Detection**: DNS query logs, unusual subdomain patterns
- **Tool**: BIND logs, dnstap, Zeek DNS logging

```
# Example suspicious DNS query
IMPLANT_001.C.labdomain.com
# Indicates: implant "IMPLANT_001" needs to check for "C" (command)
```

### 5. AP Mode SSID
- **IOC**: WiFi SSID "ESP32_IMPLANT" in probe requests
- **Detection**: Monitor WiFi probe requests
- **Tool**: Aircrack-ng, Wireshark (monitor mode), Kismet

```
# Filter in Wireshark
wlan.fc.type == 0 && wlan.fc.subtype == 4
```

### 6. AP IP Address
- **IOC**: ARP entry 192.168.4.1 -> ESP32 MAC
- **Detection**: ARP table monitoring
- **Tool**: `arp -a`, `arp-scan`

### 7. SSH from Unusual Device
- **IOC**: SSH connection (port 22) from ESP32 IP
- **Detection**: SSH logs, firewall logs
- **Tool**: `/var/log/auth.log`, Wazuh, Splunk

```
# SSH banner
SSH-2.0-ESP32SSH_1.0
```

### 8. Telnet/SSH on Embedded Device
- **IOC**: TCP port 22 connections to 192.168.4.1
- **Detection**: Port scan detection, connection logs
- **Tool**: Zeek conn.log, Suricata

---

## Device-Level IOCs

### 5. DHCP Fingerprint
- **IOC**: DHCP vendor class identifier
- **Detection**: DHCP server logs
- **OS**: ESP32 identifies as "ESP32" or similar

### 6. Periodic Network Activity
- **IOC**: Regular traffic spikes at consistent intervals
- **Detection**: NetFlow, sFlow, SiLK
- **Pattern**: Every 30-60 seconds, small packet sizes

### 7. Deep Sleep Wake Patterns
- **IOC**: Regular wake from deep sleep
- **Detection**: Power monitoring, network activity correlation
- **Pattern**: Periodic burst of activity after idle period

---

## Traffic Analysis IOCs

### 8. Consistent Packet Sizes
- **IOC**: Similar packet sizes for beacons
- **Detection**: Traffic analysis tools
- **Pattern**: Low variance in packet sizes

### 9. Unencrypted Traffic
- **IOC**: Plaintext HTTP (lab default)
- **Detection**: TLS inspection, SSL visibility
- **Note**: Production would use TLS - still detect certificate anomalies

### 10. Fixed Header Patterns
- **IOC**: Consistent HTTP headers
- **Detection**: HTTP traffic analysis
- **Pattern**: Same User-Agent, Content-Type each request

---

## Detection Rule Examples

### Snort/Suricata
```
# Detect ESP32 beaconing
alert tcp any any -> any $HTTP_PORTS (msg:"ESP32 Implant Beacon"; \
  content:"POST"; http_method; \
  content:"ESP32HTTPClient"; http_user_agent; \
  threshold:type threshold, track by_dst, count 5, seconds 60; \
  classtype:trojan-activity; sid:1000001;)

# Detect DNS tunneling
alert dns $HOME_NET any -> any 53 (msg:"Possible DNS Tunneling"; \
  dns_query; content:"IMPLANT_"; nocase; \
  threshold:type threshold, track by_src, count 10, seconds 300; \
  classtype:trojan-activity; sid:1000002;)
```

### Zeek Scripts
```
# Detect regular beacon intervals
event http_message(c: connection, is_orig: bool, stat: http_message_stat)
{
    if (c$http?$user_agent && "ESP32HTTPClient" in c$http$user_agent)
    {
        print fmt("ESP32 beacon from %s", c$id$orig_h);
    }
}
```

### Wazuh Rules
```
<rule id="100100" level="10">
  <decoded_as>json</decoded_as>
  <field name="user_agent">ESP32HTTPClient</field>
  <description>ESP32 Implant Beacon Detected</description>
</rule>
```

---

## Lab Testing Workflow

### 1. Run Implant
- Flash ESP32 with implant firmware
- Connect to lab network
- Implant begins beaconing

### 2. Run Detection
- Monitor with Wireshark/Suricata
- Watch for beacon patterns
- Document detections

### 3. Refine Detection
- Adjust rules based on findings
- Reduce false positives
- Document detection gaps

### 4. Test Evasion (Optional)
- Modify beacon intervals
- Change User-Agent
- Add encryption
- Retest detection

---

## References

- MITRE ATT&CK: T1041 (Exfiltration Over C2 Channel)
- MITRE ATT&CK: T1082 (System Information Discovery)
- MITRE ATT&CK: T1029 (Scheduled Transfer)
- ET open rules for reference
- Zeek community scripts

---

*For Educational Purposes Only - OSCP+ Lab Environment*
*Document all testing for penetration report*