# 📙 Lesson 8: Notifications နှင့် Real-time Updates

## Overview

MCP protocol သည် **real-time notifications** များကို support ပြုသည်။ Servers နှင့် clients အကြား **dynamic updates** များ ပို့နိုင်သည်။

Notifications များသည် JSON-RPC 2.0 **notification messages** ဖြစ်ပြီး response မလိုပါ။

## Notification Types

### Server → Client Notifications

| Notification | ရှင်းလင်းချက် | အခါ |
|-------------|-------------|-----|
| `notifications/tools/list_changed` | Tools list ပြောင်းသွားခြင်း | Tool အသစ်ထပ်ထည့်/ဖျက်သောအခါ |
| `notifications/resources/list_changed` | Resources list ပြောင်းသွားခြင်း | Resource အသစ်ထပ်ထည့်/ဖျက်သောအခါ |
| `notifications/resources/updated` | Resource content ပြောင်းသွားခြင်း | Subscribe လုပ်ထားသော resource ပြောင်းသောအခါ |
| `notifications/prompts/list_changed` | Prompts list ပြောင်းသွားခြင်း | Prompt အသစ်ထပ်ထည့်/ဖျက်သောအခါ |
| `notifications/progress` | Long-running operation progress | Tools/call ကြာသောအခါ |
| `notifications/message` | Log messages | Server မှ logging ပို့သောအခါ |

### Client → Server Notifications

| Notification | ရှင်းလင်းချက် |
|-------------|-------------|
| `notifications/cancelled` | Request ကို cancel လုပ်ခြင်း |
| `notifications/roots/list_changed` | Roots list ပြောင်းသွားခြင်း |

## Notification Flow ဥပမာ

### Tool List Update

```
Server                              Client
  │                                   │
  │  New tool registered!             │
  │                                   │
  │  notifications/tools/             │
  │    list_changed                   │
  │──────────────────────────────────►│
  │                                   │
  │                                   │  Client က tools ကို
  │  tools/list (refresh)             │  ပြန်ရယူသည်
  │◄──────────────────────────────────│
  │                                   │
  │  Updated tools list               │
  │──────────────────────────────────►│
```

### Resource Subscription

```
Server                              Client
  │                                   │
  │  resources/subscribe              │
  │  (uri: "calendar://events")       │
  │◄──────────────────────────────────│
  │                                   │
  │  ... time passes ...              │
  │                                   │
  │  Calendar event changes!          │
  │                                   │
  │  notifications/resources/         │
  │    updated                        │
  │  (uri: "calendar://events")       │
  │──────────────────────────────────►│
  │                                   │
  │  resources/read (refresh)         │
  │◄──────────────────────────────────│
  │                                   │
  │  Updated resource data            │
  │──────────────────────────────────►│
```

## Progress Notifications

Long-running operations များအတွက် progress tracking—

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "abc123",
    "progress": 50,
    "total": 100,
    "message": "Processing 50 of 100 items..."
  }
}
```

## Notifications ၏ Design Principles

| Principle | ရှင်းလင်းချက် |
|----------|-------------|
| **Fire-and-forget** | Response မလို—send ပြီးရင် ပြီးပြီ |
| **Real-time** | Changes ဖြစ်သည်နှင့် တပြိုင်နက် ပို့သည် |
| **Dynamic** | Static lists များကို dynamic ဖြစ်စေသည် |
| **Optional** | Notifications support ပြု/မပြုကို capability negotiation တွင် ကြေညာရမည် |

## Capability Declaration

Notifications support ပြုကြောင်း initialization တွင် ကြေညာသည်—

```json
{
  "capabilities": {
    "tools": {
      "listChanged": true   // tools list change notifications support
    },
    "resources": {
      "subscribe": true,     // resource subscription support
      "listChanged": true    // resources list change notifications support
    }
  }
}
```

## Key Takeaway

> Notifications များသည် MCP ကို **static protocol** မှ **dynamic, real-time system** အဖြစ် ပြောင်းလဲပေးသည်။ Server တွင် changes ဖြစ်သည်နှင့် client ကို အကြောင်းကြားပြီး၊ client က လိုအပ်သည့် data ကို ပြန်လည်ရယူသည်။
