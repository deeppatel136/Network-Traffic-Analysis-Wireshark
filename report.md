# Network Traffic Analysis Report

## Task Details
- Task: 05
- Title: Capture and Analyze Network Traffic Using Wireshark
- Author: Deep Patel
- Operating System: Windows
- Tool: Wireshark

## 1. Objective
To capture and analyze network packets and understand different network protocols.

## 2. Protocol Analysis

### DNS (Domain Name System)
- Display Filter: `dns`
- Purpose: Converts domain names into IP addresses.
- Expected Observation: DNS queries and responses.

### TCP (Transmission Control Protocol)
- Display Filter: `tcp`
- Purpose: Provides reliable communication between devices.
- Expected Observation: TCP packets and connection establishment using SYN, SYN-ACK and ACK.

### ICMP (Internet Control Message Protocol)
- Display Filter: `icmp`
- Purpose: Tests network connectivity.
- Expected Observation: Echo request and echo reply packets generated using the ping command.

## 3. Packet Details
The following packet fields are examined during network traffic analysis:

| Field | Description |
|---|---|
| Source | Sender IP address |
| Destination | Receiver IP address |
| Protocol | Communication protocol |
| Length | Packet size in bytes |
| Time | Packet capture time |
| Info | Additional packet information |

## 4. Key Findings
- DNS is responsible for domain name resolution.
- TCP provides reliable data transmission.
- ICMP helps verify network connectivity.
- Wireshark provides detailed information about network packets.
- Display filters help isolate specific network protocols.

## 5. Security Importance
Wireshark helps cybersecurity professionals monitor network traffic, investigate suspicious communication, identify unusual network activity and troubleshoot network-related problems.

## 6. Conclusion
Network traffic analysis provides practical knowledge of packet capturing, protocol identification, traffic filtering and network communication using Wireshark.
