# 🛡️ Enterprise Perimeter Firewall Deployment & Threat Filtering (pfSense + pfBlockerNG)

**Intern Name:** Muhammad Abuzar  
**Intern ID:** ITSCSB-B02-1003  
**Organization:** ITSimplera Institute / ITSimplera Solutions  
**Track:** Blue Team Internship — Week 2 Assignment  

---

## 📌 Project Overview
This project demonstrates the deployment, configuration, and verification of a virtualized perimeter firewall using **pfSense 2.7.2-RELEASE** and **pfBlockerNG-devel**. The lab enforces DNS-level domain sinkholing, country-level GeoIP blocking, and stateful firewall access controls to secure an internal Local Area Network (LAN).

---

## 🏗️ Lab Network Architecture
* **Firewall:** pfSense 2.7.2-RELEASE (FreeBSD 14.0, VMware VM)
* **WAN Interface (`em0`):** `192.168.43.130/24` (DHCP)
* **LAN Interface (`em1`):** `192.168.1.1/24` (Static Gateway & Unbound DNS Resolver)
* **Admin / Client Machine:** Kali Linux (`192.168.1.100`)

---

## 🔐 Implemented Security Controls

### 1. DNSBL Domain Sinkholing (`pfBlockerNG` + `Unbound`)
* Configured a custom DNSBL group (`Blocked_Sites`) integrated with the **Unbound DNS Resolver** and **DNSBL WebServer/VIP**.
* Blocked unauthorized and high-risk web domains (`facebook.com`, `chatgpt.com`, `instagram.com`, `tiktok.com`).
* Verified via `nslookup` from Kali Linux (`192.168.1.100`), confirming blocked domains resolve to the sinkhole Virtual IP (`10.10.10.1`).

### 2. GeoIP Country-Level Blocking (Netherlands)
* Configured an IPv4 country zone alias (`pfB_GeoIP_Netherlands_v4`) using official IPdeny zone feeds (`nl.zone`) with action set to **Deny Both**.
* Successfully loaded **6,352 IPv4 CIDR prefixes** into the firewall alias table to block all inbound and outbound traffic from the Netherlands.

### 3. Stateful WebGUI Administrative Access Hardening
* Enforced least-privilege management access on **Firewall > Rules > LAN**:
  * **Allow Rule:** Permitted TCP ports `80` and `443` (`HTTP`/`HTTPS`) to `LAN address` exclusively from the authorized admin IP (`192.168.1.100`).
  * **Block Rule:** Explicitly blocked all other `LAN subnets` hosts from accessing the pfSense WebGUI.

### 4. Telemetry & Alert Auditing
* Audited real-time DNSBL block logs under **Firewall > pfBlockerNG > Reports > Alerts**, confirming active enforcement and logging of policy violations.

---

## 📄 Full Lab Report & Verification Screenshots
📥 **[View Complete Lab Report PDF (`Muhammad_Abuzar_Week2_pfSense_Assignment.pdf`)](./Muhammad_Abuzar_Week2_pfSense_Assignment.pdf)**
