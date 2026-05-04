# 🛡️ RedTeam-Adversary-Sim-01

![Security](https://img.shields.io/badge/Security-Research-red?style=for-the-badge&logo=kali-linux)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-blue?style=for-the-badge)

> **Kumpulan laporan teknis (write-ups) dan dokumentasi laboratorium yang berfokus pada taktik keamanan ofensif, pola pengintaian (reconnaissance), dan simulasi serangan siber di lingkungan terkendali.**

---

### 🛠️ Adversary Environment
| Component | Specification |
| :--- | :--- |
| **Operating System** | Kali Linux 2026.1 (Rolling Release) |
| **Primary Tools** | SET, Burp Suite Professional, Nmap, FFUF |
| **Scripting** | Python 3.12, Bash, PowerShell |
| **Focus Area** | API Security, Social Engineering, Recon |

---

### 🧪 Research Logs (Write-ups)
Berikut adalah daftar dokumentasi pengujian penetrasi yang telah dilakukan:

| Date | Target / Case | Category | Report Link |
| :--- | :--- | :--- | :--- |
| 2026-05-04 | **API Enumeration Research** | Reconnaissance | [View Report](./Writeups/Klinisia-Analysis.md) |
| 2026-05-05 | **Credential Harvesting Lab** | Social Engineering | [View Report](./Writeups/SET-Simulation.md) |
| 2026-05-06 | **Subdomain Takeover Scan** | Infrastructure | *In Progress* |

---

### ⛓️ Attack Methodology
Proyek ini mengikuti standar **PTES** (Penetration Testing Execution Standard):
1. **Pre-engagement:** Menentukan scope dan lingkungan sandbox.
2. **Intelligence Gathering:** Menggunakan teknik OSINT dan aktif scanning.
3. **Threat Modeling:** Menentukan vektor serangan berdasarkan temuan recon.
4. **Vulnerability Analysis:** Mencari celah pada endpoint atau protokol yang tidak aman.
5. **Exploitation:** (Simulasi) Membuktikan dampak dari celah yang ditemukan.

---

### ⚠️ Legal Disclaimer
**PENTING:** Isi dari repositori ini hanya untuk tujuan pendidikan, sertifikasi, dan pengembangan etis. Melakukan aktivitas pengujian penetrasi tanpa izin tertulis pada target adalah tindakan ilegal. Penulis tidak bertanggung jawab atas kerugian atau tindakan hukum yang timbul akibat penyalahgunaan informasi ini.

---
**Developed by:** [Username Lu] | © 2026
