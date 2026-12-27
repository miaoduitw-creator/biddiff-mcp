# BidDiff MCP

**Structured PWS/SOW Intelligence & Daily SF-30 / CMMC 2.0 Amendment Diffs for U.S. Federal IT & Cybersecurity Solicitations (SAM.gov NAICS `541511`, `541512`, `541519`).**

Native **Streamable HTTP MCP** server for Claude Desktop, Cursor, Windsurf, Cline, and n8n — zero local installation required.

- **Live MCP Endpoint**: `https://biddiff.miaodui.workers.dev/mcp`
- **Portal & Free Trial Key**: https://biddiff.miaodui.workers.dev/
- **Health & Sync Telemetry**: `https://biddiff.miaodui.workers.dev/health`

---

## Why BidDiff MCP?

SAM.gov's official search API does not index PWS/SOW compliance fields or track daily SF-30 amendment diffs across snapshots — while legacy GovCon platforms charge $500–$10,000/yr with no native MCP support.

**BidDiff MCP** runs daily snapshots across Federal IT & Cybersecurity solicitations (`541511`, `541512`, `541519`) and exposes **4 deterministic, read-only MCP tools** so your AI capture agent catches silent **CMMC 2.0 escalations, SPRS score hikes, and deadline pull-ins** before they disqualify your bid.

### Example `get_amendment_diff` Output (`DEMO-SF30-CMMC-2026`)

```diff
Notice: DEMO-SF30-CMMC-2026 (NAICS 541512 • Severity: CRITICAL)
- cmmc_level: CMMC Level 1 (Self-Assessment)
+ cmmc_level: CMMC Level 2 (C3PAO) [DFARS 252.204-7021]
- sprs_min_score: 88
+ sprs_min_score: 110
- response_deadline: 2027-01-18T17:00:00Z
+ response_deadline: 2027-01-25T17:00:00Z
```

---

## Quick Start (3-Line MCP Config)

### Claude Desktop / Cursor / Windsurf

```json
{
  "mcpServers": {
    "biddiff": {
      "url": "https://biddiff.miaodui.workers.dev/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_FREE_TRIAL_OR_POLAR_KEY"
      }
    }
  }
}
```

### Generate an Instant Free Trial Key (No Credit Card)

```bash
curl -X POST https://biddiff.miaodui.workers.dev/api/trial-key \
  -H "Content-Type: application/json" \
  -d '{}'
```

You can also inspect `notice_id: "DEMO-SF30-CMMC-2026"` or call `search_it_bids` anonymously without a key.

---

## MCP Tools (Read-Only)

| Tool | Purpose | Access |
|---|---|---|
| `search_it_bids` | Search active federal IT/Cyber solicitations by keyword, NAICS (`541511`/`541512`/`541519`), or small-business set-aside (`8(a)`, `SDVOSB`, `WOSB`, etc.) | Free / Anonymous |
| `get_pws_structured` | Return clean 6-field structured PWS intelligence (CMMC 2.0 level, SPRS threshold, deadline, set-aside, tech stack, key clauses) | Demo free · 2 live/mo on Free Trial · Pro/Team |
| `get_amendment_diff` | Return chronological `CRITICAL` / `HIGH` / `MEDIUM` SF-30 amendment diffs across daily snapshots | Demo free · 2 live/mo on Free Trial · Pro/Team |
| `list_recent_changes` | List solicitations with SF-30 diffs detected in the last 1–7 days (built for daily n8n / Slack / Email capture alerts) | Free summary · Full diff on Pro/Team |

---

## Pricing (Polar.sh Merchant of Record · 7-Day Unconditional Refund)

| Plan | Price | Monthly Quota | Checkout |
|---|---|---|---|
| **Free Trial** | $0 | Metadata search + `DEMO-SF30-CMMC-2026` + 2 live PWS/Diff lookups/mo | [Get Free Key](https://biddiff.miaodui.workers.dev/) |
| **Pro** | $29 / month | 1,500 MCP calls/mo + instant `BDPRO` Polar License Key | [Subscribe Pro ($29/mo)](https://buy.polar.sh/polar_cl_zlLqeS5cjYH2ZxTmcC5uOrNQwnO21aU4sbsZn37MNVI) |
| **Team** | $49 / month | 6,000 MCP calls/mo + full history + up to 5 seats (`BDTEAM`) | [Subscribe Team ($49/mo)](https://buy.polar.sh/polar_cl_9vhwRxruDeXOAfJRIjuVaYltCRV0W0NhPMS4t3VqnIl) |

---

## n8n Automation Template

Import [`templates/n8n-sam-it-cmmc-watcher.json`](./templates/n8n-sam-it-cmmc-watcher.json) into n8n for a turnkey weekday 8AM GovCon capture alert workflow (includes Schedule + Manual triggers, SF-30 severity filtering, detailed diff enrichment, Slack/Email alert formatting, and an Error Trigger handler).

---

## Compliance, Privacy & Attribution

- **Official Public Data Only**: Solicitation records are sourced exclusively via official U.S. GSA SAM.gov public APIs and exports.
- **Zero CUI/ITAR Bypass**: Attachments marked restricted or returning HTTP 403/404 are flagged `cui_restricted: true` with direct official SAM.gov links and are never bypassed.
- **Read-Only & Privacy-First**: BidDiff MCP stores only hashed API keys and monthly usage counters; it never receives or stores customer proposal drafts.
- **Disclaimer**: Informational only — always verify binding terms on official SAM.gov documents before submitting federal bids.

Support: `miaodui.tw@gmail.com`
