<div align="center">

<img src="https://img.shields.io/badge/NEXUS%20DFIR-Workspace-06b6d4?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PGNpcmNsZSBjeD0iMTEiIGN5PSIxMSIgcj0iOCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyLjUiLz48bGluZSB4MT0iMjEiIHkxPSIyMSIgeDI9IjE2LjY1IiB5Mj0iMTYuNjUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMi41Ii8+PC9zdmc+" alt="NEXUS DFIR" />

# NEXUS DFIR WORKSPACE

### Advanced Digital Forensics & Incident Response Platform

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Offline](https://img.shields.io/badge/Offline-First-10b981?style=flat-square&logo=cloudflare&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-8b5cf6?style=flat-square)](#license)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-06b6d4?style=flat-square)](#)

> A professional, fully **offline**, single-file HTML forensics toolkit for digital investigators, incident responders, and security researchers. No installation. No server. No internet required.

</div>

---

## 📸 Overview

NEXUS DFIR Workspace is a **zero-dependency, offline-first** DFIR platform that runs entirely in your browser. Built as a single portable HTML file (~92 KB), it provides a suite of powerful forensic tools in an elegant dark-themed interface.

```
💡 Single HTML file → Open in browser → Start investigating
```

---

## ✨ Features

### 🗂️ Evidence Analysis
| Module | Description |
|---|---|
| **Evidence Loader** | Drag & drop forensic evidence files (RAW, DMP, IMG, EXE, BIN, ZIP, E01, AFF) |
| **Cryptographic Hasher** | Generate MD5, SHA-1, SHA-256, SHA-512 hashes for chain of custody |
| **YARA Malware Scanner** | Scan files against custom or built-in YARA rules for malware signatures & IOCs |
| **NSRL Hash Lookup** | Cross-reference file hashes against 50,000+ known software hashes |

### 🌐 Network Forensics
| Module | Description |
|---|---|
| **PCAP Analyzer** | Analyze network capture files, extract packet statistics |
| **Artifact Extractor** | Extract and identify artifacts from digital evidence |

### 🖥️ System Forensics
| Module | Description |
|---|---|
| **Registry Viewer** | Parse and inspect Windows registry hive structures |
| **Memory Analyzer** | Analyze memory dump artifacts |

### 📊 Reporting
| Module | Description |
|---|---|
| **Logs & Reports** | Generate and export forensic investigation reports (PDF via jsPDF) |

---

## 🚀 Quick Start

> **No installation required.** This is a zero-dependency, fully offline HTML application.

### Option 1 — Direct Open (Recommended)
```
1. Download nexus-dfir-workspace.html
2. Double-click the file
3. It opens in your default browser — you're ready!
```

### Option 2 — Clone & Open
```bash
git clone https://github.com/Aslamiya818/nexus-dfir-workspace.git
cd nexus-dfir-workspace

# On Windows
start nexus-dfir-workspace.html

# On macOS
open nexus-dfir-workspace.html

# On Linux
xdg-open nexus-dfir-workspace.html
```

### Option 3 — Live Server (for development)
If you are modifying the tool, you can serve it locally:
```bash
# Using Python (built-in, no install needed)
python -m http.server 8080

# Then visit: http://localhost:8080/nexus-dfir-workspace.html
```

---

## 🖥️ System Requirements

| Requirement | Minimum |
|---|---|
| **Browser** | Chrome 90+, Firefox 88+, Edge 90+, Safari 14+ |
| **Internet** | ❌ Not required (fully offline) |
| **OS** | Windows, macOS, Linux |
| **Server** | ❌ Not required |
| **RAM** | 512 MB (for large evidence files, 2 GB+ recommended) |
| **Storage** | < 1 MB (single HTML file) |

> ⚠️ **Note:** Due to browser security (CORS), some advanced features (e.g., YARA scanning on large files) perform best in **Chromium-based browsers** (Chrome, Edge, Brave).

---

## 📂 Project Structure

```
nexus-dfir-workspace/
│
├── nexus-dfir-workspace.html   # 🔬 The entire application (self-contained)
├── README.md                   # 📖 This file
├── LICENSE                     # ⚖️  MIT License
├── .gitignore                  # 🙈 Git ignore rules
└── CONTRIBUTING.md             # 🤝 Contribution guidelines
```

> This is intentionally a **single-file architecture**. The HTML file contains all CSS, JavaScript, and markup — making it portable and share-friendly.

---

## 🛠️ Supported Evidence Formats

```
Binary / Disk Images:    .raw  .img  .dd  .e01  .aff  .bin
Memory Dumps:            .dmp  .mem  .vmem
Network Captures:        .pcap  .pcapng
Windows Artifacts:       .reg  .evt  .evtx  .lnk
Executables:             .exe  .dll  .sys
Archives:                .zip  .tar  .gz
Generic Binary:          Any file (hex/entropy analysis)
```

---

## 🔒 Privacy & Security

| Property | Value |
|---|---|
| **Network Requests** | None — 100% offline |
| **Data Storage** | No data leaves your machine |
| **Cloud Upload** | Never |
| **Telemetry** | None |
| **Third-party APIs** | None |

All processing happens **locally in your browser**. Your evidence never touches any server.

> ✅ Safe for use in air-gapped forensic environments.

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting pull requests.

```bash
# Fork the repo, then:
git checkout -b feature/your-feature-name
# Make your changes to nexus-dfir-workspace.html
git commit -m "feat: add your feature description"
git push origin feature/your-feature-name
# Open a Pull Request
```

---

## 📋 Changelog

### v1.0.0 — Initial Release
- ✅ Evidence Loader with drag & drop
- ✅ Cryptographic Hasher (MD5, SHA-1, SHA-256, SHA-512)
- ✅ YARA Malware Scanner with custom rule support
- ✅ NSRL Hash Lookup (50,000+ known hashes)
- ✅ PCAP Network Analyzer
- ✅ Windows Registry Viewer
- ✅ Memory Dump Analyzer
- ✅ PDF Report Generation
- ✅ Fully offline, single HTML file architecture

---

## ⚖️ License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## ⚠️ Disclaimer

> NEXUS DFIR Workspace is designed for **legitimate digital forensics and incident response** purposes only. Use responsibly and only on systems and files you are authorized to analyze. The authors are not responsible for misuse of this tool.

---

<div align="center">

Made with 🔍 for the DFIR Community

**[⭐ Star this repo](https://github.com/Aslamiya818/nexus-dfir-workspace)** · **[🐛 Report Bug](https://github.com/Aslamiya818/nexus-dfir-workspace/issues)** · **[💡 Request Feature](https://github.com/Aslamiya818/nexus-dfir-workspace/issues)**

</div>
