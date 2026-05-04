# 📕 Lesson 10: Security, Authentication နှင့် Best Practices

## Overview

MCP deployment တွင် **security** သည် အရေးကြီးဆုံးအချက်ဖြစ်သည်။ Transport layer, data handling, နှင့် user permissions အားလုံးကို ဂရုတစိုက် စီမံရမည်။

## Streamable HTTP Security

### မဖြစ်မနေ လုပ်ရမည့် အချက်များ

| အချက် | ရှင်းလင်းချက် |
|-------|-------------|
| **Origin Header Validation** | DNS rebinding attacks ကာကွယ်ရန် incoming connections အားလုံး၏ `Origin` header ကို validate လုပ်ရမည် |
| **Localhost Binding** | Local server များသည် `127.0.0.1` ကိုသာ bind လုပ်ရမည် (`0.0.0.0` မသုံးရ) |
| **Authentication** | Connections အားလုံးအတွက် proper authentication implement လုပ်ရမည် |

### DNS Rebinding Attack

```
Without protection:
Attacker website → DNS rebinding → Local MCP Server (access!)

With protection:
Attacker website → DNS rebinding → Origin check FAIL → Blocked
```

## Authentication Methods

### Streamable HTTP အတွက် Authentication

| Method | ရှင်းလင်းချက် | Use Case |
|--------|-------------|----------|
| **Bearer Tokens** | `Authorization: Bearer <token>` | API access |
| **API Keys** | Custom header ဖြင့် | Service-to-service |
| **OAuth** | Token-based authentication | User-delegated access |
| **Custom Headers** | Application-specific | Internal services |

> MCP သည် authentication tokens ရယူရန် **OAuth** ကို recommend ပြုသည်။

### stdio Transport

stdio transport သည် local process ဖြစ်သောကြောင့် **network authentication မလို**ပါ။ OS-level permissions ဖြင့် ကာကွယ်သည်။

## Tool Execution Security

### User Consent Model

Tools များသည် model-controlled ဖြစ်သော်လည်း **human oversight** လိုအပ်သည်—

```
Tool Discovery (tools/list)
    │
    ▼
AI decides to call tool
    │
    ▼
┌───────────────────────┐
│   User Consent Check  │
│                       │
│  ┌─ Auto-approve ──┐  │  Safe operations
│  │  (read-only)    │  │
│  └─────────────────┘  │
│                       │
│  ┌─ Ask approval ──┐  │  Sensitive operations
│  │  (write/delete) │  │
│  └─────────────────┘  │
│                       │
│  ┌─ Deny ──────────┐  │  Blocked operations
│  │  (dangerous)    │  │
│  └─────────────────┘  │
└───────────────────────┘
```

### Implementation Patterns

| Pattern | ရှင်းလင်းချက် |
|---------|-------------|
| **UI Display** | Available tools များကို UI တွင် ပြသခြင်း |
| **Approval Dialogs** | Tool execution တစ်ခုစီအတွက် confirm dialog |
| **Permission Settings** | Safe operations များကို pre-approve လုပ်ခြင်း |
| **Activity Logs** | Tool executions အားလုံးကို log ထားခြင်း |

## Resource Security

### Access Control

```
Resource Access:
├── URI validation        → Valid URI format ဖြစ်/မဖြစ်
├── MIME type check       → ခွင့်ပြုထားသော types ဖြစ်/မဖြစ်
├── Content scanning      → Sensitive data ပါ/မပါ
└── Rate limiting         → အလွန်အကျွံ access ကာကွယ်ခြင်း
```

### Data Handling

| Consideration | Best Practice |
|--------------|---------------|
| **PII Detection** | Personally Identifiable Information ကို detect နှင့် mask လုပ်ခြင်း |
| **Data Minimization** | လိုအပ်သည့် data ကိုသာ ပို့ခြင်း |
| **Encryption** | Data at rest နှင့် in transit ကို encrypt လုပ်ခြင်း |
| **Logging** | Sensitive data ကို logs တွင် မထည့်ခြင်း |

## Elicitation Security

Elicitation သည် user ထံမှ data တောင်းသောကြောင့်—

| Rule | ရှင်းလင်းချက် |
|------|-------------|
| **Never request passwords** | Elicitation ဖြင့် passwords, API keys ဘယ်တော့မှ မတောင်းရ |
| **Schema validation** | User responses ကို schema ဖြင့် validate လုပ်ရမည် |
| **Suspicious request warnings** | Clients များသည် suspicious requests များကို သတိပေးရမည် |
| **Data review** | Users များသည် data ပို့မတိုင်မီ review လုပ်နိုင်ရမည် |

## Security Checklist

```
Deployment မတိုင်မီ စစ်ဆေးရန်:

□ Origin header validation implement လုပ်ပြီးပြီလား?
□ Localhost binding သုံးထားလား? (local servers)
□ Authentication configure လုပ်ပြီးပြီလား? (remote servers)
□ Tool approval workflow ရှိလား?
□ Sensitive data logging မလုပ်ဘူးလား?
□ Rate limiting ထားလား?
□ Error messages တွင် internal details မပါဘူးလား?
□ Session IDs cryptographically secure ဖြစ်လား?
```

## Key Takeaway

> MCP security သည် **defense in depth** approach ကို အသုံးပြုသည်။ Transport-level (Origin validation, authentication) မှ application-level (tool consent, data handling) အထိ layers များစွာဖြင့် ကာကွယ်သည်။
