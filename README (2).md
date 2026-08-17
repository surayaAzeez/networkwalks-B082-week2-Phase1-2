# Network Security & Ethical Hacking Lab Environment Setup

## Project Overview
This repository documents the step-by-step setup of a isolated virtual lab environment for cybersecurity testing and practice, configured on VirtualBox using custom NATNetwork architecture.

## Architecture & IP Addressing Schema
* **Network Type:** NATNetwork (Custom)
* **Subnet:** 10.0.0.0/24
* **Gateway/DNS:** 10.0.0.1 / 10.0.0.2

### Configured Nodes
* **Kali Linux (Attacker Workstation):** 10.0.0.2 /24
* **Windows 10 / Server 2016 (Target Nodes):** 10.0.0.7 /24 – 10.0.0.10 /24
* **Android / Secondary Systems:** 10.0.0.11 /24 – 10.0.0.16 /24

---

## Setup Steps & Execution

### Phase 1: Virtualization & Core Security Workstation
1. Installed **7-Zip** for archive extraction and downloaded **VirtualBox**.
2. Created a custom isolated **NATNetwork** with CIDR range `10.0.0.0/24`.
3. Imported the **Kali Linux** virtual image into VirtualBox.
4. Configured static network settings on Kali Linux within the custom network range.
5. Saved an initial baseline state via VirtualBox **Snapshot**.

*[Insert Screenshot: Kali Linux Network Configuration & Baseline Snapshot]*

---

### Phase 2: Target Virtual Machines & Connectivity Verification
1. Deployed target operating systems (**Windows 10 / Windows 7 / Android**) into VirtualBox.
2. Assigned each target machine to the same `NATNetwork` interface.
3. Configured static IP allocations across all target instances.
4. Verified end-to-end network connectivity between nodes using bidirectional `ping` tests.
5. Took state snapshots across all initialized target instances.

*[Insert Screenshot: Successful Bidirectional Ping Tests Between Kali & Windows]*

---

## Troubleshooting & Resolutions

### Issue: Network Interface Down / Internet Unreachable on Kali Linux 2026.1+
* **Problem:** Kali Linux failed to acquire stable connectivity over the custom `NATNetwork` interface due to duplicate address detection timeouts.
* **Solution:** Modified NetworkManager settings to disable DAD timeout using:
  ```bash
  sudo nmcli connection modify "Wired connection 1" ipv4.dad-timeout 0
  sudo systemctl restart NetworkManager