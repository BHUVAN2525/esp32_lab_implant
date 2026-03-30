# ESP32 Lab Implant - Project Requirements Document (PRD)

**Project Name:** ESP32 Hardware Implant for Lab Detection Testing
**Version:** 1.1
**Date:** 2026-03-30
**Author:** bhuva
**Environment:** OSCP+ Lab Testing

---

## 1. Project Overview

### Purpose
Build an ESP32-based hardware implant for educational lab testing to understand implant behavior and develop blue team detection capabilities.

### Scope
- Hardware implant firmware for ESP32 DevKit V1
- C2 command server for implant communication
- IOC documentation for detection development
- Lab testing methodology

### Boundaries
- Educational use only in isolated lab environment
- No deployment on networks without authorization
- Document all IOCs for detection engineering

---

## 2. Objectives

| Objective | Description | Success Criteria |
|-----------|-------------|------------------|
| O1 | ESP32 connects to target WiFi | Device obtains IP, appears in ARP table |
| O2 | Establish C2 communication | HTTP beacons received by C2 server |
| O3 | Execute remote commands | Implant responds to queued commands |
| O4 | Document all IOCs | 10+ IOCs identified and documented |
| O5 | Test detection tools | Suricata/Wireshark detects beaconing |

---

## 3. Functional Requirements

### FR1: Network Connectivity
- ESP32 shall connect to configured WiFi network
- Shall obtain IP via DHCP
- Shall display MAC address for identification
- **IOC:** MAC prefix 24:0A:C4 visible in ARP/DHCP

### FR2: HTTP Beaconing
- Shall send HTTP POST to C2 server every 30 seconds
- Shall include device ID, IP, MAC, status, RSSI
- **IOC:** Regular interval HTTP POSTs
- **IOC:** User-Agent "ESP32HTTPClient/1.0"

### FR3: Command Execution
- Shall poll C2 server for pending commands
- Shall execute received commands
- Shall return command results to C2
- Supported commands: ping, shell, status, sleep, exfil

### FR4: DNS Tunneling (Optional)
- Shall use DNS queries for covert C2 channel
- Subdomain format: `<implant_id>.<cmd>.<domain>`
- **IOC:** Unusual subdomain patterns in DNS logs

### FR5: SD Card Exfiltration
- Shall read files from SD card
- Shall exfiltrate data to C2 server
- Supports file listing and reading

### FR6: Sleep Mode
- Shall enter deep sleep to reduce detection
- Shall wake at configured intervals
- **IOC:** Periodic wake patterns

### FR7: AP Mode (v1.1)
- ESP32 shall create WiFi Access Point
- AP SSID: "ESP32_IMPLANT"
- AP IP: 192.168.4.1
- **IOC:** SSID visible in probe requests

### FR8: SSH Server (v1.1)
- Shall listen on port 22
- Shall accept SSH connections
- Shall execute shell commands
- **IOC:** SSH from unusual device (ESP32)
- **IOC:** SSH banner "ESP32SSH"

---

## 4. Technical Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      LAB NETWORK                             │
│                                                              │
│  ┌──────────┐         ┌──────────┐         ┌──────────┐   │
│  │   ESP32  │────────►│   C2     │◄─────────│   PC     │   │
│  │  Implant │  HTTP   │  Server  │  HTTP    │  (Attacker│   │
│  │          │  POST   │  :8080  │  GET     │   Control)│   │
│  └──────────┘         └──────────┘         └──────────┘   │
│       │                                            │        │
│       │    ┌──────────┐                          │        │
│       └───►│  SD Card │◄──────────────────────────┘        │
│            │ (Exfil)  │                                     │
│            └──────────┘                                     │
└─────────────────────────────────────────────────────────────┘
```

### Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| Implant Firmware | Arduino/ESP-IDF | Hardware implant |
| C2 Server | Python Flask | Command & control |
| Detection Tools | Wireshark/Suricata | IOC detection |

---

## 5. IOC Requirements

### Network IOCs (Mandatory Documentation)

| IOC ID | Description | Detection Method |
|--------|-------------|------------------|
| IOC-01 | MAC Address 24:0A:C4:* | arp -a, DHCP logs |
| IOC-02 | Beacon interval 30s | Wireshark, tcpdump |
| IOC-03 | User-Agent ESP32HTTPClient | HTTP logs, proxy |
| IOC-04 | Regular traffic patterns | NetFlow, SiLK |
| IOC-05 | Small fixed packet sizes | Traffic analysis |

### Device IOCs (Optional Documentation)

| IOC ID | Description | Detection Method |
|--------|-------------|------------------|
| IOC-06 | DHCP vendor fingerprint | DHCP server logs |
| IOC-07 | Deep sleep wake patterns | Power monitoring |
| IOC-08 | DNS tunnel subdomains | DNS query logs |

---

## 6. Testing Requirements

### TR1: Functional Testing
- [ ] ESP32 connects to WiFi successfully
- [ ] C2 server receives beacons
- [ ] Commands execute on implant
- [ ] Data exfiltration works

### TR2: Detection Testing
- [ ] Wireshark captures beacon traffic
- [ ] Suricata generates alerts
- [ ] MAC address visible in ARP
- [ ] User-Agent logged in HTTP

### TR3: Documentation
- [ ] All IOCs documented in IOCs.md
- [ ] Detection rules created
- [ ] Test results recorded

---

## 7. Acceptance Criteria

### AC1: Core Functionality
- [x] Project structure created
- [x] Firmware compiles without errors
- [ ] C2 server runs successfully
- [ ] Implant connects to WiFi
- [ ] Beacons sent every 30 seconds

### AC2: Detection
- [ ] Regular HTTP POSTs visible in Wireshark
- [ ] ESP32 MAC prefix identified
- [ ] User-Agent logged
- [ ] Detection rules created

### AC3: Documentation
- [ ] README.md complete
- [ ] IOCs.md with 10+ signatures
- [ ] PRD.md created

---

## 8. Constraints

| Constraint | Description |
|------------|-------------|
| C1 | Lab environment only - isolated network |
| C2 | No unauthorized network testing |
| C3 | Educational purpose only |
| C4 | Document all activities for OSCP report |

---

## 9. Future Enhancements (Out of Scope)

- TLS encryption for C2 traffic
- Custom MAC address (MAC spoofing)
- WiFi probe request harvesting
- Bluetooth beaconing
- Mesh networking between implants

---

## 10. References

- MITRE ATT&CK: T1041 (Exfiltration Over C2 Channel)
- MITRE ATT&CK: T1082 (System Information Discovery)
- ESP32 Documentation: espressif.com
- Arduino IDE: arduino.cc

---

**Approved by:** ____________________
**Date:** ____________________
**Purpose:** OSCP+ Lab Testing - Educational Use Only