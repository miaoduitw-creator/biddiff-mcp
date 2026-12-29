# BidDiff MCP

**SAM.gov IT/Cyber (`NAICS 541511`, `541512`, `541519`) public metadata monitor & attachment `HEAD`-status check MCP.**

Read-only **Streamable HTTP MCP** server for Claude Desktop, Cursor, Windsurf, Cline, and n8n — zero local installation required.

- **Live MCP Endpoint**: `https://biddiff.miaodui.workers.dev/mcp`
- **Portal & Free Trial Key**: https://biddiff.miaodui.workers.dev/
- **Health & Sync Telemetry**: `https://biddiff.miaodui.workers.dev/health`

---

## Scope & Honest Capabilities

BidDiff MCP indexes publicly accessible U.S. GSA SAM.gov solicitation metadata (`541511`, `541512`, `541519`) and checks attachment HTTP `HEAD` accessibility status.

- **What it does**: Metadata search, indexed field retrieval, field-level metadata change history across snapshots, and CUI/restricted attachment status flagging.
- **What it does NOT do**: It **does not download or parse PDF/DOCX attachment bodies**. Always verify binding terms directly on official SAM.gov pages.
- **Synthetic demo notice**: `DEMO-SF30-CMMC-2026` is explicitly marked `[SYNTHETIC DEMO]` (`is_synthetic_demo: true`) for schema testing only.

---

## Quick Start (3-Line MCP Config)

Pass tokens strictly via the `Authorization: Bearer` HTTP header (URL query-string `?api_key=` parameters are not accepted).

```json
{
  "mcpServers": {
    "biddiff": {
      "url": "https://biddiff.miaodui.workers.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### Generate a Free Trial Key

```bash
curl -X POST https://biddiff.miaodui.workers.dev/api/trial-key \
  -H "Content-Type: application/json" \
  -d '{}'
```

You can also inspect `notice_id: "DEMO-SF30-CMMC-2026"` (`[SYNTHETIC DEMO]`) or call `search_it_bids` anonymously without a key.

---

## MCP Tools (Read-Only)

| Tool | Purpose |
|---|---|
| `search_it_bids` | Search indexed public SAM.gov IT/Cyber solicitation metadata by keyword, NAICS (`541511`/`541512`/`541519`), or set-aside. |
| `get_pws_structured` | Return indexed metadata fields and attachment `HEAD`-status flags for a `notice_id` (no PDF/DOCX body parsing). |
| `get_amendment_diff` | Return recorded field-level metadata changes across snapshots for a `notice_id` (no PDF/DOCX body parsing). |
| `list_recent_changes` | List solicitations with metadata updates detected in the last 1–7 days. |

---

## n8n Automation Template

Import [`templates/n8n-sam-it-cmmc-watcher.json`](./templates/n8n-sam-it-cmmc-watcher.json) into n8n for a weekday public metadata alert workflow (includes Schedule + Manual triggers, severity filtering, metadata change lookup, Slack/Email alert formatting, and an Error Trigger handler).

---

## Compliance, Privacy & Security

- **Official Public Data Only**: Solicitation metadata is sourced exclusively via official U.S. GSA SAM.gov public APIs and exports.
- **Zero CUI/ITAR Bypass**: Attachments marked restricted or returning HTTP 403/404 are flagged `cui_restricted: true` with direct official SAM.gov links and are never bypassed.
- **Header-Only Auth & Privacy-First**: Accepts tokens strictly via `Authorization: Bearer` header. Stores only hashed API keys and usage counters; never receives or stores customer proposal drafts.
- **Disclaimer**: Informational only — always verify binding terms on official SAM.gov documents before submitting federal bids.

Support: `miaodui.tw@gmail.com`
