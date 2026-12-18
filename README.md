
# Network Discovery and Advanced Port Scanning Using Nmap – Lab 03

## Overview
This repository contains a practical network discovery and port scanning lab using Nmap. The exercises were performed in an isolated virtual environment using Kali Linux and a Windows target machine.

## Tools and Environment
- Kali Linux
- Windows VM
- VMware Workstation
- Nmap
- Host-only virtual network

## Lab Activities

### 1. Network Discovery
- Identified Kali Linux and Windows IP addresses.
- Tested connectivity between virtual machines.
- Verified communication within the isolated network.

### 2. TCP Connect Scan
- Explored TCP Connect scanning.
- Identified open and closed TCP ports.

### 3. SYN Scan
- Performed SYN scanning.
- Compared results with TCP Connect scanning.

### 4. UDP Port Scan
- Examined UDP port states.
- Observed open and open|filtered results.

### 5. Scan Without Host Discovery
- Explored the `-Pn` option.
- Examined port responses when host discovery is skipped.

### 6. Saving Scan Results
- Saved Nmap output to a text file.
- Reviewed and interpreted the saved results.

## Key Findings
- TCP Connect and SYN scans identified differences in scan behavior and response times.
- UDP scanning produced open and open|filtered states.
- Firewall settings affected port visibility.
- With the firewall enabled, SSH was visible; disabling it exposed additional services, including RPC, NetBIOS, and SMB.

## Repository Contents
- `Lab_03_Network_Discovery_Nmap_Public.pdf` – Completed lab report with screenshots, observations, and answers.

## Disclaimer
This project is for educational purposes. All scanning was performed against an assigned Windows VM in an isolated host-only network. Only scan systems you own or have explicit permission to assess.
