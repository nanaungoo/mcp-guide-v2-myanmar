# 📘 Lesson 4: Transport Layer အခြေခံ

## Overview

MCP သည် **JSON-RPC 2.0** ကို message encoding အတွက် အသုံးပြုသည်။ Messages အားလုံးသည် **UTF-8 encoded** ဖြစ်ရမည်။

Transport ၂ မျိုး ရှိသည်—

## 1. stdio Transport

**stdio** သည် local processes များအကြား communication အတွက် အသုံးပြုသည်။

### အလုပ်လုပ်ပုံ

```
Client (MCP Host)
    │
    │  Launch subprocess
    ▼
┌─────────────────────┐
│   Server Process     │
│                      │
│  stdin  ◄── messages │
│  stdout ──► messages │
│  stderr ──► logs     │
└─────────────────────┘
```

### အရေးကြီးသော စည်းကမ်းချက်များ

| စည်းကမ်း | ရှင်းလင်းချက် |
|----------|-------------|
| Client သည် server ကို **subprocess** အဖြစ် launch လုပ်သည် | Server သည် child process ဖြစ်သည် |
| Server သည် stdin မှ **ဖတ်**သည် | JSON-RPC messages များ လက်ခံသည် |
| Server သည် stdout သို့ **ရေး**သည် | JSON-RPC responses များ ပို့သည် |
| Messages များကို **newlines** ဖြင့် ခွဲထားသည် | Embedded newlines မပါရ |
| stderr သို့ **logging** ရေးနိုင်သည် | stdout ကို logging အတွက် မသုံးရ |
| stdout တွင် valid MCP message မှအပ **ဘာမှ မရေးရ** | Protocol corruption ကာကွယ်ခြင်း |

### Python တွင် သတိပြုရန်

```python
# ❌ မှား — stdout ကို corrupt လုပ်သည်
print("Processing request")

# ✅ မှန် — stderr သို့ ရေးခြင်း
print("Processing request", file=sys.stderr)

# ✅ မှန် — logging library သုံးခြင်း
logging.info("Processing request")
```

---

## 2. Streamable HTTP Transport

**Streamable HTTP** သည် remote servers များအတွက် အသုံးပြုသည်။ Server သည် independent process ဖြစ်ပြီး clients များစွာကို တစ်ပြိုင်နက် serve လုပ်နိုင်သည်။

### အလုပ်လုပ်ပုံ

```
Client A ──POST──► ┌──────────────────┐
Client B ──POST──► │  MCP Endpoint    │
Client C ──GET───► │  /mcp            │
                   │                  │
                   │  ┌── SSE Stream  │
                   │  │   (optional)  │
                   │  └──────────     │
                   └──────────────────┘
```

### Messages ပို့ခြင်း (Client → Server)

1. Client သည် MCP endpoint သို့ **HTTP POST** ဖြင့် JSON-RPC messages ပို့သည်
2. `Accept` header တွင် `application/json` နှင့် `text/event-stream` ပါဝင်ရမည်
3. POST body သည် single JSON-RPC request/notification/response ဖြစ်ရမည်

### Server Response ပုံစံများ

| Input Type | Server Response |
|-----------|----------------|
| Notification/Response | HTTP 202 Accepted (no body) |
| Request → simple | `Content-Type: application/json` |
| Request → streaming | `Content-Type: text/event-stream` (SSE) |

### Server → Client Messages (SSE)

- Server သည် client ၏ **request မတိုင်မီ** ပင် messages ပို့နိုင်သည်
- Client သည် HTTP GET ဖြင့် SSE stream ဖွင့်နိုင်သည်
- Multiple SSE streams ကို simultaneously ထားနိုင်သည်

### Session Management

| Feature | ရှင်းလင်းချက် |
|---------|-------------|
| `Mcp-Session-Id` header | Server မှ session ID သတ်မှတ်ပေးခြင်း |
| Stateful sessions | Initialization မှ session စတင်သည် |
| All requests | Client သည် subsequent requests အားလုံးတွင် session ID ထည့်ရမည် |

### Resumability (ပြန်လည်ဆက်သွယ်ခြင်း)

Connection ပျက်သွားပါက—

1. Server သည် SSE events များကို `id` field ဖြင့် သတ်မှတ်ပေးသည်
2. Client သည် `Last-Event-ID` header ဖြင့် ပြန်ဆက်သွယ်နိုင်သည်
3. Server သည် ပျက်သွားသော messages များကို replay လုပ်ပေးသည်

---

## stdio vs Streamable HTTP နှိုင်းယှဉ်ချက်

| Feature | stdio | Streamable HTTP |
|---------|-------|----------------|
| Location | Local | Local / Remote |
| Clients | တစ်ခုတည်း | များစွာ |
| Network | မလို | လို |
| Authentication | မလို | OAuth, Bearer tokens စသည် |
| Streaming | မရ | SSE ဖြင့် ရ |
| Use case | Local tools | Remote services |

## Key Takeaway

> stdio သည် local, single-client scenarios အတွက် ရိုးရှင်းပြီး၊ Streamable HTTP သည် remote, multi-client scenarios အတွက် ပိုမိုစွမ်းဆောင်နိုင်သည်။ Clients များသည် stdio ကို ဖြစ်နိုင်သမျှ support ပြုသင့်သည်။
