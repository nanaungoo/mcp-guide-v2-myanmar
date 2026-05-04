# 📘 Lesson 2: MCP Architecture အခြေခံ

## Overview

MCP သည် **client-server architecture** ကို အသုံးပြုသည်။ MCP host ဟုခေါ်သော AI application သည် MCP servers တစ်ခု သို့မဟုတ် များစွာသို့ connection ထူထောင်သည်။

## Participants (ပါဝင်သူများ)

MCP architecture တွင် ပါဝင်သူ ၃ ဦးရှိသည်—

### 1. MCP Host (AI Application)
- AI application ဖြစ်ပြီး MCP clients များကို **coordinate နှင့် manage** လုပ်သည်
- ဥပမာ: Claude Desktop, VS Code, Cursor

### 2. MCP Client
- MCP server တစ်ခုနှင့် **dedicated connection** ထိန်းသိမ်းထားသော component
- Server မှ context data ကို ရယူပြီး host သို့ ပေးပို့သည်
- **Server တစ်ခုစီအတွက် client တစ်ခုစီ** ရှိသည်

### 3. MCP Server
- MCP clients များသို့ **context ပေးသော program**
- Local သို့မဟုတ် remote တွင် run နိုင်သည်

## Architecture Diagram

```
┌─────────────────────────────────────────┐
│           MCP Host (AI Application)     │
│                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐│
│  │ Client 1 │ │ Client 2 │ │ Client 3 ││
│  └────┬─────┘ └────┬─────┘ └────┬─────┘│
└───────┼─────────────┼─────────────┼──────┘
        │             │             │
   ┌────▼─────┐  ┌────▼─────┐  ┌────▼─────┐
   │ Server A │  │ Server B │  │ Server C │
   │ (Local)  │  │ (Local)  │  │ (Remote) │
   │Filesystem│  │ Database │  │  Sentry  │
   └──────────┘  └──────────┘  └──────────┘
```

**ဥပမာ**: VS Code သည် MCP host အဖြစ် လုပ်ဆောင်သည်။
- Sentry MCP server သို့ ချိတ်ဆက်သောအခါ → Client 1 ကို instantiate လုပ်သည်
- Filesystem server သို့ ချိတ်ဆက်သောအခါ → Client 2 ကို instantiate လုပ်သည်

## MCP Layers (အလွှာများ)

MCP တွင် layers ၂ ခု ရှိသည်—

### Data Layer (Protocol Layer)
JSON-RPC 2.0 အပေါ် အခြေခံထားသော message exchange protocol—

| Component | ရှင်းလင်းချက် |
|-----------|-------------|
| **Lifecycle Management** | Connection initialization, capability negotiation, connection termination |
| **Server Features** | Tools, Resources, Prompts များကို expose လုပ်ခြင်း |
| **Client Features** | Sampling, Elicitation, Logging |
| **Utility Features** | Notifications, Progress tracking |

### Transport Layer
Communication channels နှင့် authentication ကို စီမံသည်—

| Transport | ရှင်းလင်းချက် | အသုံးပြုပုံ |
|-----------|-------------|------------|
| **stdio** | Standard input/output streams ဖြင့် communication | Local processes များအကြား |
| **Streamable HTTP** | HTTP POST + optional SSE streaming | Remote servers များအတွက် |

## Local vs Remote Servers

| အမျိုးအစား | Transport | ဥပမာ |
|-----------|----------|------|
| **Local MCP Server** | stdio | Filesystem server (same machine ပေါ်တွင် run) |
| **Remote MCP Server** | Streamable HTTP | Sentry server (Sentry platform ပေါ်တွင် run) |

## Key Takeaway

> MCP host သည် clients များစွာကို manage လုပ်ပြီး၊ client တစ်ခုစီသည် server တစ်ခုစီနှင့် dedicated connection ရှိသည်။ Data layer သည် "ဘာကိုပို့မလဲ" ကို သတ်မှတ်ပြီး၊ transport layer သည် "ဘယ်လိုပို့မလဲ" ကို စီမံသည်။
