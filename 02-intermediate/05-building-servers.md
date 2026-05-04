# 📙 Lesson 5: MCP Server တည်ဆောက်ခြင်း

## Overview

MCP server တစ်ခုတည်ဆောက်ရန် Python SDK ကို အသုံးပြု၍ practical walkthrough တစ်ခု လုပ်ကြည့်ကြပါစို့။

## MCP Server က ပေးနိုင်သော Capabilities

| Capability | ရှင်းလင်းချက် | Control |
|-----------|-------------|---------|
| **Resources** | File-like data များကို clients မှ ဖတ်နိုင်ခြင်း | Application |
| **Tools** | LLM မှ call လုပ်နိုင်သော functions များ | Model |
| **Prompts** | Tasks များအတွက် pre-written templates များ | User |

## Server တည်ဆောက်ခြင်း — Python Walkthrough

### 1. Environment Setup

```bash
# uv install လုပ်ခြင်း
curl -LsSf https://astral.sh/uv/install.sh | sh

# Project ဖန်တီးခြင်း
uv init weather
cd weather

# Virtual environment ဖန်တီးခြင်း
uv venv
source .venv/bin/activate

# Dependencies install လုပ်ခြင်း
uv add "mcp[cli]" httpx
```

### 2. Server File ရေးခြင်း (`weather.py`)

#### Imports နှင့် Server Instance Setup

```python
from typing import Any
import httpx
from mcp.server.fastmcp import FastMCP

# FastMCP server initialize လုပ်ခြင်း
mcp = FastMCP("weather")

NWS_API_BASE = "https://api.weather.gov"
USER_AGENT = "weather-app/1.0"
```

> `FastMCP` class သည် Python type hints နှင့် docstrings မှ tool definitions များကို **automatically generate** လုပ်ပေးသည်။

#### Helper Functions

```python
async def make_nws_request(url: str) -> dict[str, Any] | None:
    """NWS API သို့ request ပို့ခြင်း"""
    headers = {"User-Agent": USER_AGENT, "Accept": "application/geo+json"}
    async with httpx.AsyncClient() as client:
        try:
            response = await client.get(url, headers=headers, timeout=30.0)
            response.raise_for_status()
            return response.json()
        except Exception:
            return None
```

#### Tool Implementation

`@mcp.tool()` decorator ကို သုံးပြီး tools များ ဖန်တီးသည်—

```python
@mcp.tool()
async def get_alerts(state: str) -> str:
    """US state အတွက် weather alerts ရယူခြင်း

    Args:
        state: Two-letter US state code (ဥပမာ CA, NY)
    """
    url = f"{NWS_API_BASE}/alerts/active/area/{state}"
    data = await make_nws_request(url)

    if not data or "features" not in data:
        return "Alerts ရယူ၍ မရပါ။"

    if not data["features"]:
        return "ဤ state အတွက် active alerts မရှိပါ။"

    alerts = [format_alert(feature) for feature in data["features"]]
    return "\n---\n".join(alerts)
```

```python
@mcp.tool()
async def get_forecast(latitude: float, longitude: float) -> str:
    """တည်နေရာတစ်ခုအတွက် weather forecast ရယူခြင်း

    Args:
        latitude: တည်နေရာ၏ latitude
        longitude: တည်နေရာ၏ longitude
    """
    points_url = f"{NWS_API_BASE}/points/{latitude},{longitude}"
    points_data = await make_nws_request(points_url)

    if not points_data:
        return "Forecast data ရယူ၍ မရပါ။"

    forecast_url = points_data["properties"]["forecast"]
    forecast_data = await make_nws_request(forecast_url)

    if not forecast_data:
        return "Detailed forecast ရယူ၍ မရပါ။"

    periods = forecast_data["properties"]["periods"]
    forecasts = []
    for period in periods[:5]:
        forecast = f"""
{period["name"]}:
Temperature: {period["temperature"]}°{period["temperatureUnit"]}
Wind: {period["windSpeed"]} {period["windDirection"]}
Forecast: {period["detailedForecast"]}
"""
        forecasts.append(forecast)

    return "\n---\n".join(forecasts)
```

#### Server ကို Run ခြင်း

```python
def main():
    mcp.run(transport="stdio")

if __name__ == "__main__":
    main()
```

```bash
# Server စတင်ခြင်း
uv run weather.py
```

### 3. Claude Desktop တွင် စမ်းသပ်ခြင်း

`claude_desktop_config.json` တွင် server ကို configure လုပ်သည်—

```json
{
  "mcpServers": {
    "weather": {
      "command": "uv",
      "args": [
        "--directory",
        "/ABSOLUTE/PATH/TO/weather",
        "run",
        "weather.py"
      ]
    }
  }
}
```

## MCP Inspector ဖြင့် စမ်းသပ်ခြင်း

```bash
# Inspector install လုပ်ခြင်း
npx @modelcontextprotocol/inspector

# Server နှင့် ချိတ်ဆက်ပြီး tools များကို test လုပ်ခြင်း
```

## TypeScript SDK

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new McpServer({ name: "weather", version: "1.0.0" });

server.tool("get_forecast", { latitude: z.number(), longitude: z.number() },
  async ({ latitude, longitude }) => ({
    content: [{ type: "text", text: "Forecast data..." }]
  })
);

const transport = new StdioServerTransport();
await server.connect(transport);
```

## Key Takeaway

> MCP server တစ်ခုတည်ဆောက်ခြင်းသည် `@mcp.tool()` decorator (Python) သို့မဟုတ် `server.tool()` method (TypeScript) ဖြင့် tools များ register လုပ်ပြီး `mcp.run()` ဖြင့် server ကို start လုပ်ရုံဖြစ်သည်။ FastMCP သည် type hints မှ automatically schema များ ဖန်တီးပေးသည်။
