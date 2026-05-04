# 📘 Lesson 3: MCP Primitives — Tools, Resources, Prompts

## Overview

**Primitives** များသည် MCP ၏ အရေးကြီးဆုံး concept ဖြစ်သည်။ ၎င်းတို့သည် client နှင့် server အကြား ဘယ်လို context မျှဝေနိုင်မလဲ ကို သတ်မှတ်ပေးသည်။

## Server Primitives (Server ဘက်မှ ပေးသော)

### 1. Tools — AI မှ လုပ်ဆောင်နိုင်သော functions များ

Tools များသည် AI models များ **actions လုပ်ဆောင်နိုင်**အောင် ကူညီပေးသည်။

- Model-controlled: AI model ကိုယ်တိုင် tools ကို discover နှင့် invoke လုပ်သည်
- User approval လိုအပ်နိုင်သည် (trust & safety)

**Protocol operations:**

| Method | ရည်ရွယ်ချက် | Return |
|--------|------------|--------|
| `tools/list` | ရရှိနိုင်သော tools များကို list လုပ်ခြင်း | Tool definitions array |
| `tools/call` | Tool တစ်ခုကို execute လုပ်ခြင်း | Execution result |

**ဥပမာ — Tool definition:**

```json
{
  "name": "searchFlights",
  "description": "လေယာဉ်လက်မှတ်ရှာဖွေခြင်း",
  "inputSchema": {
    "type": "object",
    "properties": {
      "origin": { "type": "string", "description": "ထွက်ခွာမည့်မြို့" },
      "destination": { "type": "string", "description": "ရောက်ရှိမည့်မြို့" },
      "date": { "type": "string", "format": "date", "description": "ခရီးသွားမည့်ရက်" }
    },
    "required": ["origin", "destination", "date"]
  }
}
```

**လက်တွေ့ ဥပမာများ:**
- `searchFlights(origin: "NYC", destination: "Barcelona", date: "2024-06-15")` — လေယာဉ်ရှာဖွေခြင်း
- `createCalendarEvent(title: "Trip", startDate: "...", endDate: "...")` — Calendar event ဖန်တီးခြင်း
- `sendEmail(to: "...", subject: "...", body: "...")` — Email ပို့ခြင်း

---

### 2. Resources — Read-only context data များ

Resources များသည် AI application သို့ **context information** ပေးသည်။ Application-controlled: application က data ကို ဘယ်လိုသုံးမလဲ ဆုံးဖြတ်သည်။

Resource တစ်ခုစီတွင် **unique URI** နှင့် **MIME type** ရှိသည်။

**Discovery patterns:**

| Pattern | ရှင်းလင်းချက် | ဥပမာ |
|---------|-------------|------|
| **Direct Resources** | Fixed URI | `calendar://events/2024` |
| **Resource Templates** | Dynamic URI with parameters | `travel://activities/{city}/{category}` |

**Protocol operations:**

| Method | ရည်ရွယ်ချက် |
|--------|------------|
| `resources/list` | Direct resources များကို list လုပ်ခြင်း |
| `resources/templates/list` | Resource templates များကို discover လုပ်ခြင်း |
| `resources/read` | Resource contents ကို retrieve လုပ်ခြင်း |
| `resources/subscribe` | Resource changes ကို monitor လုပ်ခြင်း |

**ဥပမာ:**
- `calendar://events/2024` — User ၏ availability စစ်ဆေးခြင်း
- `file:///Documents/passport.pdf` — Travel documents ရယူခြင်း
- `trips://history/barcelona-2023` — ယခင်ခရီးစဉ်မှတ်တမ်း

---

### 3. Prompts — Reusable instruction templates

Prompts များသည် **parameterized templates** ဖြစ်ပြီး user-controlled ဖြစ်သည်။ User က explicitly invoke လုပ်မှသာ အလုပ်လုပ်သည်။

**Protocol operations:**

| Method | ရည်ရွယ်ချက် |
|--------|------------|
| `prompts/list` | ရရှိနိုင်သော prompts များကို list လုပ်ခြင်း |
| `prompts/get` | Prompt details ကို retrieve လုပ်ခြင်း |

**ဥပမာ — "Plan a vacation" prompt:**

```json
{
  "name": "plan-vacation",
  "title": "အပန်းဖြေခရီးစဥ် စီစဉ်ခြင်း",
  "arguments": [
    { "name": "destination", "type": "string", "required": true },
    { "name": "duration", "type": "number", "description": "ရက်အရေအတွက်" },
    { "name": "budget", "type": "number", "required": false },
    { "name": "interests", "type": "array", "items": { "type": "string" } }
  ]
}
```

---

## Client Primitives (Client ဘက်မှ ပေးသော)

| Feature | ရှင်းလင်းချက် |
|---------|-------------|
| **Sampling** | Server မှ LLM completion ကို request လုပ်နိုင်သည် |
| **Elicitation** | Server မှ user ထံမှ additional information တောင်းနိုင်သည် |
| **Logging** | Server မှ client သို့ log messages ပို့နိုင်သည် |

## Primitives များ အတူတကွ အလုပ်လုပ်ပုံ

Database MCP server တစ်ခုကို ဥပမာအဖြစ် ကြည့်ကြစို့—

```
Server က ပေးသည်:
├── Tool: database query execute လုပ်ခြင်း
├── Resource: database schema ပေးခြင်း
└── Prompt: few-shot examples ဖြင့် interaction template
```

## Key Takeaway

> **Tools** = AI က actions လုပ်သည် (model-controlled)
> **Resources** = AI က data ဖတ်သည် (application-controlled)
> **Prompts** = User က templates ရွေးသည် (user-controlled)
>
> Primitives သုံးမျိုးပေါင်းပြီး MCP server တစ်ခုသည် AI application အတွက် complete context ပေးနိုင်သည်။
