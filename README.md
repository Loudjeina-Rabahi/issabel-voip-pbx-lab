# Issabel VoIP / IP-PBX & DHCP Server Lab
![Platform](https://img.shields.io/badge/Platform-IssabelPBX%20%2F%20Rocky%20Linux-5E35B1?style=for-the-badge)
![Protocol](https://img.shields.io/badge/Protocol-PJSIP%20%26%20RTP-008080?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-VoIP%20Telephony%20%26%20DHCP-0078D6?style=for-the-badge)

A virtualized Unified Communications and VoIP telephony lab built in **VMware Workstation** using **Issabel (Rocky Linux / Asterisk-based IP-PBX)** acting as both the **DHCP Server** and **VoIP PBX** for two Windows 10 virtual endpoints running **Zoiper**.

## 🎯 Lab Objectives
* Deploy an Issabel IP-PBX server (`Rocky Linux`) in VMware with a static IPv4 address (`192.168.25.100/24`).
* Configure Issabel's integrated **DHCP Server** to automatically assign IP addresses to VoIP client endpoints on the `192.168.25.0/24` subnet.
* Provision **PJSIP** user extensions (`110` and `111`) on UDP/TCP port `5060`.
* Register **Zoiper** softphones on two Windows 10 VMs and verify bidirectional voice call signaling and active call connections.

## 🖥️ VMware Lab Topology & IP Plan

![Issabel VoIP Lab Topology](issabel-voip-topology.drawio.png)

| VM Name | OS / Software | Role | IP Assignment | Extension / User |
| :--- | :--- | :--- | :--- | :--- |
| **ISSABEL (RockyLinux)** | IssabelPBX 2.12 (Rocky Linux) | IP-PBX & DHCP Server | `192.168.25.100/24` (Static) | — |
| **Clone of Win10** | Windows 10 + Zoiper | VoIP Endpoint 1 | DHCP (`192.168.25.0/24`) | `110` (`Hichem`) |
| **Clone of Win10 (2)** | Windows 10 + Zoiper | VoIP Endpoint 2 | DHCP (`192.168.25.0/24`) | `111` (`Chakib`) |

## ⚙️ Key Configurations Implemented
* **Static PBX Addressing & DHCP Service:** Assigned `192.168.25.100/24` to the Issabel server and enabled its built-in DHCP service so both Windows 10 client VMs dynamically lease IP configuration on the voice subnet.
* **PJSIP Extension Provisioning:** Created two Generic PJSIP devices (`Port: 5060`) in IssabelPBX:
  * **Extension `110`:** Assigned to `Hichem`
  * **Extension `111`:** Assigned to `Chakib`
* **Softphone Registration (Zoiper):** Configured SIP accounts (`110@192.168.25.100` and `111@192.168.25.100`) on both Windows 10 virtual machines and verified online registration status.
* **End-to-End Call Testing:** Placed internal calls between `110` and `111`, confirming incoming ring notifications, call pickup, and active two-way session timers (`On the phone`).

## 📸 Screenshots & Evidence

### 1. IssabelPBX System Dashboard (`192.168.25.100`)
![IssabelPBX Dashboard](Dashboard.png)

### 2. PJSIP Extensions Configuration (`110: Hichem` & `111: Chakib`)
![PJSIP Extensions](Extentions%20Configuration.png)

### 3. Zoiper Incoming Call Signaling
![Zoiper Incoming Call](Incoming%20Call%20Signalling1.png)

### 4. Active VoIP Call Established (`110` ↔ `111`)
![Zoiper Active Call](Active%20Call%20Established.png)


## 🧠 Lessons Learned & Troubleshooting
* Configured Issabel to act as the central DHCP server for the isolated VMware network segment so softphone clients obtain valid IP and gateway settings automatically without external router dependencies.
* Used **PJSIP (`Port 5060`)** for modern SIP signaling between Zoiper clients and verified live call establishment across separate virtual machines.
