# AI Scanner

A terminal-style network port scanner — Flask backend wraps `nmap`, frontend displays results in a retro green-on-black UI.

> **Lab targets only.** This tool is intended for authorised lab environments and targets you own or have explicit written permission to scan. The default target `scanme.nmap.org` is a public host maintained by the Nmap Project specifically for testing. Do **not** run scans against hosts you do not have permission to scan.

---

## Prerequisites

| Dependency | Install |
|---|---|
| Python 3.10+ | [python.org](https://python.org) |
| nmap | [nmap.org/download](https://nmap.org/download.html) — must be on `PATH` |

---

## Setup

```bash
# 1. Install Python dependencies
pip install -r requirements.txt

# 2. Start the Flask backend
python backend/app.py
# Runs on http://localhost:5000
```

---

## Running a scan

1. With the backend running, open `index.html` in your browser (double-click or `File → Open`).
2. Click **[ RUN SCAN ]**.
3. Results appear in the terminal-style table showing **port**, **state**, **service**, and **version**.

The backend calls:

```
nmap -F -sV scanme.nmap.org
```

`-F` limits to the 100 most common ports; `-sV` probes for service/version info.

---

## API

`GET http://localhost:5000/scan`

```json
{
  "target": "scanme.nmap.org",
  "ports": [
    { "port": "22/tcp", "state": "open", "service": "ssh", "version": "OpenSSH 6.6.1p1" },
    { "port": "80/tcp", "state": "open", "service": "http", "version": "Apache httpd 2.4.7" }
  ]
}
```

---

## Responsible use

- Only scan systems you own or have written authorisation to test.
- `scanme.nmap.org` exists for this purpose; all other targets require explicit permission.
- Unauthorised scanning may violate local laws and the Computer Fraud and Abuse Act (CFAA) or equivalent legislation in your jurisdiction.
