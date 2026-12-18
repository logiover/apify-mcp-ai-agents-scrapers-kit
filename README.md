# AI Agents Data & Web Scraping Integration Kit (MCP, Python, TypeScript & n8n)

Ready-to-use client configurations and starter scripts connecting **Claude Desktop, Cursor, Windsurf, OpenAI Agents SDK, LangChain, CrewAI, and n8n** to:

- **73+ Sub-Second Edge REST APIs (276+ Endpoints):** [logiover.com/apis](https://logiover.com/apis/) · [RapidAPI](https://rapidapi.com/user/logiover) · [API.market](https://api.market/store/logiover)
- **60-Tool Open-Source MCP Server:** [github.com/logiover/logiover-mcp-server](https://github.com/logiover/logiover-mcp-server)
- **329+ Pay-Per-Event Cloud Web Scrapers & Standby Server APIs:** [logiover.com/scrapers](https://logiover.com/scrapers/) · [apify.com/logiover](https://apify.com/logiover)
- **Official Python SDK on PyPI:** `pip install logiover`
- **Machine-Readable LLM Index:** [logiover.com/llms.txt](https://logiover.com/llms.txt)

## 1. Claude Desktop & Cursor MCP Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "logiover-edge-apis": {
      "command": "npx",
      "args": ["-y", "github:logiover/logiover-mcp-server"],
      "env": {
        "RAPIDAPI_KEY": "YOUR_RAPIDAPI_KEY"
      }
    },
    "logiover-bulk-scrapers": {
      "url": "https://mcp.apify.com?tools=logiover/youtube-transcript-scraper,logiover/fiverr-scraper,logiover/linkedin-jobs-scraper,logiover/kalshi-scraper,logiover/importyeti-scraper"
    }
  }
}
```

## 2. Python Bulk Dataset Extraction (`apify-client`)

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("logiover/youtube-transcript-scraper").call(
    run_input={"startUrls": ["https://www.youtube.com/watch?v=dQw4w9WgXcQ"], "maxItems": 5}
)
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Fetched {len(items)} transcript items")
```

## License
MIT
