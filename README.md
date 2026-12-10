# 🛡️ AI Security Copilot

> An AI-powered security assistant that helps security analysts detect, analyze, and report threats — with a live dashboard, local database, and automated logging.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS-lightgrey)

---

## 📖 Overview

**AI Security Copilot** is a Python-based security automation tool built to assist SOC analysts and ethical hackers with:

- Parsing authentication and web access logs
- Detecting suspicious patterns (brute-force, unusual access, anomalies)
- Storing findings in a local SQLite database
- Visualizing security insights through an interactive dashboard
- Generating automated reports

It is designed to be **lightweight, offline-first, and easy to extend**.

---

## ✨ Features

- 🤖 **AI-assisted analysis** of security logs
- 📊 **Interactive dashboard** with Plotly charts
- 🗄️ **SQLite-backed** storage (`security_copilot.db`)
- 🖥️ **GUI mode** via `copilot_gui.py`
- 🧪 **Test suite** included (`copilot_test.py`)
- 📁 **Automated report generation** in `reports/`
- 📝 **Log monitoring** for `test_auth.log` and `web_access.log`
- 🔌 **Modular design** — use as CLI, GUI, or import as library

---

## 🗂️ Project Structure
