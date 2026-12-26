# NTI Network Security Summer Training - Packet Tracer Labs

This repository contains the **Cisco Packet Tracer** network topologies and configurations analyzed and practiced during my **120-hour Network Security Summer Training Program** at the **National Telecommunication Institute (NTI)** in collaboration with **ITIDA** (19 July – 13 August 2026).

## Overview
The topologies in this repository cover core networking and security infrastructure concepts from **Week 2: Network Security Foundations**, focusing on:
* IPv4 Addressing & VLSM Subnetting
* Multi-Router Communication & Static/Dynamic Routing
* Core Network Services (DHCP, DNS, HTTP)
* LAN Switching, VLAN Segmentation & Inter-VLAN Routing
* Wireless LAN (WLAN) Architecture & Client Association
* Enterprise Core-to-Branch Network Design

---

## Repository Contents

### 1. Access & Wireless LAN (WLAN) Topology
* **File:** `Access-Network/Access-Network-Topology.pkt`
* **Description:** A wireless LAN and access network design illustrating how wireless clients (laptops) discover and associate with local **Access Points (APs)** across separate subnets (`192.168.1.0`, `192.168.2.0`, `192.168.3.0`) connected through routers and switches.

![Access Network Topology](./Access-Network/access-topology-screenshot.png)

### 2. VLAN Segmentation Lab
* **File:** `VLAN-Lab/VLAN-Segmentation-Lab.pkt`
* **Description:** A logical network segmentation lab using **Cisco 2960 switches** and an **ISR4331 router** to separate departments into distinct broadcast domains:
  * **VLAN 10 (BA):** `192.168.10.0/24` (`F0/2`)
  * **VLAN 20 (HR):** `192.168.20.0/24` (`F0/3`)
  * **VLAN 30 (IT):** `192.168.30.0/24` (`F0/4`)

![VLAN Segmentation Lab](./VLAN-Lab/vlan-lab-screenshot.png)

### 3. Multi-Phase Network Lab (DHCP, DNS & HTTP)
* **File:** `Multi-Phase-Lab/Multi-Phase-Network-Lab.pkt`
* **Description:** A multi-router topology connecting three routers (R1, R2, R3) across segmented subnets. Network 1 hosts centralized **HTTP, DNS, and DHCP** servers to automate IP addressing, resolve domain names, and serve web requests across routed networks.

![Multi-Phase Network Lab](./Multi-Phase-Lab/multi-phase-screenshot.png)

### 4. Enterprise Network Final Project
* **File:** `Final-Enterprise-Project/Enterprise-Network-Final-Project.pkt`
* **Description:** A comprehensive star-like enterprise topology integrating a centralized core router with six segmented local branches. It combines **VLSM subnetting**, **centralized DHCP (IP Helper)**, **VLAN segmentation**, **wireless access points**, and **inter-branch routing**.

![Enterprise Network Final Project](./Final-Enterprise-Project/project-screenshot.png)

---

## Tools Used
* **Cisco Packet Tracer** (Version 8.2.2)

## Author
* **Malak Ashraf Rezk Adam**
* Cybersecurity Student, Faculty of Computers and Data Science, Alexandria University
* Program: NTI Summer Training - Network Security (2026)