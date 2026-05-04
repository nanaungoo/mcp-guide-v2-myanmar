# 📙 Lesson 7: Lifecycle Management နှင့် Capability Negotiation

## Overview

MCP သည် **stateful protocol** ဖြစ်ပြီး lifecycle management လိုအပ်သည်။ Connection တစ်ခု၏ lifecycle သည်—

```
Initialize → Capability Negotiation → Active Session → Termination
```

## Initialization Flow

Client သည် server သို့ `initialize` request ပို့ပြီး capability negotiation လုပ်သည်။

### Initialize Request (Client → Server)

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "elicitation": {}
    },
    "clientInfo": {
      "name": "example-client",
      "version": "1.0.0"
    }
  }
}
```

### Initialize Response (Server → Client)

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "tools": {
        "listChanged": true
      },
      "resources": {}
    },
    "serverInfo": {
      "name": "example-server",
      "version": "1.0.0"
    }
  }
}
```

## Initialization ရဲ့ ရည်ရွယ်ချက် ၃ ခု

### 1. Protocol Version Negotiation

`protocolVersion` field သည် client နှင့် server **compatible versions** ဖြစ်ကြောင်း သေချာစေသည်။

- Compatible version မတွေ့ပါက → connection **terminate** လုပ်ရမည်
- Version mismatch ကြောင့် communication errors များ ကာကွယ်ပေးသည်

### 2. Capability Discovery

`capabilities` object သည် ဘယ် features များကို support ပြုကြောင်း **declare** လုပ်သည်။

**Client Capabilities:**

| Capability | ရှင်းလင်းချက် |
|-----------|-------------|
| `elicitation: {}` | User interaction requests များကို handle လုပ်နိုင်ခြင်း |

**Server Capabilities:**

| Capability | ရှင်းလင်းချက် |
|-----------|-------------|
| `tools: { listChanged: true }` | Tools support + tool list changes notifications |
| `resources: {}` | Resources support (`resources/list`, `resources/read`) |
| `prompts: {}` | Prompts support |
| `logging: {}` | Logging support |

### 3. Identity Exchange

`clientInfo` နှင့် `serverInfo` objects များသည် identification နှင့် versioning information ပေးသည်—debugging နှင့် compatibility အတွက် အသုံးဝင်သည်။

## Complete Initialization Sequence

```
Client                              Server
  │                                   │
  │  1. initialize request            │
  │  (protocolVersion, capabilities,  │
  │   clientInfo)                     │
  │──────────────────────────────────►│
  │                                   │
  │  2. initialize response           │
  │  (protocolVersion, capabilities,  │
  │   serverInfo)                     │
  │◄──────────────────────────────────│
  │                                   │
  │  3. initialized notification      │
  │  (client မှ ပို့သည်)              │
  │──────────────────────────────────►│
  │                                   │
  │  ═══ Active Session ═══          │
  │                                   │
  │  tools/list, resources/read,      │
  │  tools/call ...                   │
  │◄─────────────────────────────────►│
  │                                   │
  │  4. close notification            │
  │──────────────────────────────────►│
  │                                   │
```

## Capability Negotiation ၏ အရေးပုံံ

Capability negotiation သည်—

1. **Unsupported operations** များကို ရှောင်ရှားနိုင်သည်
2. **Efficient communication** ဖြစ်စေသည်
3. **Version compatibility** ကို သေချာစေသည်
4. **Feature discovery** ကို enable လုပ်သည်

## JSON-RPC 2.0 Message Types

| Type | ရှင်းလင်းချက် | ဥပမာ |
|------|-------------|------|
| **Request** | Response လိုအပ်သော message | `initialize`, `tools/list`, `tools/call` |
| **Response** | Request ကို ပြန်သော message | `InitializeResult` |
| **Notification** | Response မလိုသော message | `initialized`, `notifications/tools/list_changed` |

## Key Takeaway

> MCP session တစ်ခုသည် **capability negotiation** ဖြင့် စတင်သည်။ Client နှင့် server သည် မိမိတို့ support ပြုသော features များကို အပြန်အလှန်ကြေညာပြီး compatible version ကို သတ်မှတ်သည်။ ဤသည် protocol errors များကို ကာကွယ်ပြီး robust communication ကို ဖန်တီးပေးသည်။
