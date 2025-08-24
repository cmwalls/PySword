# PySword — Encrypted Password Manager (Python + Tkinter)

**PySword** is a lightweight, local password manager. It encrypts your saved accounts using a
key derived from a **master password**, stores them in a local SQLite database, and offers a simple
GUI to add, search, edit, and remove entries.

> ✅ Solo-dev friendly • 🧪 Easy to run • 🔐 Sensible crypto defaults

---

## Features
- **Local encryption** with [cryptography] symmetric ciphers
- **Master password** gate; no plaintext storage
- **SQLite** local database (no internet required)
- **Add / Edit / Search / Delete** credentials
- **Copy-to-clipboard** for quick paste (with auto-clear optional)
- Minimal, responsive **Tkinter** UI

*(If your build includes more—like categories, password generator, or auto-lock—list them here.)*

---

## Quick Start

### 1) Requirements
- Python 3.10+  
- macOS/Windows usually include Tkinter. On Linux, install Tk dev packages (e.g. `sudo apt-get install python3-tk`).

### 2) Setup (venv recommended)
```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
