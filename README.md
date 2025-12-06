# React/Next.js RCE Exploit (CVE-2025-55182)

**A proof-of-concept exploitation tool for the critical "React2Shell" vulnerability affecting Next.js App Router and React Server Components.**

![Go Version](https://img.shields.io/badge/go-%3E%3D1.20-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Vulnerability](https://img.shields.io/badge/CVE-2025--55182-critical)

---

## ⚠️ Disclaimer
**This tool is for educational purposes and authorized security testing only.**
Unauthorized scanning or exploitation of systems you do not own is illegal. The author assumes no responsibility for misuse. Use responsibly.

---

## 📖 Overview
This tool automates the exploitation of **CVE-2025-55182**, a deserialization vulnerability in the "Flight" protocol used by React Server Components (RSC).

It allows security researchers to verify the vulnerability by:
1.  **Leaking Command Output:** Executing commands and retrieving the output via error digests (Blind RCE bypass).
2.  **Reverse Shells:** Automating the injection of reverse shell payloads.
3.  **Integrated Listener:** Automatically spawning a Netcat listener to catch the shell connection.

### Targeted Versions
* **Next.js:** 15.0.0 - 15.0.3, and Canary builds `14.3.0-canary.77`+.
* **React:** 19.0.0, 19.1.0 (specifically `react-server-dom-*` packages).

---

## 🚀 Installation

Ensure you have [Go installed](https://go.dev/dl/).

1.  **Clone or Download** the `exploit.go` file.
2.  **Run directly:**
    ```bash
    go run exploit.go
    ```
3.  **(Optional) Build binary:**
    ```bash
    go build -o react_rce exploit.go
    ./react_rce
    ```

---

## 🛠️ Usage

The tool features two modes: an **Interactive Wizard** for ease of use, and **CLI Flags** for scripting/automation.

### 1. Interactive Mode
Simply run the tool without arguments. It will guide you through target selection, payload choice, and listener setup.

```bash
go run exploit.go
