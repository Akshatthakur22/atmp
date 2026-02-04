# ATMP v1.0 — Authenticated Transport Mail Protocol
Modern standard for safe email transport.

ATMP is a modern, OAuth-powered email transport protocol designed to safely  
deliver email using secure authentication, high deliverability transport  
layers, and a clean, developer-friendly packet format.

ATMP replaces traditional SMTP password workflows and provides:
- OAuth-based authentication
- Safe delivery through Gmail API & XOAUTH2
- Unified Email Packet Format
- Transport fallback logic
- Protocol-level error definitions
- Clear developer experience

---

# 1. Goals

ATMP aims to:
- Remove SMTP passwords forever  
- Increase inbox deliverability  
- Provide a modern protocol friendly to developers  
- Support multiple providers in the future  
- Standardize email transport in OAuth-era  

ATMP is built for apps, startups, automation scripts, and developer tools.

---

# 2. Architecture Overview

ATMP defines the following layers:

1. **Authentication Layer** — OAuth2 login for obtaining access + refresh tokens  
2. **Packet Layer** — standard Email Packet format  
3. **Transport Layer** — Gmail API primary, XOAUTH2 SMTP fallback  
4. **Delivery Layer** — MIME encoding & provider-specific submission  
5. **Error Layer** — structured error codes  
6. **Client Layer** — SDKs implementing ATMP  
7. **Control Layer** — the ATMP Console dashboard (future)

---

# 3. Architecture Diagram (Mermaid)

```mermaid
flowchart TD
    A[Client App] --> B[ATMP SDK]
    B --> C[OAuth Authentication Layer]
    C --> D[Email Packet Builder]
    D --> E{Transport Selector}
    E -->|Primary| F[Gmail API]
    E -->|Fallback| G[SMTP XOAUTH2]
    F --> H[Provider Delivery]
    G --> H[Provider Delivery]
    H --> I[Inbox]
```

---

# 4. Authentication

ATMP uses OAuth2 Authorization Code Flow.

Required scopes:

```
https://www.googleapis.com/auth/gmail.send
https://mail.google.com/
```

Authentication outputs an ATMP Auth Object:

```json
{
  "email": "user@gmail.com",
  "access_token": "ya29...",
  "refresh_token": "1//0g...",
  "token_uri": "https://oauth2.googleapis.com/token",
  "client_id": "123.apps.googleusercontent.com",
  "client_secret": "ABC",
  "scopes": ["https://mail.google.com/"]
}
```

---

# 5. Email Packet (Core of ATMP)

ATMP defines a universal email payload called the **Email Packet**.

```json
{
  "to": "example@gmail.com",
  "subject": "Welcome!",
  "text": "Hello user...",
  "html": "<p>Hello user...</p>",
  "metadata": {
    "template_id": "welcome_v1",
    "batch_id": "Q1-2025",
    "priority": "normal"
  }
}
```

### Required Fields:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| to | string | yes | Recipient |
| subject | string | yes | Email subject |
| text | string | yes | Plain body |
| html | string | no | HTML body |
| metadata | object | no | Optional transport metadata |

---

# 6. Transport Layer

ATMP transports packets through a dual-layer system.

### **6.1 Primary Transport — Gmail API**

- Base64 MIME encoded  
- OAuth Bearer token authorization  
- Most inbox-safe  
- No SMTP spam heuristics  
- Fast & reliable  

API endpoint:

```
POST https://gmail.googleapis.com/gmail/v1/users/me/messages/send
```

---

### **6.2 Fallback Transport — SMTP XOAUTH2**

Used when:
- Gmail API quota exceeded  
- Temporary API outages  

SMTP config:

```
smtp.gmail.com
port: 587
auth: XOAUTH2
```

Auth string format:

```
user=<email>
auth=Bearer <access_token>
```

---

# 7. Transport Selection Logic (ASCII Diagram)

```
+----------------------+
| Build Email Packet   |
+----------+-----------+
           |
           v
+----------------------+       Access token OK?
| Try Gmail API        |---------------------> No
+----------+-----------+                       |
           | Success?                           v
           +---------> Yes          +-----------------------+
           |                        | Refresh Access Token  |
           v                        +-----------+-----------+
+----------------------+                        |
| Try SMTP XOAUTH2     |<-----------------------+
+----------+-----------+
           | Success?
           +---------> Yes → DELIVERED
           |
           v
+----------------------+
| Return ATMP Error    |
+----------------------+
```

---

# 8. Rate Limits

ATMP respects provider limits:

### Gmail:
- 250 emails/hour  
- 500 emails/day (personal Gmail)  
- 2000/day (Google Workspace)  

ATMP SDK enforces:
- auto-batching  
- queueing  
- delay insertion  

---

# 9. Error Specification

Standard ATMP Error:

```json
{
  "error_code": "AUTH_EXPIRED",
  "message": "Access token expired",
  "retryable": true,
  "transport": "GMAIL_API"
}
```

### Error Codes:
| Code | Meaning |
|------|---------|
| AUTH_EXPIRED | Access token expired |
| AUTH_INVALID | Bad credentials |
| RATE_LIMIT | Daily/hourly limit exceeded |
| TRANSPORT_FAIL | Gmail API or SMTP failure |
| INVALID_PACKET | Packet fields missing |
| API_QUOTA | Gmail API quota reached |
| SPAM_RISK | Transport blocked by provider |

---

# 10. Versioning

ATMP uses semantic versioning:

```
v1.0 — Initial stable protocol  
v1.1 — Attachments  
v1.2 — Delivery receipts  
v2.0 — Multi-provider (outlook, yahoo)
```

---

# 11. Security Considerations

- No SMTP passwords allowed  
- OAuth only  
- Refresh token auto-rotation  
- Safe MIME encoding  
- Protection against header injection  
- Strict input validation  

---

# 12. Roadmap

- ATMP 1.1 → HTML templates + attachments  
- ATMP 1.2 → Delivery event webhooks  
- ATMP Console → logs, analytics, API keys  
- Multi-provider support  
- Message signing  
- ATMP encryption standard  

---

# END OF ATMP v1.0
