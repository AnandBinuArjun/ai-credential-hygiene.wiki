# Welcome to the AI Credential Hygiene Assistant Wiki

This wiki serves as the central knowledge base for the **AI Password & Credential Hygiene Assistant**. Here you will find detailed guides on installation, usage, architecture, and contribution.

## 📚 Table of Contents

### 🚀 Getting Started

* **[[Installation Guide]]**: Step-by-step instructions for Windows, macOS, and Linux.
* **[[User Manual]]**: How to run scans, interpret results, and configure the agent.

### 🧠 Technical Documentation

* **[[Architecture Deep Dive]]**: Detailed explanation of the hybrid local-cloud architecture.
* **[[Security Model]]**: How we protect your data using DPAPI and AES-GCM.
* **[[API Reference]]**: Documentation for the Local Agent API and Cloud API.

### 🤝 Community

* **[[Contributing]]**: Guidelines for submitting PRs and reporting bugs.
* **[[Roadmap]]**: Future plans and upcoming features.

---

## ❓ FAQ

**Q: Does this tool upload my passwords to the cloud?**
A: **No.** The raw secrets (passwords, API keys) never leave your device. Only encrypted metadata (risk scores, file paths) is synced to the cloud dashboard if you enable it.

**Q: Is it safe to run on my work laptop?**
A: Yes, the tool is designed to be non-intrusive. It runs in user-space and does not require admin privileges for basic scanning.

**Q: Can I run this offline?**
A: **Yes.** The core functionality (scanning, analysis, local reporting) works 100% offline. The Cloud Sync is optional.
