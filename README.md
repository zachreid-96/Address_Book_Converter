# Address Book Converter

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-lightgrey?logo=flask)
![CustomTkinter](https://img.shields.io/badge/GUI-CustomTkinter-green)
![License](https://img.shields.io/badge/License-Proprietary-red)
![Status](https://img.shields.io/badge/Status-Active%20Development-yellow)

> **Note:** Source code for this project is held on a privately hosted Gitea instance per request of SumnerOne, who commissioned commercialization of this tool. While this project is not fully commercialized, the source will remain private.
> This repository serves as a public-facing project reference.

**Author:** Zach Reid | [zforgehub.dev](https://zforgehub.dev)

---

## Overview

The Address Book Converter is a cross-platform tool designed to convert and normalize address book files across multiple printer and copier manufacturers. It was originally developed internally and later commissioned for commercialization by SumnerOne.

It supports both a modern GUI and a full CLI interface, integrates a robust licensing system, and can auto-update from a central server — making it deployable and maintainable at scale across a field technician workforce.

---

## The Problem It Solves

Copier and printer setup technicians regularly deal with address book migrations between devices from different manufacturers. Before this tool:

- Technicians had to manually remember (or look up) the correct CSV format, headers, and encoding for each manufacturer
- Manual conversion was error-prone and time-consuming, often taking an hour or more
- Canon's proprietary `.ABK` format required finding a physical Canon device, importing the file, exporting a CSV, and then performing a full HDD wipe — a process that consumed roughly **3 hours per migration**

This tool eliminates all of that with a single interface that handles the conversion automatically, regardless of source or target manufacturer.

---

## Features

### Conversion
- Converts and normalizes address book files between formats for multiple manufacturers
- Handles Canon's `.ABK` format natively — no physical device required

### Interface
- Modern GUI built with **CustomTkinter**
- Full **CLI mode** for automated and batch workflows
- Both interfaces share the same underlying conversion logic

### Licensing System
- License issuance and validation via a **Flask-based backend API**
- **HMAC-authenticated** API requests on both client and server for secure communication
- Local `.lic` files enable **offline verification** when the server is unreachable
- License types supported:
  - Single activation
  - Multi-seat activation (enforced server-side)
- Expiration and revocation handled gracefully — users are notified without hard crashes

### Auto-Updater
- Standalone `updater` checks the server for the latest release
- Downloads and replaces the current executable automatically
- **SHA256 checksum verification** ensures file integrity before applying any update
- Server returns a `latest.json` manifest containing version info and supported platforms

### Installer
- Collects user information (Name, Email, Company) for license issuance
- Includes a privacy notice acknowledgment step
- Downloads the latest release directly from the server on first install

---

## Technical Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11+ |
| GUI | CustomTkinter |
| Backend / API | Flask |
| API Security | HMAC Authentication |
| License Crypto | `cryptography` (signing + verification) |
| HTTP Client | `requests` |
| Packaging | PyInstaller (executable builds) |

### Architecture Overview

```
address-book-converter/
├── manufacturers/     # Per-manufacturer conversion classes
├── menus/             # GUI menu modules
├── server/            # Flask app, license DB, and API logic
├── settings/          # CSV helpers, hashing, license file utilities
├── updater/           # Update checker and file replacement logic
└── installer/         # First-run setup and license registration
```

---

## CLI Usage

```bash
python main.py --input "input.csv" --manufacturer HP
python main.py --help   # Full list of flags and options
```

CLI mode uses the same conversion functions as the GUI — no feature disparity between interfaces.

---

## Status

Active development. Core conversion, licensing, GUI, CLI, and auto-updater are fully functional. HMAC API security layer is implemented and pending deployment to the production server environment.

---

## Links

- 🌐 [zforgehub.dev](https://zforgehub.dev) — Portfolio & DevHub
