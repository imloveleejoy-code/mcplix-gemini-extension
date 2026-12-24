# MCPlix QA Tools — Gemini CLI extension

Ten free, deterministic MCP servers (36 tools) for Gemini CLI, bundled in one extension: SEO / Open Graph / WCAG audits, image QA, Roblox GLB & UGC policy QA, invoice & receipt QA, CS & review safety QA, YouTube hook analysis, size conversion, kitchen calculator and woodworking calculator.

Every server is a public, stateless **Streamable HTTP** endpoint with **no API key** and **3 free calls a day** per tool. All tools are deterministic (no LLM inside) and return a compact JSON receipt.

## Install

```bash
gemini extensions install https://github.com/imloveleejoy-code/mcplix-gemini-extension
```

Restart Gemini CLI, then run `/mcp` to see the ten `mcplix-*` servers and their tools.

Update later:

```bash
gemini extensions update mcplix-gemini-extension
```

Uninstall:

```bash
gemini extensions uninstall mcplix-gemini-extension
```

## What's inside

| Server key | Endpoint | Tools |
| --- | --- | --- |
| `mcplix-web-seo-a11y` | `https://web-seo-a11y-mcp.onrender.com/mcp` | `audit_web_page`, `check_color_contrast` |
| `mcplix-completion-receipt-qa` | `https://completion-receipt-mcp.onrender.com/mcp` | `audit_single_asset`, `audit_asset_bundle` |
| `mcplix-roblox-glb-spec-qa` | `https://roblox-glb-qa-mcp.onrender.com/mcp` | `validate_roblox_glb`, `validate_roblox_glb_batch` |
| `mcplix-roblox-ugc-policy` | `https://roblox-ugc-policy-mcp.onrender.com/mcp` | `audit_ugc_metadata`, `validate_attachment_category`, `check_texture_policy`, `triage_ugc_rejection`, `calc_ugc_robux_net` |
| `mcplix-invoice-receipt-qa` | `https://invoice-receipt-qa-mcp.onrender.com/mcp` | `audit_invoice_math`, `detect_duplicate_charges`, `screen_invoice_fraud`, `normalize_financial_fields`, `calc_margin_breakeven` |
| `mcplix-cs-review-qa` | `https://cs-review-qa-mcp.onrender.com/mcp` | `audit_cs_reply`, `detect_spam_review`, `check_refund_eligibility`, `redact_pii`, `check_tone_brand` |
| `mcplix-youtube-hook-analyzer` | `https://youtube-transcript-hook-mcp.onrender.com/mcp` | `extract_transcript_hook`, `extract_transcript_batch` |
| `mcplix-global-size-converter` | `https://global-size-converter-mcp.onrender.com/mcp` | `convert_single_size`, `convert_size_chart_bundle`, `list_supported_categories` |
| `mcplix-tastefullyjoy-kitchen` | `https://tastefullyjoy-kitchen-mcp.onrender.com/mcp` | `scale_recipe`, `convert_cooking_unit`, `convert_appliance`, `decode_allergens`, `calc_kimchi_salt` |
| `mcplix-grain-woodworking` | `https://grain-woodworking-mcp.onrender.com/mcp` | `convert_wood_length`, `calc_board_feet`, `lookup_lumber_size`, `lookup_wood_term`, `convert_hardware_grit` |

The manifest (`gemini-extension.json`) uses Gemini CLI's `httpUrl` field for Streamable HTTP MCP servers. `GEMINI.md` gives the model short usage guidance and the honest limits.

## Try it

```
> Use mcplix-web-seo-a11y to audit https://example.com and list the top 3 fixes.
> Use mcplix-invoice-receipt-qa to check this invoice's math: ...
> Use mcplix-grain-woodworking to calculate board feet for a 2x4, 8 ft, 10 pcs, 10% waste.
```

## Links

- Hub & all tools: https://imloveleejoy-code.github.io/joyleestudio-tools/
- Connect guide for every client (Claude, ChatGPT, Gemini, Grok, Cursor, Windsurf): https://imloveleejoy-code.github.io/joyleestudio-tools/connect/
- Full machine-readable spec (schemas, examples, limits): https://imloveleejoy-code.github.io/joyleestudio-tools/llms-full.txt
- Official MCP Registry: 10/10 active — namespace `io.github.imloveleejoy-code/*`
- Issues: https://github.com/imloveleejoy-code/joyleestudio-tools/issues

## Honest notes

- This repository only contains the extension manifest, context file and README — the server code is hosted separately on Render. The extension adds no local executable, hook or script.
- First call after ~15 minutes idle can take up to ~50 seconds (free Render instance). Direct endpoints are rate-limited to 60 tool calls per minute per IP.
- YouTube's shared-cloud-IP throttling can make `youtube-hook-analyzer` return `error_code: rate_limited` instead of guessing.
- Receipts are rule-based heuristic signals, not legal, tax, medical, food-safety or official Roblox moderation advice. Roblox is a trademark of Roblox Corporation; MCPlix is not affiliated with or endorsed by Roblox Corporation.
- Free tier: 3 calls a day on every tool. Paid per-check checkout, where live, is handled on Apify Store and is not required by this extension.

© 2026 MCPLIX
