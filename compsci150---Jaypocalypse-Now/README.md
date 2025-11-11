# 🧠 Python Virus Scanner 🐍  
**Simple, Educational Malware Detection Project**

🔍 *Scan. Detect. Learn.*  
A lightweight malware scanning tool written in **Python**, designed for **educational purposes** to demonstrate how malware detection can work at a fundamental level.

---

## 🛡️ Overview
The **Python Virus Scanner** simulates the process of identifying malicious files and processes on a system.  
It uses signature-based detection techniques powered by **YARA** rules and process monitoring with **psutil**.

> ⚠️ **Disclaimer:**  
> This project is for **learning and demonstration purposes only**.  
> Do **not** use this tool on production systems or real-world malware unless in a controlled, isolated environment (e.g., virtual machine).

---

## 🎯 Features
- 🧩 **File System Scanning:** Recursively scan directories for suspicious files.  
- 🧠 **YARA Rule Matching:** Use customizable YARA signatures for detection.  
- 💻 **Process Scanning:** Inspect active running processes for potential infections.  
- 🎛️ **Command-Line Interface (CLI):** Interactive menu to choose scan types.  
- 🧰 **Modular Design:** Core logic split across multiple files for clarity and maintainability.  
- 🧾 **Logging:** Results stored in logs for review or reporting.

---

## 🧰 Technologies Used
| Tool | Purpose |
|------|----------|
| **Python 3.10+** | Core programming language |
| **YARA-Python** | Signature-based malware detection |
| **psutil** | Process listing and inspection |
| **os / sys / pathlib** | File system management |
| **argparse** *(optional)* | Command-line argument parsing |

---

## ⚙️ Installation
1. Clone the repository:
```bash
git clone https://github.com/yourusername/python-virus-scanner.git
cd python-virus-scanner
