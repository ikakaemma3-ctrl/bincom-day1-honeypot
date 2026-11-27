# Incident Report: Network Scan Detection via Cowrie Honeypot

**Date:** 5 November 2026
**Analyst:** Emmanuel Ikaka

## Summary
A Cowrie SSH honeypot was deployed in a Docker container, listening on port 2222. An Nmap service-detection scan was run against the honeypot from the same machine (127.0.0.1) to simulate a reconnaissance attempt. The honeypot successfully detected and logged the connection.

## Setup
- Honeypot: Cowrie 3.1.5, deployed via Docker (cowrie/cowrie:latest)
- Listening port: 2222 (mapped from container to host)
- Attacker tool: Nmap, command: nmap -sV -p 2222 127.0.0.1

## Findings
- Nmap identified port 2222 as open, reporting a fake service banner: OpenSSH 9.2p1 Debian 2+deb12u3.
- Cowrie's logs recorded a new connection, immediately followed by connection loss, consistent with Nmap's version-detection probe rather than a real login attempt.
- A packet capture confirmed the full TCP handshake, an SSH banner exchange, and a clean connection close, matching the honeypot's log.

## Analysis
The honeypot behaved as intended: it presented a convincing fake SSH service, logged the incoming connection with source IP and timestamp, and gave no indication to the scanner that it was not a real system. This demonstrates how a honeypot can be used to detect and record reconnaissance activity, such as port scanning, before an attacker reaches real infrastructure.

## Recommendation
In a production environment, this kind of honeypot should be monitored continuously, with alerts raised on new connection attempts, so that reconnaissance activity against a network can be identified and investigated promptly.
