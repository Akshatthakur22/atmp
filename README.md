# ATMP — Modern platform for safe email transport.

ATMP (Authenticated Transport Mail Platform) is a modern developer platform  
for secure, passwordless, OAuth-based email delivery.

ATMP replaces outdated SMTP passwords with OAuth-powered safe email transport,  
designed for developers who want high deliverability without complexity.

ATMP provides:
- A secure mail transport protocol (ATMP v1.0)
- Developer SDKs (`atmp` for Python — more coming soon)
- A REST API built on FastAPI
- A future dashboard: **ATMP Console**
- Beautiful docs built with Mintlify
- Inbox-safe delivery using OAuth providers like Gmail API

ATMP is built to be modern, fast, and developer-focused — similar in spirit to  
Stripe, Supabase, and Twilio, but for email transport.

---

## ✨ Features

- 🔐 **OAuth-based email delivery** — no SMTP passwords, no app passwords  
- 🚚 **Safe delivery transport (ATMP)** — packet-based, inbox-safe  
- 📦 **Official Python SDK (`atmp`)**  
- ⚡ **FastAPI backend** for scalable delivery  
- 📘 **Mintlify developer documentation**  
- 🧪 **Examples and integration templates**  
- 📊 **ATMP Console (coming soon)** — web dashboard for logs, templates & analytics  

---

## 📁 Repository Structure

This is a multi-package monorepo following Stripe-style architecture:

```
ATMP/
 ├── protocol/          # ATMP Protocol Specification (v1.0, drafts, diagrams)
 ├── sdk-python/        # atmp Python SDK (pip package)
 ├── api/               # FastAPI backend for ATMP platform
 ├── docs/              # Mintlify + MkDocs documentation sites
 ├── web/               # ATMP Console (Next.js dashboard - future)
 ├── examples/          # Example projects (Python, Node)
 ├── .github/           # GitHub workflows (CI/CD, docs deploy)
 ├── LICENSE
 ├── CONTRIBUTING.md
 ├── SECURITY.md
 └── README.md
```

---

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Akshatthakur22/ATMP.git
cd ATMP
```

---

## 🐍 Install Python SDK (Local Development)

```bash
cd sdk-python
pip install -e .
```

Use it inside your Python project:

```python
from atmp import ATMPClient

client = ATMPClient(
    token="ACCESS_TOKEN",
    refresh_token="REFRESH_TOKEN",
    client_id="CLIENT_ID",
    client_secret="CLIENT_SECRET"
)

client.send({
    "to": "example@gmail.com",
    "subject": "Hello",
    "text": "Welcome to ATMP!"
})
```

---

## ⚡ Run the FastAPI Backend (Development)

```bash
cd api
uvicorn app.main:app --reload
```

The API will serve:

- `/send` — send single ATMP packet  
- `/send-bulk` — send multiple packets  
- `/auth/google` — OAuth login  
- `/health` — platform healthcheck  

---

## 📚 Documentation

ATMP docs are split into two systems:

### **1. Mintlify Docs (Public Developer Docs)**
Inside:
```
docs/mintlify/
```

Commands to run (after installing Mintlify CLI):

```bash
mintlify dev
```

### **2. MkDocs (Internal Protocol Docs)**
Inside:
```
docs/mkdocs/
```

Run:

```bash
mkdocs serve
```

---

## 🧩 Examples

Check `/examples` for:

- Python quickstart
- Node quickstart
- API usage
- ATMP packet demonstrations

More examples coming soon.

---

## 🛡 License

This project is open-source under the **MIT License**.  
See the `LICENSE` file for details.

---

## 👤 Credits

Developed by **Akshat Thakur**

