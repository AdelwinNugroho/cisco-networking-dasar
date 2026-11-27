# 🚀 Panduan Lab Cisco Networking Dasar

Selamat datang di repositori belajar **Cisco Networking Dasar**. Repositori ini disusun sebagai materi praktikum mandiri mingguan untuk mendampingi sesi pertemuan tatap muka / online meeting.

---

## 📌 Silabus & Struktur Materi

### 📂 [01. Foundational & Device Management (Layer 1 / Hardware)](./01-Foundational-Management/)
* [01 - Remote Console & Basic Commands](./01-Foundational-Management/01-console-basic-command.md)
* [02 - Remote Perangkat (SSH & Telnet)](./01-Foundational-Management/02-remote-telnet-ssh.md)
* [03 - Cheatsheet: OSI Layer, Media Transmisi & Jenis Pengiriman](./01-Foundational-Management/03-osi-transmission-cheatsheet.md)
* [04 - Arsitektur Memori (ROM, Flash, RAM, NVRAM) & Ragam OS Cisco (IOS, IOS XE, IOS XR, NX-OS, ASA/FTD)](./01-Foundational-Management/04-cisco-os-memory-architecture.md)
* [05 - Prosedur Password Recovery Router & Switch (Tanpa Hilang Konfigurasi)](./01-Foundational-Management/05-password-recovery-router-switch.md)

### 📂 [02. Layer 2 Switching](./02-Layer-2-Switching/)
* [01 - ARP & Broadcast Domain](./02-Layer-2-Switching/01-arp-broadcast-domain.md)
* [02 - VLAN, Trunking & Access Port](./02-Layer-2-Switching/02-vlan-trunk-access.md)
* [03 - Inter-VLAN Routing (Router-on-a-Stick & Multilayer Switch)](./02-Layer-2-Switching/03-inter-vlan-routing.md)
* [04 - Switch Port Security](./02-Layer-2-Switching/04-port-security.md)
* [05 - EtherChannel (Link Aggregation)](./02-Layer-2-Switching/05-etherchannel.md)

### 📂 [03. Layer 3 Routing](./03-Layer-3-Routing/)
* [01 - Standard Static Route](./03-Layer-3-Routing/01-standard-static-route.md)
* [02 - Default Route (Gateway of Last Resort)](./03-Layer-3-Routing/02-default-route.md)
* [03 - Floating Static Route (Backup / Redundansi Link)](./03-Layer-3-Routing/03-floating-static-route.md)
* [04 - Dynamic Routing (OSPF Single Area)](./03-Layer-3-Routing/04-dynamic-routing-ospf.md)

---

## 🛠️ Software Simulator yang Direkomendasikan
1. **Cisco Packet Tracer** (v8.0+ direkomendasikan untuk pemula)
2. **GNS3** / **EVE-NG** (untuk simulasi IOS nyata jika ingin mendalami lebih lanjut)

---

## 📝 Tips Pengerjaan Lab Mandiri
1. **Pahami Topologi**: Perhatikan skema pengalamatan IP dan interface sebelum mengetik perintah.
2. **Jangan Asal Copy-Paste**: Ketik manual command untuk melatih *muscle memory* dan pemahaman sintaks Cisco IOS.
3. **Verifikasi adalah Kunci**: Selalu jalankan command `show ...` dan uji `ping / traceroute` setelah melakukan konfigurasi.
