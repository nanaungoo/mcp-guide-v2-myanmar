# 📙 Lesson 6: MCP Client Features — Elicitation, Roots, Sampling

## Overview

MCP clients များသည် server မှ context ကို အသုံးပြုရုံသာမက servers များအား **ပိုမိုကောင်းမွန်သော interactions** များ တည်ဆောက်နိုင်ရန် features များ ပေးထားသည်။

## 1. Elicitation — User ထံမှ Information တောင်းခြင်း

Elicitation သည် servers များအား interaction အတွင်း user ထံမှ **specific information** ကို structured နည်းဖြင့် တောင်းခံနိုင်စေသည်။

### ဘာကြောင့် လိုအပ်လဲ?

- ကြိုတင် information အားလုံးကို မထည့်ထားချင်သောအခါ
- Data မပါဘဲ fail မဖြစ်စေချင်သောအခါ
- Dynamic နှင့် flexible interactions လိုအပ်သောအခါ

### Elicitation Flow

```
Server                    Client                    User
  │                         │                        │
  │  elicitation/create     │                        │
  │────────────────────────►│                        │
  │                         │   Present UI           │
  │                         │───────────────────────►│
  │                         │                        │
  │                         │   User response        │
  │                         │◄───────────────────────│
  │  Return response        │                        │
  │◄────────────────────────│                        │
  │                         │                        │
  │  Continue processing    │                        │
```

### ဥပမာ — Booking Confirmation

```json
{
  "method": "elicitation/create",
  "params": {
    "message": "Barcelona ခရီးစဉ် booking ကို အတည်ပြုပါ:",
    "schema": {
      "type": "object",
      "properties": {
        "confirmBooking": {
          "type": "boolean",
          "description": "Booking အတည်ပြုခြင်း (လေယာဉ် + ဟိုတယ် = $3,000)"
        },
        "seatPreference": {
          "type": "string",
          "enum": ["window", "aisle", "no preference"],
          "description": "လေယာဉ်ပေါ်တွင် ထိုင်ခုံနေရာ နှစ်သက်မှု"
        },
        "roomType": {
          "type": "string",
          "enum": ["sea view", "city view", "garden view"],
          "description": "ဟိုတယ်အခန်းအမျိုးအစား"
        }
      },
      "required": ["confirmBooking"]
    }
  }
}
```

### Privacy Considerations

- Elicitation သည် **passwords သို့မဟုတ် API keys** ကို ဘယ်တော့မှ မတောင်းပါ
- Clients များသည် suspicious requests များကို **သတိပေး**သည်
- Users များသည် data ပို့မတိုင်မီ **ပြန်လည်စစ်ဆေး**နိုင်သည်

---

## 2. Roots — Filesystem Boundaries သတ်မှတ်ခြင်း

Roots များသည် servers များအား **ဘယ် directories များတွင်** အလုပ်လုပ်သင့်ကြောင်း ပြောပြသည်။

### Root Structure

```json
{
  "uri": "file:///Users/agent/travel-planning",
  "name": "Travel Planning Workspace"
}
```

Roots များသည် **အမြဲတမ်း `file://` URI scheme** ကို သုံးသည်။

### ဥပမာ — Travel Planning Workspace

```
Client က roots များ သတ်မှတ်ပေးခြင်း:
├── file:///Users/agent/travel-planning      (Main workspace)
├── file:///Users/agent/travel-templates      (Templates)
└── file:///Users/agent/client-documents      (Client documents)
```

Roots များကို **dynamic ဖြစ်**စွာ update လုပ်နိုင်ပြီး `roots/list_changed` notification ဖြင့် server ကို အကြောင်းကြားသည်။

### Design Philosophy

> Roots များသည် **security boundary** မဟုတ်ပါ။ **Coordination mechanism** ဖြစ်သည်။ Actual security ကို OS-level file permissions ဖြင့် enforce လုပ်ရမည်။

---

## 3. Sampling — Server မှ LLM Completion တောင်းခြင်း

Sampling သည် servers များအား client ၏ AI application မှ **LLM completions** ကို request လုပ်နိုင်စေသည်။

### ဘာကြောင့် အသုံးဝင်လဲ?

- Server author များသည် LLM ကို access လုပ်ချင်သော်လည်း
- **Model-independent** ဖြစ်နေချင်သည်
- Server ထဲတွင် LLM SDK ထည့်မသုံးချင်

### Use Case

Travel booking server သည်—

1. Flights စာရင်းကို LLM သို့ ပို့သည်
2. LLM ကို **best flight ရွေးခိုင်း**သည်
3. Client သည် permissions နှင့် security ကို **control** လုပ်သည်

## Client Features နှိုင်းယှဉ်ချက်

| Feature | Direction | Control | Use Case |
|---------|-----------|---------|----------|
| **Elicitation** | Server → User | User | Additional info တောင်းခြင်း |
| **Roots** | Client → Server | Client | Filesystem boundaries |
| **Sampling** | Server → LLM | Client | LLM completion တောင်းခြင်း |

## Key Takeaway

> Client features များသည် MCP interactions ကို **two-way** ဖြစ်စေသည်။ Server မှ user ကို မေးနိုင်သည် (Elicitation)၊ client က server ကို boundaries ပြနိုင်သည် (Roots)၊ server မှ LLM ကို အသုံးပြုနိုင်သည် (Sampling)။
